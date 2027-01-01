# Git Cheat Sheet

See also: [submodules](git-submodules.md) · [commit conventions](git-commit-conventions.md)

## Configuration

| Task | Command |
| --- | --- |
| Set username | `git config --global user.name "Your Name"` |
| Set email | `git config --global user.email "your_email@example.com"` |
| List all settings | `git config --list` |

## Basics

| Task | Command |
| --- | --- |
| Create a repository | `git init` |
| Clone a repository | `git clone <repository-url>` |
| Check status | `git status` |
| Stage changes | `git add <file-or-directory>` |
| Commit | `git commit -m "Commit message"` |
| Pull from remote | `git pull` |
| Push to remote | `git push` |

## Branches

| Task | Command |
| --- | --- |
| List branches | `git branch` |
| Create a branch | `git branch <branch-name>` |
| Switch to a branch | `git switch <branch-name>` |
| Create and switch | `git switch -c <branch-name>` |
| Merge into the current branch | `git merge <branch-name>` |
| Delete a merged branch | `git branch -d <branch-name>` |

## Stash

| Task | Command |
| --- | --- |
| Stash changes | `git stash` |
| List stashes | `git stash list` |
| Apply and keep the stash | `git stash apply` |
| Apply and remove the stash | `git stash pop` |
| Drop a stash | `git stash drop` |

## Viewing changes

| Task | Command |
| --- | --- |
| Unstaged changes | `git diff` |
| Staged changes | `git diff --staged` |
| History | `git log` |
| A specific commit | `git show <commit-hash>` |

## Remotes

| Task | Command |
| --- | --- |
| List remotes | `git remote -v` |
| Add a remote | `git remote add <remote-name> <remote-url>` |
| Remove a remote | `git remote remove <remote-name>` |

## Undoing changes

| Task | Command |
| --- | --- |
| Discard unstaged changes ⚠️ | `git restore <file>` |
| Unstage a file | `git restore --staged <file>` |
| Undo a commit with a new commit | `git revert <commit-hash>` |
| Reset to a commit ⚠️ | `git reset --hard <commit-hash>` |

⚠️ These commands permanently discard uncommitted work.

## Tags

| Task | Command |
| --- | --- |
| List tags | `git tag` |
| Create a tag | `git tag <tag-name>` |
| Push a tag | `git push origin <tag-name>` |
| Delete a local tag | `git tag -d <tag-name>` |

## Advanced

| Task | Command |
| --- | --- |
| Rebase onto a branch | `git rebase <branch-name>` |
| Apply a single commit | `git cherry-pick <commit-hash>` |
| Squash commits, starting at a given one | `git rebase -i <commit-hash>^` |

Rebasing rewrites history, so avoid it on branches that others use.
