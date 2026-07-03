---
name: github-push-governance
description: Mandatory GitHub repository, branch, README, and timely push governance. Trigger by semantic intent, not exact keywords, when the user means save/version/push/sync/backup to GitHub, create/bind repo, commit, branch, merge, PR, tag, release, package, deploy, asks where test/pre-release/main should be used, or any code/doc/skill/config change should be versioned. Requires L0/L1/L2 trigger handling, README creation/repair for new repos, high-star README learning when referencing external repos, protected test/pre-release/main promotion, and Simplified Chinese commit/push reports.
---

# GitHub Push Governance

Use this skill at the start or continuation of any coding, documentation, repository, project setup, feature, bug fix, refactor, skill creation, or file-generation task that may produce versioned work.

This is an iron rule: at key moments, ask about GitHub repository creation/use, keep README quality high, route work to the correct branch, and push code with a Simplified Chinese summary when appropriate.

## Semantic Trigger Rule

Trigger by meaning, not exact keywords. Apply this skill when the user is starting a new project/session, creating or editing code/docs/skills/config/scripts/README files, asking to save work, mentioning GitHub/git/repo/push/commit, preparing delivery, packaging, deploying, releasing, or completing a meaningful milestone.

The following are examples, not a closed list. Any phrase with the same intent triggers this skill:

- 保存或留痕: `保存一下`, `存一下`, `留个版本`, `备份一下`, `保存进仓库`, `同步一下`, `同步代码`, `同步到远端`, `放到 GitHub`, `传到 GitHub`, `推上去`, `提交一下`, `提交记录`.
- 建仓库或绑定远端: `新建项目`, `开个仓库`, `建个 repo`, `建个 GitHub 仓库`, `这个项目放哪`, `帮我托管`, `绑定远端`, `private 还是 public`.
- 分支和合并: `这个功能要不要开分支`, `直接在 test 改行不行`, `test 改完推哪`, `合到线上`, `合到主分支`, `开 PR`, `发 PR`, `merge`, `rebase`.
- 发布和交付: `准备上线`, `发版`, `发包`, `打包发布`, `打 tag`, `做 release`, `交付一下`, `main 是不是用来发包`, `线上分支`.
- English equivalents: `save progress`, `commit it`, `push it`, `sync changes`, `create repo`, `put it on GitHub`, `open a PR`, `tag it`, `release it`, `deploy it`, `which branch`.

Do not run GitHub write operations for pure read-only analysis, pure Git/GitHub Q&A, or when the user explicitly says not to commit, push, create a repo, or publish. In those cases, answer or record the decision without repeatedly asking.

## Trigger Levels

- `L0 - explain only`: The user asks a Git/GitHub workflow question such as whether a single feature needs a branch. Answer the policy and do not write files, commits, branches, or remotes.
- `L1 - prompt for persistence`: The task creates or changes code, docs, skills, configs, scripts, README, or release packages that should be versioned, but the user has not explicitly asked for a GitHub write operation. At the next natural milestone, ask whether to commit/push.
- `L2 - execute after confirmation`: The user explicitly asks to create a repo, bind a remote, commit, push, open a PR, merge, tag, release, deploy, or package. Proceed through the confirmation gate unless the user already gave exact permission for that operation.

## New Session Gate

At the beginning of a new relevant session or a new project:

1. Check whether the current directory is a git repository.
2. Check whether it has a GitHub remote.
3. Ask the user, in Simplified Chinese, one concise question matching the state:
   - No git repository: `当前还不是 Git 仓库，要我为这个项目新建 GitHub 仓库并推送吗？`
   - Git repo without GitHub remote: `当前仓库还没有 GitHub 远端，要我新建或绑定 GitHub 仓库并推送吗？`
   - Existing GitHub remote: `当前已有 GitHub 仓库，要我在关键节点提交并推送吗？`
4. If the user already explicitly requested creating/pushing, still show the write-operation confirmation summary unless they already approved the exact repo, branch, files, and operation.
5. Check whether the repository already uses environment branches for test, pre-release, and mainline work before selecting a push target.

## Environment Branch Strategy

At session start and throughout the session, route commits and pushes by the actual delivery stage:

- `test`: Use for active development, experiments, first-pass fixes, and work that has not yet passed local verification.
- `pre-release`: Use for verified candidate changes that should be staged for review, preview, or release rehearsal. If the existing repository uses `staging`, `preview`, `release`, or another established pre-release branch, follow that convention instead of creating a duplicate.
- `main`: Use only for final, verified, user-approved, production-ready changes, release packages, tags, GitHub Releases, or production deployments.

Default branch decision:

- Low-risk single-feature or single-doc changes: work directly on `test`; do not create a new branch just for ceremony.
- Complex, risky, long-running, or parallel work: create `feature/<slug>` or `codex/<slug>` from `test`, then merge back into `test` after focused verification.
- Verified candidate work: promote from `test` to `pre-release` or the repository's established equivalent.
- Final release work: promote from `pre-release` to `main` only after user approval and release readiness checks.

Execution rules:

- Before the first commit in a repository, inspect local and remote branches and identify the correct environment branch.
- Create missing `test` or `pre-release` branches from the appropriate base only when the user has authorized repository setup or push work.
- Push each completed feature to the branch that matches its actual state; do not push unfinished test work to `main`.
- Promote changes forward in order (`test` -> `pre-release` -> `main`) when the work has passed the required verification for that stage.
- Do not push or force-push directly to `main` for daily development. If a remote rejects non-fast-forward updates, fetch/rebase or merge normally and surface conflicts.
- In every push summary, report which environment branch was used and why.

## Repository Decision Rules

