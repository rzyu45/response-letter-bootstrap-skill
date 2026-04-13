# response-letter-bootstrap

A Claude Code skill that turns a raw reviewer-comments file into a **self-contained, compile-ready LaTeX response-letter folder** and uploads it as a private GitHub repo — so you can open `main.tex` and start writing replies immediately instead of copy-pasting boilerplate.

Pairs with the [response-letter-template](https://github.com/rzyu45/response-letter-template) LaTeX class (`response.cls`).

## What it does

Given:
- a reviewer-comments markdown/text file,
- a paper title,
- a manuscript ID,
- (optionally) a `.bib` file and a target folder name,

the skill produces:

```
<paper-id>-R<round>-response/
├── main.tex           # Every Comment transcribed verbatim into Comment/Response/Modi triples.
│                      # Response and Modi bodies are empty `%% TODO` placeholders.
├── response.cls       # Fetched from rzyu45/response-letter-template at run time.
├── ref.bib            # Copied from a user-supplied bib, or an empty stub.
├── .latexmkrc         # xelatex + biber latexmk config.
├── .gitignore         # LaTeX build artifacts.
└── .vscode/
    └── settings.json  # LaTeX Workshop recipe (latexmk, no auto-clean).
```

…and (unless told otherwise) initializes git and pushes it to a **private** GitHub repo via `gh`.

## Design principles

- **Verbatim transcription, no drafted content.** The skill copies every editor and reviewer comment word-for-word, but never writes a response. The point of "bootstrap" is to eliminate the mechanical setup so the user can focus on writing the actual replies.
- **Count-check before writing.** It counts numbered items in the source and aborts if the parsed structure doesn't match — the one failure mode worth preventing is silently dropping a comment.
- **Remote template fetch, no bundling.** `response.cls` is always fetched from [response-letter-template](https://github.com/rzyu45/response-letter-template) at run time, so the skill stays in sync with upstream class evolution.
- **Private by default.** Response letters for in-review papers are sensitive.

## Install

Clone into your personal Claude Code skills directory:

```bash
git clone https://github.com/rzyu45/response-letter-bootstrap-skill.git \
  ~/.claude/skills/response-letter-bootstrap
```

Claude Code picks up skills from `~/.claude/skills/` automatically. Reload your session (or restart) and the skill will be available.

## Trigger

The skill triggers on phrases like:

- *"draft a response letter"* / *"写回复信"*
- *"bootstrap response"* / *"回复信模板"*
- *"response to reviewers"*
- or any request that supplies a reviewer-comments file plus a paper title and manuscript ID.

## Requirements

- `gh` CLI authenticated to GitHub (`gh auth login`) — used for the private repo push.
- `git`, `xelatex`, `biber`, `latexmk` on `PATH` — for compiling the generated folder.
- A clone of the [response-letter-template](https://github.com/rzyu45/response-letter-template) class isn't needed locally; the skill fetches `response.cls` at run time.

## Repository layout

```
response-letter-bootstrap/
├── SKILL.md                      # The skill definition Claude reads.
├── README.md                     # This file.
└── templates/
    ├── main-tex-skeleton.tex     # Outer shell of main.tex.
    ├── latexmkrc                 # xelatex + biber config.
    ├── gitignore                 # LaTeX build artifact patterns.
    └── vscode-settings.json      # LaTeX Workshop recipes.
```

`response.cls` is deliberately not bundled — it lives in the companion template repo and is fetched at invocation time.

## License

MIT.
