# Atomic

Atomic is a personal knowledge base that turns freeform markdown notes ("atoms") into a semantically-connected, AI-augmented knowledge graph. It runs as a Tauri desktop app, a headless HTTP server, or both simultaneously.

## Core Concepts

**Atoms** are the fundamental unit — markdown notes with optional source URLs and hierarchical tags. When an atom is created or updated, an asynchronous pipeline automatically:
1. Chunks the content using markdown-aware boundaries (respecting code blocks, headers, paragraphs)
2. Generates vector embeddings via the configured AI provider
3. Extracts and assigns tags using LLM structured outputs (if auto-tagging is enabled)
4. Builds semantic edges to other atoms based on embedding similarity

This pipeline is fire-and-forget from the caller's perspective — the caller receives the saved atom immediately while embedding/tagging runs in the background, with progress reported via callbacks.

**Tags** form a hierarchical tree. Auto-extracted tags are organized under category parents (Topics, People, Locations, Organizations, Events). Tags serve as both organizational structure and scoping mechanism for wiki generation and chat conversations.

**Wiki articles** are LLM-synthesized summaries of all atoms under a given tag, with inline citations linking back to source atoms. They support incremental updates — when new atoms are tagged, only the new content is sent to the LLM to integrate into the existing article.

**Chat** is an agentic RAG system. Conversations can be scoped to specific tags, and the agent has tools to search the knowledge base semantically during conversation. Responses stream back through the same callback system used by embeddings.

**Canvas** is a spatial visualization where atoms are positioned using d3-force simulation. Atoms sharing tags are linked, and a custom similarity force pulls semantically-related atoms together. Positions are persisted so the layout is stable across sessions.

## Architecture: Core + Thin Wrappers

The central architectural principle is the separation of **business logic** from **transport**. All domain logic lives in `atomic-core`, a standalone Rust crate with no framework dependencies. Every client is a thin wrapper that adapts `atomic-core` to a specific transport mechanism.

```
                    ┌─────────────────┐
                    │   atomic-core   │
                    │  (all logic)    │
                    └────────┬────────┘
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
    ┌─────────────┐  ┌──────────────┐  ┌───────────┐
    │  src-tauri   │  │atomic-server │  │ mcp-bridge│
    │ (Tauri IPC)  │  │(REST+WS+MCP)│  │(stdio→HTTP)│
    └──────┬──────┘  └──────┬───────┘  └─────┬─────┘
           │                │                 │
    ┌──────▼──────┐  ┌──────▼───────┐        │
    │   React UI   │  │  HTTP clients│  ┌─────▼──────┐
    │(Tauri or HTTP)│  │ (iOS, etc.) │  │ MCP clients│
    └─────────────┘  └──────────────┘  │(Claude,etc)│
                                       └────────────┘
```

## Workspace Structure

```
Cargo.toml                  # Workspace root
crates/atomic-core/         # All business logic (no framework deps)
crates/atomic-server/       # Headless REST + WS + MCP server
crates/mcp-bridge/          # stdio-to-HTTP MCP bridge (for Claude Desktop, etc.)
src-tauri/                  # Tauri desktop app (sidecar launcher)
src/                        # React frontend (TypeScript)
ios/                        # Native iOS app (SwiftUI, HTTP client)
scripts/                    # Import, build, and database utilities
databases/                  # Local data dir (registry.db + per-DB files)
```

## Tech Stack

- **Core**: Rust, SQLite + sqlite-vec (vector search), rusqlite, tokio, reqwest
- **Desktop**: Tauri v2
- **Server**: actix-web, clap (CLI), tokio broadcast channels
- **Frontend**: React 18, TypeScript, Vite 6, Tailwind CSS v4, Zustand 5
- **iOS**: SwiftUI, Swift 6, XcodeGen, URLSession
- **Editor**: CodeMirror 6 (markdown editing), react-markdown (rendering)
- **Canvas**: d3-force (simulation), react-zoom-pan-pinch (interaction)
- **Virtualization**: @tanstack/react-virtual
- **AI**: OpenRouter or Ollama (pluggable), tiktoken for token counting


## 启动命令

