# Skill from mbarbarq-dot/hallmark

Source: https://github.com/mbarbarq-dot/hallmark (Hallmark, also published as nutlope/hallmark)
Commit: 04977e15f3dfd6ee4b74c887dac3eb52665d6c92
License: MIT (`LICENSE-hallmark`).

Skill copied: hallmark (from `skills/hallmark/`).

Scripts that reach outside the project, each run only when asked:
- `scripts/imagegen.mjs` calls the Together AI image API, only when `TOGETHER_API_KEY` is set.
- `scripts/theme.mjs photos` downloads photographs from Wikimedia Commons.
- `scripts/install-hook.mjs` adds a PostToolUse lint hook to `.claude/settings.json`; it is not run automatically.
