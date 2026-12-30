# Setting up Comment Sicko

The `no-comments` skill in this folder spawns a `comment-sicko` subagent. This folder ships the agent definition (`comment-sicko.md`); install it before using the skill.

## Install

1. Pick the scope:
   - **Global** (all projects): `~/.config/opencode/agents/comment-sicko.md` — on Windows, `%USERPROFILE%\.config\opencode\agents\comment-sicko.md`.
   - **Project-local** (one project): `.opencode/agents/comment-sicko.md` at the project root. OpenCode discovers `.opencode` directories from the current directory up to the filesystem root.
2. Copy `comment-sicko.md` from this skill folder to the destination **verbatim**. Do not rewrite the prompt or frontmatter — the skill's review rules depend on its exact behavior.
3. The filename is the agent ID: `comment-sicko.md` → `comment-sicko`, exactly what the skill spawns. Place the file directly under `agents/`; a nested path (e.g. `.opencode/agents/team/comment-sicko.md`) becomes the ID `team/comment-sicko` and the skill will not find it.
4. If the destination already exists, diff it against this folder's copy first. Overwrite only when the user asks; do not silently clobber a customized agent.

## Verify

OpenCode watches the config directory and reloads agents on save — no restart needed (`/reload` forces a full reload). Spawn `comment-sicko` with any small scope: its first output must be exactly `Yes... Ha ha ha... Yes!` followed by its request for scoped files or a diff. Anything else means the wrong file is installed.

## Skill dependencies

The subagent itself needs nothing beyond OpenCode. The full `no-comments` workflow also loads the `why` and `architect` skills and the `principle-fix-root-causes` and `principle-redesign-from-first-principles` principles, all published in the same [Batman313v/skills](https://github.com/Batman313v/skills) repo. Cloning that repo whole (or copying those folders alongside this one) keeps every step of the skill functional.