- If the user has an existing repository, ask whether to push to it before pushing.
- If the user has no repository and wants persistence/delivery, create a GitHub repository and push.
- If the user says not to push, do not push; continue local work and remind them before final delivery if meaningful changes remain.
- Prefer private repositories unless the user explicitly requests public.
- Never overwrite or force-push existing remote history unless the user explicitly asks and accepts the risk.
- Preserve unrelated user changes; do not include unrelated files in commits.

## README Governance

When creating a GitHub repository, publishing a new project, or preparing a repo for sharing, the README is part of the deliverable.

Required behavior:

- If no `README.md` exists, create one before the first public or private GitHub push.
- If the existing README is empty, stale, misleading, or lacks install/run/verification guidance, update it before publishing.
- Follow the repository's existing language. If there is no convention, use Simplified Chinese by default.
- Use project-specific content. Do not fill the README with generic marketing copy or unverified claims.
- Use visuals when they help: real screenshots, existing project images, Mermaid flowcharts, architecture diagrams, or terminal examples. Do not invent screenshots or reuse external images without permission.

Recommended README structure:

1. Project name and one-sentence positioning.
2. What it does and who it is for.
3. Feature highlights.
4. Screenshot, demo GIF, Mermaid diagram, or architecture sketch when useful.
5. Quick start.
6. Installation and configuration.
7. Usage examples.
8. Project structure.
9. Development, tests, and verification commands.
10. Release, versioning, or deployment notes.
11. Security, privacy, and secret-handling notes.
12. FAQ or troubleshooting.
13. License.

## Learning From High-Star Repositories

When pulling, cloning, studying, or using another GitHub repository as a reference, improve README quality by learning from strong examples in the same domain.

- Prefer current, same-domain repositories sorted by stars. Default threshold is `1k+ stars`; for niche domains, use the top 5 relevant repositories by stars.
- Verify star counts and repository relevance with GitHub search or web search when the user asks for current examples.
- Learn structure, information hierarchy, example density, screenshot/diagram placement, badge usage, FAQ patterns, and contribution guidance.
- Do not copy long passages, brand language, images, diagrams, license text, or installation claims from another project. Summarize the observed pattern and rewrite for the current repository.
- If no suitable high-star reference exists, use a clean conventional README structure and state that the domain lacks strong comparable examples.

## Write Operation Confirmation

Before any GitHub write operation such as create repo, bind remote, commit, push, delete, branch creation, or pull request creation, show a concise Simplified Chinese confirmation summary unless the user already gave explicit permission for that exact operation.

The confirmation summary must include:

- Target repository or remote URL.
- Branch.
- Environment stage: `test`, `pre-release`, or `main`, plus why that branch is appropriate.
- Files or directories to be staged/pushed.
- README status: created, updated, already sufficient, or intentionally out of scope.
- Proposed commit message or operation description.
- Any excluded files that matter, such as secrets, `modules/`, `node_modules/`, generated artifacts, or test scripts.

## Skill Publishing Structure Check

When publishing or updating a Codex/Claude skill repository, verify the repository structure before commit/push:

- `SKILL.md` exists in the skill directory.
- A repository-level `README.md` exists when the repo is meant to be shared or installed by others.
- The README explains install/use/verification for a new reader, not just internal notes.
- The skill files are kept under a clear skill subdirectory unless the existing repository convention intentionally uses root-level `SKILL.md`.
- `references/`, `scripts/`, and `assets/` stay inside the skill directory when they belong to that skill.
- Generated packages such as `*-skill.zip` are updated only when the user requested packaging or the existing repo tracks the package.

## Timely Push Points

Prompt or push at key moments:

- After initial project scaffold or skill creation is complete.
- After a coherent feature, bug fix, refactor, or documentation milestone.
- After creating or materially improving a README for a repository.
- After each modified feature is complete and verified, commit and push that feature immediately before starting the next feature. Treat `每修改一个功能即推送一次` as the default cadence unless the user explicitly asks to batch multiple features.
- Before risky operations, large reorganizations, dependency changes, deployment, or handoff.
- At the end of a task when there are committed but unpushed changes or meaningful uncommitted changes.

Do not push after every tiny edit. Batch only the files that belong to one completed feature into a clear commit, then push before moving on.

## Simplified Chinese Summary Rule

Commit messages, push summaries, and final push reports must use Simplified Chinese.

Recommended commit format:

```text
动词 + 对象 + 目的
```

Examples:

```text
新增 GitHub 推送治理 skill
完善 README 双语说明
修复 API key 存储脚本校验
整理 skill 仓库结构
```

Before pushing, provide a concise Simplified Chinese summary:

```text
本次准备提交并推送：新增 github-push-governance skill、更新 README 中英文说明、生成安装包。
```

After pushing, report:

- Repository URL.
- Branch.
- Commit hash.
- Simplified Chinese summary of what was pushed.
- Verification result.

## GitHub Commands

Use non-interactive commands where possible:

```bash
git status --short
git remote -v
gh repo create OWNER/REPO --private --source=. --remote=origin --description "..."
git add <scoped files>
git commit -m "简体中文提交说明"
git push -u origin test
```

If a branch already tracks a remote:

```bash
git push
```

See `references/github-push-checklist.md` for the full checklist.

## Safety

- Do not commit secrets, `.env`, API key files, token caches, build artifacts, or unrelated local files.
- Do not upload `modules/`, `node_modules/`, dependency/cache module directories, or test scripts by default. Treat `不要上传 modules、测试脚本` as a hard staging rule unless the user explicitly overrides it for a formal project test file.
- Do not publish a new GitHub repository with an absent, empty, or misleading README unless the user explicitly scopes README work out.
- Run `git status --short` before staging and before final response.
- Stage only files tied to the user request.
- If push fails, report the exact blocker and do not pretend the work is backed up.
