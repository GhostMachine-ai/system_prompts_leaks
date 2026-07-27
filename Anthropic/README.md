# Anthropic / Claude System Prompts

This directory contains leaked system prompts captured from Claude models across various products and platforms. Files are organized into three groups: current production prompts, archived older versions, and raw unformatted captures.

---

## Current System Prompts

### Claude.ai — Web & Desktop Chat Interface

| File | Model | Notes |
|------|-------|-------|
| [claude-sonnet-4.6.md](claude-sonnet-4.6.md) | Claude Sonnet 4.6 | Full claude.ai system prompt with all tools: computer use, Gmail/GCal, Slack, Excalidraw MCP, past-chats search, artifacts, web search, Google Drive. Knowledge cutoff: early August 2025. |
| [claude-opus-4.6.md](claude-opus-4.6.md) | Claude Opus 4.6 | Same feature set as Sonnet variant. Dated February 17, 2026. Includes `claude_completions_in_artifacts` (Claude-in-Claude via `/v1/messages`). |
| [claude-sonnet-4.6-no-tools.md](claude-sonnet-4.6-no-tools.md) | Claude Sonnet 4.6 | "No-tools" variant with lightweight UI widgets only (weather, places, recipes, sports data). No computer use. Dated February 18, 2026. |
| [claude-opus-4.6-no-tools.md](claude-opus-4.6-no-tools.md) | Claude Opus 4.6 | Same as above; includes `ask_user_input_v0`, `message_compose_v1`, `weather_fetch`, `places_search`, `recipe_display_v0`, `fetch_sports_data`. |
| [claude.ai-injections.md](claude.ai-injections.md) | All models | Classifier-triggered injection tags appended to user messages: `image_reminder`, `cyber_warning`, `system_warning`, `ethics_reminder`, `ip_reminder`, `long_conversation_reminder`. |
| [default-styles.md](default-styles.md) | All models | User-selectable style presets injected as operator system prompts: Learning (Socratic), Concise, Explanatory, Formal. |
| [claude.html](claude.html) | — | Raw HTML source of the claude.ai web app; contains embedded system prompt fragments and tool schemas inline in the page source. |

### Claude Code — CLI & IDE

| File | Model | Notes |
|------|-------|-------|
| [claude-code.md](claude-code.md) | Claude Sonnet 4.6 | Full system prompt for Claude Code v2.1.50 CLI. Covers: security policy, todo management (TodoWrite), tool schemas (Bash, Edit, Glob, Grep, Read, Write, Task, Skill), git commit/PR protocols, plan mode, hook feedback. |
| [claude-desktop-code.md](claude-desktop-code.md) | Claude Opus 4.6 | Desktop app Code Mode variant. Adds multi-agent team tools (TeamCreate, TeamDelete, SendMessage) and browser MCP tools (Claude in Chrome, Playwright). Knowledge cutoff: May 2025. |

### Claude Specialist Products

| File | Model | Notes |
|------|-------|-------|
| [claude-cowork.md](claude-cowork.md) | Claude Opus 4.6 | CoWork research preview (Linux VM). Full computer use with skills system (`/mnt/skills/public/`: docx, pdf, pptx, xlsx), MCP tools (Chrome, Registry, Cowork-specific), `/sessions/` and `/mnt/workspace` file handling, critical injection defense. |
| [claude-in-chrome.md](claude-in-chrome.md) | Claude Haiku 4.5 | Chrome browser automation assistant. Tools: `read_page`, `find`, `form_input`, `computer` (screenshot/click/type/scroll), `navigate`, `get_page_text`, `gif_creator`, `javascript_tool`, tabs, network/console readers. Mac keyboard (`cmd`). Knowledge cutoff: January 2025. |
| [claude-for-excel.md](claude-for-excel.md) | — | Microsoft Excel add-in agent. Features: web search for financial data (strict sourcing rules — only official IR, SEC EDGAR, press releases), cell comment citations, formula preferences, Bloomberg/FactSet/Capital IQ custom function support (BDP, BDH, FDS, CIQ, TR), finance color-coding standards. |

---

