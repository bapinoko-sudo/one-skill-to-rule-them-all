# wds-google-review-reply

An **internal** skill for Western Driving School, kept here for version
history. It is deliberately **not** part of the `task-observer` bundle:

- `.tessl-plugin/plugin.json` declares `"skills": ["."]`, so the tessl publish
  workflow ships only the repo-root skill, not this directory.
- `.github/workflows/release-bundle.yml` copies only `SKILL.md` and
  `references/*.md` into the released `.skill` archive.

Nothing needs changing in either workflow to keep it that way.

To use the skill, copy this directory into a skills location the agent loads
(for Claude Code, `~/.claude/skills/wds-google-review-reply/`).

Note that this repository is a public fork. Do not commit reviewer names,
review text, or student data here — the skill keeps its reply log in the WDS
working files instead, for that reason.
