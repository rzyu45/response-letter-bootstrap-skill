---
name: response-letter-bootstrap
description: "Bootstrap a complete IEEE-style response letter folder from a raw reviewer-comments file, wire up the xelatex+biber compilation toolchain, and upload the folder as a private GitHub repo. Use when the user says \"写回复信\", \"draft response letter\", \"response to reviewers\", \"bootstrap response\", \"回复信模板\", or when they have just received a decision letter and need to start drafting replies. Trigger whenever the user has a reviewer-comments markdown/text and a paper title + manuscript ID and wants the LaTeX scaffold ready to fill in — do NOT wait for them to explicitly ask for a .latexmkrc or a GitHub repo, those come as part of the scaffold."
argument-hint: [comments-file] [target-folder]
allowed-tools: Bash(*), Read, Write, Edit, Grep, Glob
---

# Response Letter Bootstrap

Turn a raw reviewer-comments file into a **self-contained, compile-ready LaTeX response-letter folder**, then **upload it as a private GitHub repo**. The user fills in the actual responses afterward — this skill does not draft technical content.

## When to use

Trigger whenever **all three** of these are true:

1. The user has a decision letter / reviewer comments (markdown, txt, or pasted from ScholarOne / Manuscript Central / similar).
2. The user wants a LaTeX scaffold they can start writing replies into.
3. The paper has a known title and manuscript ID (or a proof PDF the skill can extract them from).

If any of these is missing, ask for it before running the skill.

## What the skill produces

A folder (default name: `<manuscript-id>-R<round>-response`) containing:

```
<target>/
├── main.tex           # Scaffold with every Comment transcribed verbatim,
│                      # empty Response + Modi placeholders.
├── response.cls       # Fetched from the remote template repo at run time.
├── ref.bib            # Copied from a user-supplied bib path, or empty stub.
├── .latexmkrc         # xelatex + biber config (from templates/latexmkrc).
├── .gitignore         # LaTeX build artifacts (from templates/gitignore).
└── .vscode/
    └── settings.json  # LaTeX Workshop recipe (from templates/vscode-settings.json).
```

