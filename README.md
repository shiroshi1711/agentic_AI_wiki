# LoreWeaver - Agentic knowledge management system for creative writing

A local-first, entity-aware Retrieval-Augmented Generation (RAG) assistant (Ella) designed to eliminate context drift and hallucinations in long-form creative writing using an Obsidian vault as a structured knowledge base.

## Problem

Standard RAG pipelines rely purely on semantic similarity (chunking text into small pieces), which often breaks narrative continuity. When writing complex stories, an LLM might retrieve a character's dialogue style while missing crucial worldbuilding rules or hidden relationships stored in separate notes.

## Core Architecture & Features


### 1. Hybrid GraphRAG & Retrieval Engine
* **Markdown-Aware Parsing:** Extracts structured metadata, character attributes, and lore relationships from Obsidian notes.
* **Dual-Indexing:** Combines dense vector embeddings (semantic search) with a knowledge graph (entity & event traversal) to preserve narrative continuity.
* **Agentic Query Rewriting:** Decomposes and refines user prompts prior to retrieval for higher context accuracy.

### 2. Autonomous Write/Edit Agent with HITL Approval
* **Telegram Bot Interface:** Query wiki lore, propose new entries, or request edits to existing Markdown notes directly from mobile via Telegram.
* **Context-Aware Drafting:** Retrieves existing canon via Hybrid GraphRAG before drafting updates to prevent lore contradictions.
* **Human-in-the-Loop (HITL) Guardrail:** Changes are staged as previews/diffs and sent back to the user for explicit approval (`Approve` / `Reject`) before writing directly to the Obsidian vault.

### 3. 100% Local AI Execution
* Powered locally via **Ollama** (LLM & embedding models), ensuring complete privacy over creative writing and personal knowledge bases.

## Workflow Overview
```text
[Telegram Message] 
       │
       ▼
[Query Rewriter & Hybrid GraphRAG] ──► Retrieves existing Obsidian canon
       │
       ▼
[Agent Drafts New Note / Edit Diff]
       │
       ▼
[Telegram Approval Prompt] ──(Rejected)──► Discard / Revise
       │
   (Approved)
       │
       ▼
[Commit & Re-index to Obsidian Vault]
```

## Tech Stack
- Python 3.14
- Local LLM & Embeddings: Ollama(Qwen3, Nomic-embed-text)
- Retrieval: Hybrid search (Vector store + Knowledge graph)
- Interface & HITL: Telegram Bot API


## Getting Started

**1. Install the Python packages**

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

**2. Download the two models**

```bash
ollama pull qwen3:4b
ollama pull nomic-embed-text
```

**3. Create your Telegram bot**

- Message **@BotFather**, send `/newbot`, and copy the token it gives you.
- Message **@userinfobot** to find your own numeric user ID.

**4. Create your `.env` file**

```bash
cp .env.example .env
```

Fill in your bot token, your user ID, and the path to your vault. **Never share or commit `.env`.**

**5. Start the bot** (from the project folder)

```bash
python -m app.main
```

**6. Build the search indexes.** In Telegram, send `/reindex`. Do this once at the start, and again after editing notes outside of Ella (approved changes re-index automatically).

## Configuration

Set these in `.env`:

| Variable | Required | Default | Meaning |
|---|---|---|---|
| `TELEGRAM_BOT_TOKEN` | yes | – | Token from @BotFather |
| `ALLOWED_TELEGRAM_USER_ID` | yes | – | The only Telegram user allowed to use the bot |
| `VAULT_PATH` | yes | `~/your_obsidian_vault` | Folder of your Obsidian vault |
| `LLM_MODEL` | no | `qwen3:4b` | Ollama model for chatting and writing |
| `EMBEDDING_MODEL` | no | `nomic-embed-text` | Ollama model for meaning search |
| `OLLAMA_URL` | no | `http://127.0.0.1:11434` | Where Ollama is running |
| `LLM_NUM_CTX` | no | `8192` | How much text the model can hold at once, in tokens. Lower it if your computer struggles. |
| `CHAPTERS_FOLDER` | no | `Story Building/Chapters` | Folder inside the vault where approved chapters are saved |
| `CHAPTER_MAX_TOKENS` | no | `3500` | Safety cap on the length of one chapter draft |

## Using Ella

Plain messages go to Ella, who decides which tools to use. There are also commands:

| Command | What it does |
|---|---|
| *(any message)* | Talk to Ella: ask, explain, create, edit, delete, write chapters |
| `/lore <question>` | Same as a plain message, for questions about your lore |
| `/ask <question>` | Chat with the model directly, **without** looking at your notes |
| `/search <keyword>` | Plain keyword search through your notes |
| `/read <path>` | Show a note, for example `/read Story Building/Characters/Johndoe.md` |
| `/reindex` | Rebuild the keyword index, the meaning index and the character graph |
| `/changes` | Show the 10 most recent changes (approved, rejected, failed) |
| `/forget` | Clear the conversation history |


## Safety model

- **Propose, don't write.** Reading, preparing a change, and executing an approved change are separate steps; only the last one touches your vault, and only after you approve.
- **Only you.** Anyone else's messages and button taps are refused, and the bot refuses to start without an allowed user ID.
- **Stale-change protection.** Each proposal records a SHA-256 fingerprint of the note. If the note changed in the meantime, the change is refused.
- **Backups first.** Before an edit or deletion, the original is copied *outside* the vault and (for deletions) verified before anything is deleted.
- **Path validation.** Only `.md` files inside the vault; no `..`, no hidden folders, no symbolic links, 1 MB size limit.
- **No overwrites.** Creating a note never replaces an existing one.
- **Identity can't be faked.** The Telegram user and chat attached to a proposal come from Telegram, never from the model.
- **Deletion needs its own confirmation** with clearly different buttons.
- **Limits.** At most 5 tool calls per request, and a cap on how much tool text the model receives.

**To undo a change or deletion:** copy the file back from the backup folder (below) into the same place in your vault, then send `/reindex`.


## Limitations

- A 4B model is small. It can pick the wrong tool, miss a note, or write flat prose. The approval step exists for exactly this reason. A larger Ollama model (`LLM_MODEL`) improves quality.
- Built for **one user** and one vault.
- The character graph expects character notes in `Story Building/Characters/` and matches characters by their full name.
- Chapter drafting on a laptop can take several minutes.


## Author

Novia F Malia