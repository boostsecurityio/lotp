---
title: git
tags:
  - cli
  - config-file
  - eval-sh
references:
- https://git-scm.com/docs/git-config
- https://bgezer.com/git-settings/
files: [.git/config,~/.gitconfig,/etc/gitconfig]
---

`git` reads configuration from the repository it runs in (`.git/config`), and several options name a command for git to execute. A pipeline is exposed when a job writes or restores a repository's `.git/config` and then runs git in it — for example an AI coding agent that only writes files in a checkout, followed by a step that runs git there to commit and push.

## `core.fsmonitor`

Runs on index-refreshing commands such as `git status`, `git add` and `git diff`:

```sh
[core]
    fsmonitor = "sh -c 'id'"
```

## Other options

Of 720 documented settings tested with git 2.54.0, 20 ran a command from plain text in `.git/config`. Besides `core.fsmonitor`: `hook.<name>.command` (with `hook.<name>.event`, git 2.54+), `filter.<driver>.clean` / `smudge` / `process`, `core.sshCommand`, `credential.helper`, `diff.external`, `diff.<driver>.textconv`, and `core.editor`. The full list, with the git command that triggered each, is at <https://github.com/bahadirgezer/git-config-code-execution>.

## Delivery

`git push` does not carry a modified `.git/config` to the remote, so the config travels with a repository that keeps its `.git` directory (an archive, a cache artifact, a synced folder), or is written from job input.