And a private GitHub repo (via the user's existing `gh` auth) tracking `main`.

## The template repository

The `response.cls` file and the overall class conventions come from a standalone public repo:

> **`rzyu45/response-letter-template`** — `https://github.com/rzyu45/response-letter-template`

The skill clones it with `git clone --depth=1` at invocation time and copies `response.cls` into the target folder. **Do not bundle a cached copy of `response.cls` inside this skill.** The template evolves (new environments, margin tweaks, colors) and keeping a single source of truth prevents drift.

## Inputs

| Input | Required | How to obtain |
|---|---|---|
| `comments_file` | yes | A markdown/text file with the editor + reviewer comments. Usually the decision letter exported or pasted into markdown. |
| `paper_title` | yes | Full title of the submitted paper. Ask the user, or extract from the first page of a ScholarOne proof PDF if one is nearby. |
| `paper_id` | yes | Manuscript ID (e.g. the ScholarOne submission ID). Same sources as title. |
| `round` | yes | Revision round number (1, 2, ...). Default to 1 if not specified. |
| `target_folder` | no | Where to write the folder. Default: sibling of the comments file, named `<paper_id>-R<round>-response` (sanitized to be GitHub-safe). |
| `bib_path` | no | Path to an existing `.bib` file to copy into the folder. If absent, create an empty `ref.bib` stub. |
| `repo_visibility` | no | `private` (default) or `public`. In-review papers → private. |

If a proof PDF is available next to the comments file, read page 1 to pull `Manuscript ID`, `Title`, and `Authors` automatically. Don't make the user re-type metadata that is already in the file.

## Workflow

### 1. Gather and verify inputs

- Confirm `comments_file` exists and is readable text.
- Extract or confirm `paper_title` and `paper_id`.
- Decide `target_folder` name and verify it does not already exist — **refuse to overwrite**.
- Sanitize the folder name into a GitHub-safe string (alphanumeric + `-`).

### 2. Parse the comments file into structured sections

Read the file and extract this structure:

```json
{
  "editor": {
    "leading": "<leading paragraph text verbatim, or null if editor has no prose before the numbered list>",
    "comments": ["<problem 1 verbatim>", "<problem 2>", ...]
  },
  "reviewers": [
    {
      "leading": "<reviewer's overall assessment paragraph(s) verbatim>",
      "comments": ["<numbered comment 1 verbatim>", "<numbered comment 2>", ...]
    },
    ...
  ]
}
```

**Parsing rules (critical — numbering must be faithful to what the reviewer wrote):**

- The **leading paragraph** is everything from the start of an Editor/Reviewer section up to (but not including) the first numbered item. It may span multiple paragraphs; preserve paragraph breaks as blank lines.
- **Numbered items** start with `1.`, `1)`, `(1)`, or similar. Keep each item verbatim, including any embedded math. **Do not** renumber, summarize, paraphrase, split, or merge items.
- If the source is markdown with HTML `<font>` tags (ScholarOne pastes often are), strip the tags but keep the text unchanged.
- If a leading paragraph ends with a colon (e.g. `... the following points should be addressed:`), keep the colon.
- Some reviewers provide no numbered items at all — just a paragraph. Treat the whole thing as a single `leading` with an empty `comments` array.

**Count check before writing.** Count the numbered items in the source, count the resulting `comments[]` entries, and abort with a clear error if they differ. This prevents silently dropping a comment — the most important failure mode.

### 3. Fetch `response.cls` from the template repo

```bash
TMP=$(mktemp -d)
git clone --depth=1 https://github.com/rzyu45/response-letter-template.git "$TMP"
cp "$TMP/response.cls" <target>/response.cls
rm -rf "$TMP"
```

Always pull from the remote at run time; never cache `response.cls` in this skill.

### 4. Write `main.tex`

Use the skeleton at `templates/main-tex-skeleton.tex` as the outer shell. Fill in four things:
- `\papertitle` / `\paperid` from inputs
- The `R2E` block (editor section)
- One `R2R` block per reviewer
- Nothing else — do not touch the preamble, TOC, or bibliography lines

**Writing pattern — same `Comment` / `Response` / `Modi` structure for both leading paragraphs and numbered items.** Using the same three environments everywhere keeps the skill simple and keeps every block visible in the PDF's table of contents. The side effect is that the numbered comments will appear as `Comment X-2 … X-N` instead of `X-1 … X-(N-1)` (because the leading paragraph becomes `Comment X-1`). **This is accepted by design** — the user has decided that uniform structure is worth the numbering offset.

For **every** Comment — leading paragraph and numbered items alike — emit:

```latex
\begin{Comment}
<comment text verbatim from source>
\end{Comment}
\begin{Response}
%% TODO
\end{Response}
\begin{Modi}
%% TODO
\end{Modi}
```

Notes:
- Leave `Response` and `Modi` bodies as `%% TODO`. The skill never drafts technical content — the user explicitly wants placeholders.
- Emit a `Modi` block for every comment so the user has a consistent template to fill in; they can delete individual ones case-by-case.
- Do **not** add extra wording ("We thank the reviewer…") inside `Response` or `Modi`. The whole point of bootstrapping is that the user writes the responses themselves.
- A reviewer with only a leading paragraph and no numbered items still gets one `Comment`/`Response`/`Modi` triple for the leading paragraph.

### 5. Drop config files

Copy verbatim from this skill's `templates/` folder into `<target>/`:
- `templates/latexmkrc` → `<target>/.latexmkrc`
- `templates/gitignore` → `<target>/.gitignore`
- `templates/vscode-settings.json` → `<target>/.vscode/settings.json`

Copy `bib_path` (if supplied) to `<target>/ref.bib`; otherwise create an empty stub so biblatex doesn't error out:

```bibtex
% Placeholder — add real entries here.
@misc{placeholder,
  author = {Author},
  title  = {Title},
  year   = {2025}
}
```

### 6. Initialize git and push to a private repo

```bash
cd <target>
git init -b main
git add -A
git commit -m "feat: initial <paper_id> R<round> response letter"

gh repo create <folder-name> \
  --<visibility> \
  --source=. \
  --remote=origin \
  --description "<paper-id> R<round> response letter" \
  --push
```

Use the user's existing `gh auth`. Do not prompt for tokens. Do not set `user.name` / `user.email` overrides — rely on the user's git config. If `gh auth status` fails, stop and ask the user to run `gh auth login` themselves.

Default visibility is **private**. Response letters for in-review papers are sensitive.

After push, print the repo URL and run `git status` to confirm the working tree is clean.

### 7. Report

Show a short summary:
- Target folder path
- Repo URL + visibility
- Counts: N editor comments, N reviewers × N comments each (so the user can eyeball that nothing was dropped)
- A one-line next step: *"Open `<target>/main.tex` and fill in the `%% TODO` blocks."*

## Rules this skill must obey

1. **Verbatim transcription.** Never paraphrase or reorder comments. If markdown has HTML tags, strip them but keep the text. If math appears, keep the math. The skill is a transcriber, not an editor.
2. **No drafted responses.** `Response` and `Modi` bodies are always `%% TODO`.
3. **Same environment everywhere.** Leading paragraphs and numbered items both go in `Comment` / `Response` / `Modi` triples.
4. **Count-check before writing.** Count numbered items in the source, count entries in the parsed structure, abort on mismatch.
5. **Ask before overwriting.** If the target folder already exists, stop and ask.
6. **Private by default.** In-review papers stay private unless the user explicitly says otherwise.
7. **Remote template fetch, no bundling.** Always clone `rzyu45/response-letter-template` at invocation time.

## Common pitfalls

- **Reviewer 2-style two-paragraph leading** (summary of contributions + a "however, clarity needs improvement" paragraph): both paragraphs belong inside the same `Comment` block, separated by a blank line.
- **ScholarOne paste with `<font color="#74B602">`** is valid markdown with embedded HTML. Strip the tags but keep the inner text — the color is not meaningful to the response letter.
- **A reviewer with no numbered items** (e.g. "Your paper is excellent.") still gets its own `R2R` block with a single Comment/Response/Modi triple for the leading paragraph.
- **Paper IDs with slashes, spaces, or unusual punctuation** — sanitize into a GitHub-safe repo name (alphanumeric + `-`).
- **Missing `gh` auth** — if `gh auth status` fails, ask the user to run `gh auth login` rather than trying to push with raw git.

## Templates

See `templates/` in this skill folder:
- `templates/main-tex-skeleton.tex` — outer shell of `main.tex`
- `templates/latexmkrc` — xelatex + biber latexmk config
- `templates/gitignore` — LaTeX build artifact patterns
- `templates/vscode-settings.json` — LaTeX Workshop recipes (latexmk default, no auto-clean)

`response.cls` is deliberately not in `templates/`. It is always fetched from the remote template repo at run time so the skill stays in sync with upstream changes.
