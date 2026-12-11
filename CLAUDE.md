# HUSSIN

This repository is the user's library of Claude Code skills. Every folder in `.claude/skills/` is a skill that loads automatically in any session opened on this repository.

## When the user sends a skill

The user may send a skill as a GitHub repository link, a link to one skill folder, a pasted `SKILL.md`, or a description of what the skill should do. In every case, add it here:

1. **Get it.** Clone a repository with `git clone --depth 1` into the scratchpad or `/home/user/<owner>/<repo>`, never inside this repository. For a pasted file or a description, write the `SKILL.md` yourself.
2. **Read it** before copying: every `SKILL.md` and every script. Do not add a skill that runs hidden network calls, sends data out, or installs hooks without being asked.
3. **Copy** each skill folder flat into `.claude/skills/<skill-name>/` (keep its scripts and reference files). If a name is already taken, ask the user whether to replace it or rename the new one.
4. **Credit and license.** For copied third-party skills, add the upstream `LICENSE` as `.claude/skills/LICENSE-<source>` and a `README-<source>.md` naming the source URL and commit. Skip a source that has no license allowing copying, and tell the user.
5. **Commit, push and open a pull request** into `main`, listing the skills added. Reply to the user in Arabic.
