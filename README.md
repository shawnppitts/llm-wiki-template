# LLM Wiki Template

A schema and scaffold for running an LLM-maintained personal wiki layered over an immutable inbox of raw sources. You drop articles, notes, meeting transcripts, and PDFs into `raw/`. The LLM agent (Claude Code or compatible) reads them, asks you a few sharp questions, and writes a structured wiki under `wiki/` — entity pages, concept pages, topic pages, source summaries, and an evolving overview — all cross-linked with Obsidian-style wikilinks.

The point isn't note-taking. The point is that the LLM does the librarian work — cataloging, cross-referencing, flagging contradictions across sources, surfacing patterns once enough material accumulates — so reading turns into a compounding knowledge base instead of a pile of saved tabs.

## Mental model

Two layers, hard boundary between them:

- **`raw/`** — immutable inbox. Files go in, nothing comes out modified. The LLM reads but never writes here.
- **`wiki/`** — LLM-owned. The LLM creates, updates, and cross-links pages here based on what it reads in `raw/`. You read the wiki; you do not normally edit it (though you can correct it).

The contract between you and the LLM is encoded in [`AGENTS.md`](./AGENTS.md). That file is the canonical schema — page formats, workflows, conventions, writing style. Edit it to change how the system behaves.

Agent-specific files (`CLAUDE.md`, and you can add more — `GEMINI.md`, `.cursorrules`, etc.) are thin pointers that direct each agent to read `AGENTS.md`. The schema lives in one place so it cannot drift across agents. If you want to add support for another agent, copy `CLAUDE.md` to its conventional filename and adjust the wording — that's it.

## Setup

1. **Install Obsidian first** (https://obsidian.md). Strongly recommended — wikilink navigation, graph view, and frontmatter rendering make the wiki vastly more useful than reading raw markdown. On first launch, Obsidian asks where to keep your vaults; the conventional location is `~/Documents/obsidian/`. Let it create that directory.

2. **Clone this repo into your Obsidian vaults directory** so the vault nests cleanly and Obsidian can open it directly:
   ```
   git clone <this-repo> ~/Documents/obsidian/my-vault
   cd ~/Documents/obsidian/my-vault
   ```
   Then in Obsidian: "Open folder as vault" → select the cloned directory.

3. **Decide your privacy posture.** The default `.gitignore` blocks `raw/` and `outputs/` so personal content can't be accidentally committed. If you want your `wiki/` private too (recommended for most people), either:
   - Make your fork private, or
   - Uncomment the `wiki/` rules in `.gitignore`.

4. **Open the vault in an LLM agent** that can read and write local files. Claude Code is the reference target. Any agent that reads `AGENTS.md` (or follows an agent-specific pointer like `CLAUDE.md`) on session start will pick up the schema.

5. **(Optional) Install the Obsidian Web Clipper** with a property that drops clipped articles into `raw/articles/`. This makes the read-to-ingest loop fast: clip while reading, then say "ingest [title]" to the LLM.

## Daily flow

1. Read something worth keeping. Drop it into `raw/` (article into `raw/articles/`, PDF into `raw/pdfs/`, etc.).
2. Tell the LLM: `ingest <filename or article title>`.
3. The LLM reads the source, scans the existing wiki for relevant pages, does brief web enrichment on any new entities, then asks you 2-3 grounded questions (contradictions to flag, topic elevations to consider, page granularity decisions).
4. You answer. The LLM writes the source summary, updates entity/concept/topic pages, refreshes the overview, updates the index, and appends a 3-line log entry.
5. Later, when you ask "what do we know about X" or "compare A and B," the LLM uses the wiki as its first source and synthesizes from your accumulated reading.

## Trigger phrases

| To do this | Say this | Workflow |
|------------|----------|----------|
| Process a file you dropped into `raw/` | `ingest <filename>` or `ingest <article title>` | INGEST |
| Process a 10-K PDF | `ingest 10K <filename>` | INGEST-10K |
| Ask a research or synthesis question | `what do we know about <topic>` / `summarize everything on <X>` / `compare <A> and <B>` | QUERY |
| Sweep the wiki for orphans, stale claims, broken links | `lint the wiki` | LINT |
| Capture an inline thought without a source file | Just say it. E.g. "I just realized X works like Y" | ADD NOTE |
| Save the last answer as a durable wiki page | `save this as a synthesis` (after a multi-page answer) | QUERY → synthesis |

Any other prompt is answered using the **DEFAULT RESPONSE PROTOCOL**: the LLM scans the wiki first, grounds the answer in existing pages, and offers to save the response if it drew on 2+ pages.

## Workflows defined in `CLAUDE.md`

- **INGEST** — process a file in `raw/` into wiki pages.
- **INGEST-10K** — a specialized variant for SEC 10-K filings, included as a worked example of how to extend the schema for specific source types. Replicate the pattern for academic papers, podcasts, design docs, or whatever else you ingest repeatedly. Remove if not useful.
- **QUERY** — answer a research question, optionally save as a synthesis page.
- **DEFAULT RESPONSE PROTOCOL** — every prompt scans the wiki first, grounding answers in existing knowledge before falling back to general knowledge.
- **LINT** — sweep for orphan pages, stale claims, missing cross-links, index drift.
- **ADD NOTE** — capture an inline observation into `raw/notes/` and process it.

## Repo layout

```
.
├── AGENTS.md          ← canonical schema; the LLM reads this first
├── CLAUDE.md          ← thin pointer to AGENTS.md (Claude Code convention)
├── README.md          ← this file
├── LICENSE
├── .gitignore
├── wiki/
│   ├── index.md       ← master catalog
│   ├── log.md         ← append-only operation log
│   ├── overview.md    ← evolving high-level synthesis
│   ├── entities/      ← one page per person, company, product, tool
│   ├── concepts/      ← one page per idea, framework, mental model
│   ├── topics/        ← broad subject-area summaries
│   └── syntheses/     ← LLM-generated analyses, comparisons, reports
├── raw/               ← immutable inbox (gitignored by default)
│   ├── articles/
│   ├── notes/
│   ├── books/
│   ├── meetings/
│   ├── pdfs/
│   └── assets/
├── outputs/           ← generated artifacts (gitignored by default)
└── examples/          ← fabricated example pages showing each page type
```

## Examples

The [`examples/`](./examples) directory contains fabricated wiki pages showing each page type (source summary, entity, concept, topic) in the expected format. They are *not* part of the working wiki — they exist only so you can see what the LLM should produce.

## Customizing the schema

`AGENTS.md` is meant to evolve. When you discover a pattern that works (or one that doesn't), edit the schema and log it. The Evolution section at the bottom of `CLAUDE.md` describes the convention. Common customizations:

- **Add a specialized ingest workflow** for a source type you process often (academic papers, podcast transcripts, RFCs, board decks). The INGEST-10K workflow is the model.
- **Tighten or loosen the question phase.** If you want the LLM to ask more or fewer questions, edit step 4 of INGEST.
- **Change the page formats.** Add or remove sections from entity/concept/topic templates.
- **Adjust the writing style.** The Writing Style section is where house style lives.

## License

MIT. See [LICENSE](./LICENSE).