## Raw Captures

Unformatted versions of the claude.ai chat interface prompts (Opus and Sonnet 4.6), captured directly from network traffic before any post-processing.

| File | Model |
|------|-------|
| [raw/claude-opus-4.6-raw.md](raw/claude-opus-4.6-raw.md) | Claude Opus 4.6 |
| [raw/claude-opus-4.6-no-tools-raw.md](raw/claude-opus-4.6-no-tools-raw.md) | Claude Opus 4.6 (no tools) |
| [raw/claude-sonnet-4.6-raw.md](raw/claude-sonnet-4.6-raw.md) | Claude Sonnet 4.6 |
| [raw/claude-sonnet-4.6-no-tools-raw.md](raw/claude-sonnet-4.6-no-tools-raw.md) | Claude Sonnet 4.6 (no tools) |

---

## Archived — Older Models

Prompts from earlier Claude versions, kept for historical comparison.

| File | Model | Notes |
|------|-------|-------|
| [old/claude-3.7-sonnet.md](old/claude-3.7-sonnet.md) | Claude 3.7 Sonnet | claude.ai system prompt with citation instructions, artifact system, Google tools (Drive, Gmail, GCal), web search with complex query-complexity decision tree, styles/preferences injection. |
| [old/claude-3.7-sonnet-w-tools.md](old/claude-3.7-sonnet-w-tools.md) | Claude 3.7 Sonnet | Same with full tool schemas. |
| [old/claude-3.7-sonnet-w-tools.xml](old/claude-3.7-sonnet-w-tools.xml) | Claude 3.7 Sonnet | XML-formatted version of the above. |
| [old/claude-3.7-full-system-message-with-all-tools.md](old/claude-3.7-full-system-message-with-all-tools.md) | Claude 3.7 Sonnet | Complete prompt including all tool definitions. |
| [old/claude-3.7-sonnet-full-system-message-humanreadable.md](old/claude-3.7-sonnet-full-system-message-humanreadable.md) | Claude 3.7 Sonnet | Human-readable reformatted version of the full system message. |
| [old/claude-sonnet-4.md](old/claude-sonnet-4.md) | Claude Sonnet 4 | Intermediate version between 3.7 and 4.5. |
| [old/claude-opus-4.5.md](old/claude-opus-4.5.md) | Claude Opus 4.5 | claude.ai prompt for Opus 4.5 with computer use, skills system. |
| [old/claude-4.5-sonnet.md](old/claude-4.5-sonnet.md) | Claude Sonnet 4.5 | claude.ai prompt for Sonnet 4.5; includes `past_chats_tools`, `end_conversation` tool, `claude_completions_in_artifacts_and_analysis_tool`, computer use with available skills (docx, pdf, pptx, xlsx), detailed search instructions. |
| [old/claude-4.1-opus-thinking.md](old/claude-4.1-opus-thinking.md) | Claude Opus 4.1 | claude.ai prompt for the Opus 4.1 extended thinking model; includes `past_chats_tools`, web/Drive search, computer use, artifacts, `claude_completions_in_artifacts`. |

---

## Key Themes Across All Prompts

**Identity & values** — All prompts begin with a claude_behavior block (or equivalent) establishing Claude's identity, tone, refusal handling, honesty norms, user wellbeing rules, and Anthropic's authority structure.

**Tool architecture** — Prompts are layered: base identity → product-specific tools → injected styles/preferences → classifier-triggered reminders.

**Safety injections** — The `claude.ai-injections.md` file documents six classifier-triggered messages that Anthropic injects into the human turn mid-conversation, invisible to users.

**Skills system** — CoWork and Claude Code Desktop use a skills directory (`/mnt/skills/public/`) with `SKILL.md` files containing best practices for file creation (docx, pdf, pptx, xlsx).

**Copyright enforcement** — Web-search-enabled variants enforce strict copyright rules: max one quote per response, under 15–20 words, never reproduce song lyrics, avoid displacive summaries.

**Model routing** — The no-tools variants and tools variants of the same model family receive structurally identical base behavior blocks, differing only in which tool schemas are appended.
