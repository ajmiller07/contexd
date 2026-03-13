# CLAUDE.md — contexd

## What This Is

Distributed Claude context crawler and semantic search network. Indexes all Claude Code
sessions and CLAUDE.md files across a multi-machine Tailscale mesh, stores them in a
hash-addressed SQLite blob store, and exposes hybrid BM25+ANN search via CLI and MCP server.

Single source file: `contextd.py` (~933 lines, stdlib + sqlite-vec only).

## Project Structure

```
contextd.py                  # entire application — CLI, server, crawler, MCP, search
~/.local/bin/contextd        # installed binary (symlink or copy of contextd.py)
~/.contextd/config.toml      # per-machine config (role, brix_url, provider keys)
~/.contextd/index.db         # SQLite database (sessions, blobs, vectors, FTS5)
~/.contextd/seen.json        # crawler state (mtime-keyed set of seen sessions)
```

## Architecture Overview

### Deployment Topology

- **BRIX** (always-on hub, `role="server"`): runs `contextd serve` on port 7842, hosts
  SQLite index, runs crawler locally, rebuilds similarity graph hourly.
- **Other machines** (`role="crawler"`): run `contextd crawl`, poll `~/.claude/projects/`,
  push session data to BRIX via HTTP API.
- All machines communicate over Tailscale at `http://BRIX_TAILSCALE_IP:7842`.

### Core Design Patterns

1. **Hash-addressed blobs**: Messages split into ~400-char sentence-boundary chunks.
   Each chunk keyed by `SHA-256(content)` in `blobs` table. Messages reference hashes
   via JSON array in `blob_hashes`. Deduplicates identical content automatically.

2. **Hybrid search (BM25 + ANN → RRF)**: FTS5 for keyword search, sqlite-vec for
   vector similarity. Results merged via Reciprocal Rank Fusion (k=60). Degrades
   gracefully to BM25-only when embeddings are unavailable.

3. **Embedding fallback chain**: Configured as `embed_chain = ["ollama","gemini","openai"]`.
   Each provider tried in order; first success wins. All normalize to 768 dimensions.

4. **Summarization routing**: Content classified at ingest → routed to appropriate model:
   - `summarize_code` → OpenAI GPT-4o (code-heavy)
   - `summarize_bulk` → Gemini Flash (long/backlog)
   - `summarize_quality` → Claude Sonnet (architecture/decisions)
   - `summarize_offline` → Ollama local (fallback)

5. **Progressive summarization**: blob summaries → session summaries → project digests.

6. **Similarity graph**: Mean-pool blob embeddings per session → pairwise cosine →
   edges at threshold ≥ 0.72. Falls back to TF-IDF term vectors without embeddings.

## Database Schema (key tables)

- **`blobs`** — content-addressed store (SHA-256 PK, content, summary, embedding_model)
- **`blob_vecs`** — sqlite-vec virtual table (hash PK, FLOAT[768] embedding)
- **`blob_fts`** — FTS5 over blobs.content (kept in sync via triggers)
- **`sessions`** — session metadata (session_id, project_name, source_type, source_machine, summary)
- **`messages`** — role, blob_hashes (JSON array), timestamp, msg_index
- **`session_links`** — similarity graph edges (session_a, session_b, weight, common_terms)
- **`projects`** — project name → rolling digest
- **`machines`** — cluster registry

## Dependencies

- Python stdlib only + `sqlite-vec` (the single external dependency)
- No framework — raw HTTP server, raw SQLite
- Provider SDKs not required; all API calls made via `urllib`/`http.client`

## Build / Install

```bash
pip install sqlite-vec
cp contextd.py ~/.local/bin/contextd
chmod +x ~/.local/bin/contextd
contextd init
```

No build step. No virtual environment required (though recommended).

## CLI Commands

```bash
# Lifecycle
contextd init                      # write default config
contextd serve                     # HTTP API + local crawler + graph rebuild (BRIX)
contextd crawl                     # session crawler (other machines)
contextd mcp                       # MCP stdio server for Claude Code integration

# Search
contextd search "<query>"          # hybrid BM25+ANN search
contextd trace "<query>"           # chronological topic trace
contextd session <id>              # full session with chunk summaries
contextd sessions --project <name> # list sessions
contextd related <id>              # vector graph neighbors
contextd projects                  # list all projects
contextd status                    # cluster view with embedding coverage

# Enrichment pipeline (run in order)
contextd embed --all               # generate missing embeddings
contextd summarize --blobs         # chunk-level summaries
contextd summarize --all           # session-level summaries
contextd digest <project>          # project rolling digest
contextd graph-rebuild             # rebuild similarity graph
```

## HTTP API

```
GET  /api/search?q=&limit=&project=
GET  /api/trace?q=&limit=&since=
GET  /api/session/<id_prefix>
GET  /api/sessions?limit=&project=
GET  /api/projects
GET  /api/status
GET  /api/related/<id_prefix>
GET  /api/graph/rebuild
POST /api/ingest                    # body: session JSON
POST /api/register                  # body: {machine_id, hostname, role, version}
```

No authentication — relies on Tailscale ACLs for network-level security.

## MCP Integration

Add to `.mcp.json` in any project:
```json
{
  "mcpServers": {
    "contextd": { "command": "contextd", "args": ["mcp"] }
  }
}
```

Tools: `search_context`, `trace_topic`, `get_session`, `list_sessions`,
`related_sessions`, `project_digest`, `cluster_status`, `ingest_claudeai`.

## Development Conventions

- **Single-file architecture**: All code lives in `contextd.py`. Do not split into modules
  unless the file exceeds ~1500 lines or a clear separation boundary emerges.
- **No external frameworks**: Use stdlib for HTTP, JSON, argument parsing. Only sqlite-vec
  is an external dependency.
- **Provider-agnostic**: All embedding/summarization providers implement the same interface
  pattern with fallback chains. When adding a new provider, follow the existing pattern.
- **Graceful degradation**: Features must work without embeddings (BM25-only search),
  without summaries (show raw content), and without network (local-only mode).
- **768-dim canonical embeddings**: All providers must normalize output to 768 dimensions.
  Do not change this without migrating existing vectors.

## Known Limitations

- claude.ai sync is manual (requires `ingest_claudeai` MCP tool call)
- Graph rebuild is O(n^2) sessions — fine to ~500, needs approximate indexing beyond that
- `blob_hashes LIKE '%hash%'` join is string search — acceptable at current scale,
  replace with junction table if message counts grow large
- Embeddings generated synchronously at ingest; for bulk, use `contextd embed --all`

## Relationship to Other Projects

- Runs independently of BirdBrain/NanoClaw but provides context retrieval for them
- Claude agents in BirdBrain sessions can call `search_context` and `trace_topic`
- CLAUDE.md files in repos listed in `scan_repos` config are automatically indexed