端口分配
- **44381** - atomic-server 后端
- **44380** - atomic-mcp-bridge
- **1420** - 前端开发服务器

常用命令
```bash
cargo check                   # Check all workspace crates
cargo test                    # Run all tests
cargo check -p atomic-core    # Check specific crate

# 1. 检查端口是否被占用
ss -tlnp | grep -E '4438[01]|1420'
# 2. 如果被占用，杀掉旧进程
kill -9

# mold 链接器（Ubuntu 22.04+ / Debian 12+）
sudo apt update
sudo apt install mold
# Standalone server (--data-dir defaults to current directory)
# with mcp bridge compile,port:44380
nohup cargo run -p atomic-server -- serve --port 44381 > /mnt/workspace/logs/atomic-backend.log 2>&1 &
cargo run -p atomic-server -- --data-dir /path/to/data serve --port 44381

# 前端
nohup npm run dev > /mnt/workspace/logs/atomic-frontend.log 2>&1 &


# Token management
cargo run -p atomic-server -- token create --name "my-laptop"
cargo run -p atomic-server -- token list
cargo run -p atomic-server -- token revoke <token-id>
```

## 检查状态

```bash
# 检查后端
curl http://localhost:44381/health

# 检查日志
tail -20 /mnt/workspace/logs/atomic-backend.log
tail -20 /mnt/workspace/logs/atomic-mcp-bridge.log
tail -20 /mnt/workspace/logs/atomic-frontend.log
```

## OpenSpec 工作流

1. 用户用 `/opsx:propose "需求描述"` 提出需求
2. 创建变更：`openspec new change <name>`
3. 填写 artifacts：proposal → specs → design → tasks
4. 验证：`openspec validate <name>`
5. 执行任务并更新 tasks.md
6. 归档：`openspec archive <name>`



## Database

SQLite with sqlite-vec extension. Multi-database support with a registry/data split:

### File Layout

When running via `atomic-server` from the repo root, databases live in `./databases/`:
```
databases/
  registry.db          # Shared config: settings, API tokens, database metadata
  default.db           # Default knowledge base
  {uuid}.db            # Additional databases (created via API or multi-db)
```

When running the Tauri desktop app, the base directory is platform-specific:
- macOS: `~/Library/Application Support/com.atomic.app/`
- Linux: `~/.local/share/com.atomic.app/`

### Registry vs Data Databases

- **`registry.db`** holds cross-database state: settings (provider config, model selection), API tokens, and the `databases` table mapping UUIDs to names.
- **Data databases** (`default.db`, `{uuid}.db`) each hold atoms, tags, chunks, embeddings, wiki articles, conversations, messages, semantic edges, and atom positions.

### Direct Access with sqlite3

```bash
# List all databases
sqlite3 databases/registry.db "SELECT id, name, is_default FROM databases;"

# Check atom/embedding status in a specific database
sqlite3 databases/{uuid}.db "SELECT embedding_status, COUNT(*) FROM atoms GROUP BY embedding_status;"

# Check settings (provider, models, etc.)
sqlite3 databases/registry.db "SELECT key, value FROM settings;"
```

Key tables in data databases: `atoms`, `atom_chunks`, `atom_tags`, `tags`, `semantic_edges`, `vec_chunks` (sqlite-vec virtual table), `wiki_articles`, `conversations`, `chat_messages`.

### Similarity

Computed from sqlite-vec's Euclidean distance on normalized vectors: `similarity = 1.0 - (distance² / 2.0)`. Default thresholds: 0.5 for related atoms/semantic edges, 0.3 for semantic search and wiki chunk selection.

## Design System

Dark theme (Obsidian-inspired). Backgrounds: `#1e1e1e`/`#252525`/`#2d2d2d`. Accent: purple (`#7c3aed`). Three-panel layout: fixed-width left panel (tag tree, navigation), flexible main view (canvas/grid/list), overlay right drawer (editor, viewer, wiki, chat).

Frontend state is managed by Zustand stores: `atoms`, `tags`, `ui`, `settings`, `wiki`, `chat`, `databases`. The `ui` store tracks selected tag filter, drawer state, view mode, and search query. View mode (canvas/grid/list) persists to localStorage.
