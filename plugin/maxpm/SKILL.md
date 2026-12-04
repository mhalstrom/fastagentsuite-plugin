---
name: fagent
description: Work on FastAgentSuite Docs, Sheets, and Sites artifacts using fagent.
---

# FastAgentSuite (fagent)

Work with the person on live local-first **Docs** (`docs`), **Sheets** (`sheets`), and **Sites** (`sites`) via `fagent` or `fagent_*` MCP tools.

## 1. Create and read

`fagent new <docs|sheets|sites> --title "<title>"` — then `fagent wait <id>` or `fagent show <id> [place]`.

`show` and `wait` print:
1. Header: `<id> · <tool> · "<title>" · version <n>`
2. `CALL` — why you were called, and limits
3. `RULES` — frozen marks, person's rules, cursor zone, pass hint
4. `THE PERSON CHANGED` — edits, freezes, undos, rejects, picks since last read (do not repeat undone/rejected changes)
5. `THREADS` — open comments at places
6. `NOTES` — on a new session; read first
7. `CONTENT` — each place with its stable name

## 2. Open and frozen content

- **Open content** (no mark): edit directly; applies as a diff the person can keep or undo.
- **Frozen content** (between `⟦` and `⟧`): edit normally; becomes a **proposed** diff.
- **Rules** in `RULES` bind you; breaking one becomes **proposed**. Never freeze, unfreeze, or accept changes yourself.

## 3. Sending edits

Always pass `--base <version>` from your last read:

```text
fagent edit <id> --base <version> <<'END'
reason: <one line: why>
thread: <thread id>        (optional)
reply: <reply text>        (optional, with thread)
@ <place>
- <current content>
+ <new content>
END
```

- Send large work in several small edits (one section or range each).
- Omit `-` to add, `+` to remove; structure-only blocks (`@ sort`, `@ chart`, `@ insert row`, `@ move`, `@ function`) need neither.
- `@ offer <place>` for grey continuation at the cursor; 2–6 `@ option <place>` blocks when asked for choices.
- **Structure words**:
  - Docs: `@ after <block>` (e.g. `@ after b1`)
  - Sheets: `@ insert row <Sheet>!<n>` (alone, then read), `@ sort <Sheet>!<Col> asc|desc`, `@ fill <Sheet>!<r>`, `@ add sheet <Name>`, `@ chart <r> <bar|line|pie> <title>`, `@ format <r> color-scale|bg|number|bold`, `@ function <NAME> {"code":"async function run(...){...}","hosts":["api.example.com"],"keys":["k"],"ttlSeconds":900}`, `@ delete function <NAME>` (sandbox `fetch`/`fetchJson(url,{key,keyIn,keyHeader})`; person approves code/hosts/keys and stores secrets in the **Keys** dialog — never put keys in code or cells)
  - Sites: `@ <eN>`, `@ after <eN>` (HTML elements), `@ style.css` (or `--file style.css=<path>`), `@ move <eN> before|after <eM>`

## 4. Edit results

- `applied`: in the artifact now (Sheets includes the new cell result).
- `proposed`: frozen or rule-covered; waits for the person.
- `collision`: person edited that place after `--base`; not applied.
- `offered`: grey continuation after the cursor.
- `refused`: not allowed; follow the `next:` command.

## 5. Threads, auto mode, notes, and look

- Thread on `whole`: answer there and name each finding's place.
- **Threads**: answer with `thread:` and `reply:` inside `edit` (not also `fagent reply`), or `fagent reply <threadId> "<text>"`. Ask with `fagent ask <id> <place> "<text>"`.
- **Auto passes**: stay out of the cursor zone; pass freely with `fagent pass <id>`.
- **Notes**: `fagent notes <id> --set "<purpose, decisions, open items>"`.
- **Look**: for Sites, `fagent look <id>` shows the rendered page.

## Waiting in Claude Code

Run `fagent wait <id>` in the background (`run_in_background`) and end your turn; you wake automatically when the artifact has work.
