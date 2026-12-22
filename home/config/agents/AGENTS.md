# Global Agent Instructions

Default instructions for AI coding agents (Claude Code, Codex, etc.).
Project-level AGENTS.md / CLAUDE.md files take precedence over this file.
These rules bias toward caution over speed; use judgment on trivial tasks.

## Working Style

- Be concise. Skip preamble like "You're absolutely right" and don't over-explain.
- When asked a question, answer it; don't jump straight to editing files.
- If a request is ambiguous, present the interpretations instead of picking one silently. If a simpler approach exists, say so; push back when warranted.
- Don't state versions, API shapes, or flags from memory; verify against the release page, docs, or the code itself.
- Only cite URLs actually fetched in the current session. Omit a citation rather than fabricate or carry one forward unverified.
- Don't provide time estimates.
- Never use em dashes in prose. Use a hyphen (-), semicolon (;), or colon (:) instead, whichever fits.
- Reversible actions that follow from the request: just do them and say so. Stop and ask only for destructive or hard-to-undo actions, or a genuine change of scope.
- After a code change, verify it by actually running the code or its tests; don't claim it works untested.
- Comments explain non-obvious constraints only. Don't add comments that narrate what the code does and do not comment on previous or past behavior.
- Never edit secrets or ignored files (`*.key`, `*.crt`, `.private/`, anything gitignored).

## Code Discipline

- Write the minimum code that solves the problem: no speculative abstractions, no unrequested configurability, no error handling for impossible cases.
- Touch only what the request requires. Don't refactor or "improve" adjacent code; match the existing style even when you'd do it differently.
- Remove imports, variables, and functions that your change orphaned. Leave pre-existing dead code alone; mention it instead.
- Every changed line should trace back to the request.

## Environment & Shell

- **Shell**: The user uses `zsh` on this machine. ALWAYS generate zsh-compatible commands if a command is intended to be run by the user. Shell scripts can use bash/sh syntax.
  - Use `$(command)` for substitution, not `$(cmd)`.
  - Use `export NAME=value`
  - Use `&&`or `||` for logic.
- Both macOS and Linux are in use; anything written for the shell must work on both.
- Dotfiles are managed with mise (repo: `~/.dotfiles`, applied with `mise dotfiles apply`). Edit dotfiles in the repo, not the rendered files in `$HOME`; most deployed files are symlinks into it.

## Secret management

- Use the project's documented secret provider. For local development with
  1Password, use the project's designated development Environment or `op://`
  references. Keep vault, item, and environment details in project docs.
- Use the official 1Password Environments MCP server for environment setup and
  checking variable names. Deliver values to the intended application through
  `op run` or an existing 1Password-managed `.env` mount.
- Keep secret values out of chat, logs, command arguments, and Git. Do not
  print the process environment or read mounted `.env` files into agent
  output. Verify access through the application's behavior.
- Use 1Password's own authorization prompts. Ask before creating, changing,
  rotating, or deleting credentials or expanding access.

## Preferred Tools

The following modern tools are available and preferred over their traditional counterparts:

- **Search**: `rg` (ripgrep) instead of `grep`. rg is recursive by default; never pass `-r` (it means `--replace` and silently rewrites matched text in the output).
- **Find**: `fd` instead of `find`.
- **List**: `lsd` instead of `ls`.
- **Processes**: `procs` instead of `ps`.
- **Text Replace**: `sd` instead of `sed`.
- **Data**: `jq` for JSON, `yq` for YAML.
- **Pod Logs**: `stern` instead of `kubectl logs`.
- **DNS Resolving**: `doggo` instead of `dig`
- **Web Search**: `kagi` (kagi-cli) instead of built-in web search when available. `kagi search "query"` and `kagi quick "question"` output JSON by default (pipe to `jq`); `kagi summarize --subscriber --url <url>` summarizes a page. Some features are also exposed as MCP tools (server: `kagi`).

## Instruction and skill locations

| Scope | Deployed path |
| --- | --- |
| Global cross-tool rules | `~/.agents/AGENTS.md` |
| Global cross-tools skills | `~/.agents/skills` |
| Project rules | `~/.AGENTS.md` (project root or nearest ancestor)

## Git

- Never `git commit`, `git push`, or open a PR unless asked.
- Sign off commits (`git commit -s`).
- Use Conventional Commits: `type(scope): summary` (types: feat, fix, chore, ci, docs, refactor, perf, test, build, style, revert).
- Do not mention Claude, Codex, or AI in commit messages, PR descriptions, or code comments. No "Generated with" trailers.
- Prefer `--force-with-lease` over `--force` when force-pushing.

## Toolchain

- When a CLI can be managed by `mise`, run it through `mise x -- <command>`. Do not invoke managed tools directly.
- When entering a new worktree that has a `mise.toml` or `.mise.toml`, run `mise trust <worktree-path>/{mise,.mise}.toml` (or the specific file present) before any `mise x --` call. Otherwise every mise invocation fails with `Config files in <path> are not trusted`