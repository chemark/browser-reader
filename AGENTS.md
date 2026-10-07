# Repository Guidelines

## Project Structure & Module Organization

This repository packages the `browser-reader` agent skill. The root `SKILL.md` is the skill manifest and operating guide consumed by agents. `README.md` is the public multilingual user documentation, and `CHANGELOG.md` records releases. Runtime code lives in `scripts/`:

- `scripts/read_browser.sh`: main entry point; uses AppleScript and injected JavaScript to read the active Chrome tab or a supplied URL.
- `scripts/clean_html.py`: dependency-free HTML cleaner used before Markdown conversion.

There is no separate test suite or asset directory at present.

## Build, Test, and Development Commands

Run commands from the repository root.

```bash
bash scripts/read_browser.sh
bash scripts/read_browser.sh https://mp.weixin.qq.com/s/xxx
bash scripts/read_browser.sh --html
bash scripts/read_browser.sh --md
python3 scripts/clean_html.py < sample.html
```

`read_browser.sh` reads the current Chrome tab, opens and reads a URL, or exports `/tmp/browser-reader-article.html` / `/tmp/browser-reader-article.md`. Markdown export requires `pandoc`. The cleaner command is useful for focused checks of HTML-to-Markdown preprocessing.

## Coding Style & Naming Conventions

Keep changes small and explicit. Shell scripts use Bash with `set -euo pipefail`, uppercase variables for shared state, and clear section comments for major modes. Python should stay standard-library only, simple, and readable; use four-space indentation and descriptive constants such as `KEEP_BLOCK` or `DROP`.

Prefer site-specific behavior only when the selector or URL rule is clear. Do not add broad abstractions for a single page type.

## Testing Guidelines

Verify the exact behavior you changed. For browser behavior, test with Chrome running and JavaScript from Apple Events enabled. Check default text output plus any affected export mode (`--html` or `--md`). For `clean_html.py`, use small local HTML fixtures or stdin snippets to confirm preserved and dropped tags.

## Commit & Pull Request Guidelines

Recent history uses short conventional commits, especially `docs: ...` for documentation changes. Follow that style, for example `fix: handle empty article selector` or `docs: update pandoc prerequisite`.

PRs should describe the changed page mode or output mode, list manual verification commands, and mention any documentation updates. If user-visible behavior changes, update `SKILL.md`, `README.md`, and `CHANGELOG.md` together.

## Release

1. Bump the `version` field in `SKILL.md` and update its usage notes.
2. Add a `CHANGELOG.md` entry headed `## vX.Y.Z (YYYY-MM-DD)`.
3. After `git push`, GitHub Actions creates the release from the `SKILL.md` version. Do not create tags manually.

## Documentation

- After code changes, check every feature description, limitation, and prerequisite against actual behavior. Do not copy from older docs.
- Limitations list only real constraints (platform, dependencies, things it cannot do). Usage belongs in the usage section.
- Prerequisites list install and configuration dependencies (Chrome settings, `pandoc`), not limitations.
- When a change touches several docs (`SKILL.md`, all four `README.md` languages), check each one.

## Security & Configuration Tips

This skill depends on macOS, Google Chrome, `osascript`, and optional `pandoc`. Do not log cookies, tokens, or private page content in commits. Temporary exports belong in `/tmp`, not the repository.
