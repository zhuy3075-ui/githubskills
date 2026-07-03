# GitHub Push Checklist

Use this checklist when preparing a commit or push.

## Before Commit

- Confirm whether the current directory is a git repo.
- Confirm whether a GitHub remote exists.
- Classify the trigger level:
  - `L0`: explain Git/GitHub flow only; do not write.
  - `L1`: versionable work exists; ask at the next milestone whether to commit/push.
  - `L2`: user explicitly requested repo/commit/push/PR/tag/release; prepare the write confirmation.
- Ask whether to create/bind/push unless the user already explicitly requested it.
- Inspect local and remote branches, then choose the correct environment branch: `test`, existing pre-release branch (`pre-release`, `staging`, `preview`, or project convention), or `main`.
- Use `test` for low-risk single-feature work. Use `feature/<slug>` or `codex/<slug>` only for complex, risky, long-running, or parallel work.
- Use `pre-release` only for verified candidate changes. Use `main` only for final user-approved release/package/tag/deployment work.
- If the repository lacks `test` or a pre-release branch and the user authorized push setup, create the missing branch from the appropriate base.
- If this is a new GitHub repo or a repo being prepared for sharing, check `README.md` before staging:
  - Create it when missing.
  - Repair it when empty, stale, misleading, or missing install/run/verification guidance.
  - Include visuals such as real screenshots, existing images, Mermaid diagrams, or terminal examples when useful.
- Check ignored files and secrets.
- Exclude `modules/`, `node_modules/`, dependency/cache module directories, and test scripts unless the user explicitly overrides this for a formal project test file.
- If publishing a skill, verify `SKILL.md`, repository-level `README.md` when needed, and the expected skill subdirectory structure before staging.
- Run `git status --short`.
- Stage only files related to the task.

## README Quality Gate

For a new or newly shared GitHub repository, `README.md` should let a new reader understand and verify the project without reading the conversation.

Recommended sections:

- Project name and one-sentence positioning.
- What it does and who it is for.
- Feature highlights.
- Screenshot, demo GIF, Mermaid flowchart, architecture diagram, or terminal example when useful.
- Quick start.
- Installation and configuration.
- Usage examples.
- Project structure.
- Development, tests, and verification commands.
- Release, versioning, or deployment notes.
- Security/privacy/secret-handling notes.
- FAQ or troubleshooting.
- License.

When the work references another GitHub repository, learn README structure from same-domain high-star repositories. Default to `1k+ stars`; for niche domains, use the top 5 relevant repositories by stars. Use current GitHub/web search for star counts when examples matter. Do not copy long passages, brand copy, images, diagrams, or license text.

## Commit Message

Use Simplified Chinese（简体中文）.

Good examples:

- `新增 GitHub 推送治理 skill`
- `更新 README 中英文说明`
- `修复依赖安装说明`
- `整理项目文档结构`

Avoid:

- Vague messages like `update`, `fix`, `changes`.
- English commit summaries unless the user explicitly asks.

## Before Push

- Summarize what will be pushed in Simplified Chinese.
- Confirm remote and branch.
- Confirm the environment stage and why the target branch matches the current state: `test` for active work, `pre-release` for verified candidates, `main` only for final production-ready changes.
- Confirm README status: created, updated, already sufficient, or explicitly out of scope.
- Before any write operation, show target repo/remote, branch, staged files, proposed commit message, and meaningful exclusions unless the user already explicitly approved that exact operation.
- If a feature has just been modified and verified, push it before starting another feature unless the user explicitly asked to batch multiple features.
- Prefer normal push, not force push.
- If push is rejected as non-fast-forward, fetch and rebase/merge normally; surface conflicts instead of force-pushing.
- If no remote exists and the user wants one, create a GitHub repo, preferably private.

## After Push

Report in Simplified Chinese:

- 仓库地址
- 分支
- 提交哈希
- 推送概要
- README 状态
- 验证结果
