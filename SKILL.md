---
name: dotfiles-manage
description: Manage dotfiles in $HOME tracked by the bare repo at ~/.cfg (the myconfig alias, git --git-dir=$HOME/.cfg/ --work-tree=$HOME). Use when the user mentions myconfig, or asks to edit, stage, commit, or push tracked $HOME files such as ~/.zshrc, ~/.gitconfig-* or agent harness instruction files, or to commit agent skill symlinks. Not for editing skill content in a skill that is its own git repo (commit in that repo), or for creating new skills or creating, retargeting or repairing skill links (use the skill-management skill); this skill commits the resulting link changes.
---

# Dotfiles Manage

Manage dotfiles tracked via the bare-repo pattern using the `myconfig` alias.
The rules below stand on their own. Where the user's standing git, push and
command-safety rules are stricter, follow those as well.

## Setup

The alias is defined in `~/.zshrc`:

```bash
alias myconfig='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'
```

Aliases are not available in non-interactive agent shells. Use the explicit
command instead:

```bash
/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME <subcommand>
```

**zsh gotcha:** do not store the command in a variable (`CFG="/usr/bin/git
--git-dir=…"; $CFG status`). zsh does not word-split unquoted `$VAR`, so it
tries to run a single program literally named `/usr/bin/git --git-dir=…` and
fails with "no such file or directory". Use the explicit command above, or a
shell function:

```zsh
myconfig() { /usr/bin/git --git-dir="$HOME/.cfg/" --work-tree="$HOME" "$@"; }
```

## Usage

```bash
myconfig status
myconfig diff -- <path>                       # only your changes, unstaged
myconfig diff --cached -- <path>              # nothing you did not stage
myconfig add -- <path>...
# commit, when the user asks for one
myconfig remote get-url --push --all origin   # exactly one URL, the expected repo
myconfig branch --show-current                # main
myconfig diff --cached                        # only this task's changes
myconfig commit -m "message"

# push, only when the user asks for it
myconfig remote get-url --push --all origin   # check again
myconfig branch --show-current                # main
myconfig push --no-follow-tags origin refs/heads/main:refs/heads/main
```

## Tracked Files

Check with `myconfig ls-files` (run from `$HOME`, or paths are shown relative
to the current directory). Typical tracked files:

- Shell: `~/.zshrc`, `~/.zshenv`, `~/.p10k.zsh`
- Git: `~/.gitconfig` and any included `~/.gitconfig-*` files
- Agent harness instruction files (for example `~/.claude/CLAUDE.md`,
  `~/.codex/AGENTS.md`, `~/.copilot/copilot-instructions.md`)
- Declarative agent settings and plugin configuration (for example
  `~/.claude/settings.json`, `~/.copilot/config.json`)
- Generated machine-state inventories (for example
  `~/.config/dotfiles/agents.txt` and `~/.config/dotfiles/skills.manifest`,
  recording CLI versions, plugin marketplaces, enabled or installed plugins
  across Claude, Codex, and Antigravity, and skill sources)
- A generated Homebrew inventory (for example `~/.config/dotfiles/Brewfile`
  from `brew bundle dump`), recording taps, formulae, casks and Mac App Store
  apps so that `brew bundle install` can restore them
- Agent skill directories whose entries are symlinks to a shared skills
  directory

Generated inventories are usually refreshed and staged by a `pre-commit` hook,
so expect them in your commits. Never hand-edit them. To change what they
record, change the machine (for example `brew install` or `brew uninstall`)
and commit; the hook captures the new state. If the hook can be skipped (for
example with an environment variable), a skipped commit leaves them stale
until the next normal commit.

When a skill is its own git repo, its content is **not** tracked here. Commit
skill changes in that repo, not via `myconfig`.

Plugin clones and harness caches (for example `~/.claude/plugins/`,
`~/.codex/plugins/`, `~/.gemini/config/plugins/`) are not tracked directly
either; track plugins through declarative settings and generated inventories
instead.

## Harness Instruction Files

If the harness instruction files only point to a shared rules source (a rules
skill or shared document), change the rules there, not in the harness files.
Edit a harness file only to change the pointer or something genuinely
harness-specific.

## Committing

- `main` is the expected branch for `~/.cfg`: commit dotfiles directly on it
  and push there. Do not create feature branches or open pull requests for
  dotfile changes unless the user asks for one. A commit procedure's stop on
  `main` applies to normal repositories, not to this one.
- Check the target repository before every commit and push. Run
  `myconfig remote get-url --push --all origin`: it must print exactly one URL,
  and that URL must name the same host, owner and repository as the expected
  dotfiles remote (ignore only the HTTPS/SSH form and a trailing `.git`). The
  expected remote is the one the user's standing instructions name for this
  machine, or the one the user confirms in the current task. If the lookup
  fails, prints more than one URL, or names a different repository, or no
  expected remote is known, show the push URL and ask; never commit to or push
  a repository you have not matched.
- Push only with an explicit remote and refspec,
  `myconfig push --no-follow-tags origin refs/heads/main:refs/heads/main`, so
  git's `pushRemote`, `pushDefault`, `remote.origin.push` or `push.followTags`
  settings cannot send it to another repository or branch or publish tags.
- Check the branch before every commit (`myconfig branch --show-current`). If
  it is not `main`, for example one left over from an earlier session, stop
  and ask before committing. Don't commit to it and push.
- Follow this repository's existing message conventions, and add the
  harness's co-author trailer when the user's rules ask for one. Where the user
  has a commit procedure installed, take only its message and trailer rules;
  the target, branch, identity and staging rules here still apply. Use the repository's existing commit identity; if none is
  configured, use a one-off `myconfig -c user.name=… -c user.email=… commit …`;
  never write git config to fix it.
- The bare repo usually has unrelated, pre-existing modifications. Stage
  **explicit paths only** (`myconfig add -- <path>`). Never use `add -A`,
  `add .`, `add -u`, or `commit -a`, and never stage a file you did not change
  in this task. Before staging a file, check both `myconfig diff -- <path>`
  and `myconfig diff --cached -- <path>`: if either holds changes you did not
  make, stop and ask rather than staging it. Before
  committing, read the full staged patch (`myconfig diff --cached`): it must
  hold only your changes. If unrelated changes are already staged, leave them
  in place and ask.
- Without extra confirmation: non-destructive edits to paths the user has
  marked as trusted, staging your own changes, and committing when the user
  asks for a commit.
- Push to `main` only when the user asks for the push; that request is the
  confirmation for a direct push to `main`.
- Always confirm first, naming what will change:
  - any git config change, in any scope, including `~/.gitconfig*` edits that
    change git behaviour;
  - force pushes, history rewrites, `reset --hard`, `clean`, and deleting
    branches;
  - edits to other dotfiles (`~/.zshrc`, `~/.ssh/config`, …): summarise the
    change first.
- Confirm before deleting a tracked file (`myconfig rm`, or removing it from
  `$HOME`). Name the file and the reason, and wait for an explicit yes.
- Run one command per call for routine checks so auto-approval patterns match.

## Guardrails

- Never use plain `git` for dotfile operations in `$HOME`.
- Never run `git init` in `$HOME`.
- Never expose the bare repo to normal git commands (for example by setting
  `GIT_DIR` globally or creating `$HOME/.git`).
