<div align="center">

# Git Commands: Common to Advanced

**Git commands from common everyday use to advanced work.**

⭐ If this guide helps you, [star the repo](https://github.com/BhawaniSingh029/git-commands-common-to-advanced) so other people can find it too.

[![Git 2.50](https://img.shields.io/badge/Git-2.50-F05032?logo=git&logoColor=white)](https://git-scm.com/)
[![Every git help -a entry](https://img.shields.io/badge/covers-every%20git%20help%20--a%20entry-2ea44f)](#17-commands-git-uses-internally)
[![Beginner to advanced](https://img.shields.io/badge/level-beginner%20to%20advanced-0969da)](#contents)
<!-- [![GitHub stars](https://img.shields.io/github/stars/BhawaniSingh029/git-commands-common-to-advanced?style=flat&logo=github)](https://github.com/BhawaniSingh029/git-commands-common-to-advanced) -->
<!-- [![GitHub forks](https://img.shields.io/github/forks/BhawaniSingh029/git-commands-common-to-advanced?style=flat&logo=github)](https://github.com/BhawaniSingh029/git-commands-common-to-advanced/fork) -->

[Hindi](https://translate.google.com/translate?sl=en&tl=hi&u=https://github.com/BhawaniSingh029/git-commands-common-to-advanced) ·
[Español](https://translate.google.com/translate?sl=en&tl=es&u=https://github.com/BhawaniSingh029/git-commands-common-to-advanced) ·
[Français](https://translate.google.com/translate?sl=en&tl=fr&u=https://github.com/BhawaniSingh029/git-commands-common-to-advanced) ·
[Deutsch](https://translate.google.com/translate?sl=en&tl=de&u=https://github.com/BhawaniSingh029/git-commands-common-to-advanced) ·
[Português](https://translate.google.com/translate?sl=en&tl=pt&u=https://github.com/BhawaniSingh029/git-commands-common-to-advanced) ·
[العربية](https://translate.google.com/translate?sl=en&tl=ar&u=https://github.com/BhawaniSingh029/git-commands-common-to-advanced) ·
[中文](https://translate.google.com/translate?sl=en&tl=zh-CN&u=https://github.com/BhawaniSingh029/git-commands-common-to-advanced) ·
[日本語](https://translate.google.com/translate?sl=en&tl=ja&u=https://github.com/BhawaniSingh029/git-commands-common-to-advanced)

</div>

You do not need to memorize this page. Read [How Git thinks](#how-git-thinks), then [the everyday path](#the-everyday-path). Come back to a command when you need it.

> [!TIP]
> `git help <command>` opens the full manual. `git <command> -h` prints a short reminder in the terminal.

## Contents

| Start here | Everyday | Going further | Under the hood |
| --- | --- | --- | --- |
| [How Git thinks](#how-git-thinks) | [1. Set up](#1-set-up) | [5. Join work](#5-join-work) | [12. History tools](#12-history-tools) |
| [Words Git keeps using](#words-git-keeps-using) | [2. See what changed](#2-see-what-changed) | [6. Undo and recover](#6-undo-and-recover) | [13. Keep the repository healthy](#13-keep-the-repository-healthy) |
| [The everyday path](#the-everyday-path) | [3. Save a snapshot](#3-save-a-snapshot) | [9. Tags and releases](#9-tags-and-releases) | [14. Patches and email](#14-patches-and-email) |
| [When you are stuck](#when-you-are-stuck) | [4. Branches](#4-branches) | [10. Find the commit that broke something](#10-find-the-commit-that-broke-something) | [15. Other version systems](#15-other-version-systems) |
| [Short recipes](#short-recipes) | [7. Pause work](#7-pause-work) | [11. Ignore files, hooks, and config](#11-ignore-files-hooks-and-config) | [16. Graphical and support tools](#16-graphical-and-support-tools) |
| | [8. Remotes](#8-remotes) | [19. Tricks and methods](#19-tricks-and-methods) | [17. Commands Git uses internally](#17-commands-git-uses-internally) |
| | | | [18. Manual pages that are not commands](#18-manual-pages-that-are-not-commands) |

## How Git thinks

Your work sits in four places.

| Place | What it means |
| --- | --- |
| Working folder | The files you are editing right now. |
| Staging area | The changes you have picked for the next save. Also called the index. |
| Local repository | The history of saves on this computer. Each save is a commit. |
| Remote | A copy on another machine, often GitHub. |

The normal loop is: edit, stage, commit, push.

```mermaid
flowchart LR
    W[Working folder] -- git add --> S[Staging area]
    S -- git commit --> L[Local repository]
    L -- git push --> R[Remote]
    R -- git fetch --> L
    R -- git pull --> W
```

## Words Git keeps using

| Word | What it means |
| --- | --- |
| commit | One saved snapshot, with a message and an id. |
| hash / id | The long id of a commit, like `a1b2c3d`. The short form is enough in commands. |
| branch | A movable name that points at a commit. |
| `HEAD` | Where you are right now. Usually the tip of the current branch. |
| `HEAD~1` | The commit just before `HEAD`. `HEAD~2` is two commits before. |
| `main` | A common name for the primary branch. Older repos use `master`. |
| `origin` | The default nickname of the remote you cloned from. |
| upstream | The remote branch your local branch follows. |
| tracked file | A file Git is already recording. |
| untracked file | A new file Git is not recording yet. |

## The everyday path

```bash
git status
git add -A
git commit -m "Describe why this change exists"
git push
```

Look, choose what to save, save it with a reason, send it to the remote.

## When you are stuck

| You want to… | Command |
| --- | --- |
| See what changed | `git status` and `git diff` |
| Save everything | `git add -A` then `git commit -m "message"` |
| Undo the last commit and keep the changes staged | `git reset --soft HEAD~1` |
| Throw away uncommitted edits in one file | `git restore path/to/file` |
| Undo a commit that other people already have | `git revert <hash>` |
| Find a commit you think you lost | `git reflog` |
| Copy one commit onto this branch | `git cherry-pick <hash>` |
| Find which commit introduced a bug | `git bisect` |
| Stop tracking a file but keep it on disk | `git rm --cached path/to/file` |
| Delete a branch on the remote | `git push origin --delete <branch>` |
| Update this branch with the latest `main` | `git switch main` then `git pull` |
| Publish a rewritten branch without overwriting someone else's new push | `git push --force-with-lease` |

---

## 1. Set up

### `git init`

Creates a new repository in the current folder. Git starts tracking from here.

```bash
git init
git init my-project
```

### `git clone`

Copies an existing repository onto your computer, including its history and a link back to the remote named `origin`.

```bash
git clone https://github.com/owner/repo.git
git clone -b <branch> <url>        # check out that branch instead of the default
git clone --depth 1 <url>          # only the latest commit, useful for a huge repo
git clone --recurse-submodules <url>
```

`--depth 1` is a shallow copy: you get the latest snapshot and a thin history.

### `git config`

Reads or writes Git settings. `--global` saves them for your user account. Without `--global`, the setting belongs only to this repository.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"   # the editor Git opens for messages
git config --global pull.rebase false
git config --list --show-origin
```

A short alias is a nickname for a longer command.

```bash
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --all"
```

### `git help`

Opens documentation.

```bash
git help commit
git help -a          # list every command
git help glossary
```

### `git version`

Prints the installed Git version.

```bash
git version
```

---

## 2. See what changed

### `git status`

Shows the branch, staged changes, unstaged changes, and untracked files.

```bash
git status
git status -sb       # one short line per change
```

### `git diff`

Shows edits that are not staged yet.

```bash
git diff                         # working folder vs staging
git diff --staged                # staging vs last commit (same as --cached)
git diff main                    # current branch vs main
git diff main...feature          # what feature changed since it left main
git diff HEAD~1 -- path/to/file
git diff --word-diff
```

`main...feature` with three dots means: the changes on `feature` after the two branches split.

### `git difftool`

Opens the same comparison in a visual diff program.

```bash
git difftool
git difftool --staged
```

### `git log`

Shows commit history, newest first.

```bash
git log
git log --oneline
git log --oneline --graph --all
git log -p                       # history with the full diff
git log -5                       # only five commits
git log --stat                   # which files each commit touched
git log --since="2 weeks ago"
git log -S 'functionName'        # commits that added or removed that text
git log --follow -- path/to/file
git log --author="Ada"
```

### `git show`

Shows one commit, tag, or file as Git stored it.

```bash
git show                  # the latest commit
git show <hash>
git show v1.2.0:README.md
```

### `git shortlog`

Summarizes `git log` by author, with a count of commits.

```bash
git shortlog -sn
```

### `git blame`

Shows who last changed each line, and in which commit.

```bash
git blame path/to/file
git blame -L 10,30 path/to/file
```

### `git annotate`

The older name for the same idea as `git blame`.

```bash
git annotate path/to/file
```

### `git whatchanged`

An old form of `git log` that prints each commit with its diff. Kept so old scripts still run.

```bash
git whatchanged
```

### `git grep`

Searches the text of tracked files.

```bash
git grep -n "TODO"
git grep -n "TODO" v1.0.0
```

### `git describe`

Builds a readable name from the nearest tag, such as `v1.2.0-3-gabc1234` (tag, then 3 commits later, then a short hash).

```bash
git describe --tags
```

---

## 3. Save a snapshot

### `git add`

Puts changes into the staging area. The commit will save what is staged.

```bash
git add path/to/file
git add -A              # every change in the whole repo: new, modified, deleted
git add .               # every change under the current folder
git add -u              # modifications and deletions of tracked files only
git add -p              # pick hunks one by one
git add -f ignored.log  # stage a file that ignore rules would skip
git add -N new-file     # remember the path now; stage the contents later
```

`-A` looks at the whole repository. `.` looks at the folder you are in, including deletions inside that folder.

### `git commit`

Saves the staged snapshot into history, with your message.

```bash
git commit -m "Add login form"
git commit -am "Fix header spacing"    # stage tracked edits, then commit; skips new files
git commit --amend                     # replace the latest commit
git commit --amend --no-edit           # replace it and keep the same message
```

`--amend` builds a new latest commit. If you already pushed the old one, the next update of that remote branch uses a force push. On a shared branch, prefer `git revert`.

### `git rm`

Removes a file from the working folder and stages that removal.

```bash
git rm path/to/file
git rm -r old-folder/
git rm --cached path/to/file     # stop tracking the file, leave the copy on disk
```

### `git mv`

Renames or moves a tracked file and stages that change.

```bash
git mv old-name new-name
```

### `git notes`

Attaches an extra note to a commit. The note stays outside the commit message, so the commit id does not change.

```bash
git notes add -m "Discussed in review" <hash>
git notes show <hash>
```

### `git restore`

Puts a file back. This is the modern command for “discard edits” and “unstage”.

```bash
git restore path/to/file                 # discard unstaged edits in that file
git restore --staged path/to/file        # unstage, keep the edits in the file
git restore --source <hash> path/to/file # take the file from an old commit
git restore -p path/to/file              # choose hunks
```

During a conflict, `--ours` and `--theirs` pick one side.

In a merge, `--ours` is the branch you are on, and `--theirs` is the branch you are merging in.

In a rebase, Git checks out the other branch and replays your commits on top, so `--ours` is the branch you are rebasing onto, and `--theirs` is your commit being replayed.

```bash
git restore --ours -- path/to/file
git restore --theirs -- path/to/file
git add path/to/file
```

---

## 4. Branches

### `git branch`

Lists, creates, renames, or deletes branch names. By itself it does not switch.

```bash
git branch                         # local branches
git branch -a                      # local and remote-tracking
git branch -r                      # remote-tracking only
git branch -vv                     # each branch and the remote it follows
git branch <name>                  # create, stay where you are
git branch -m <new-name>           # rename the current branch
git branch -m <old> <new>
git branch -d <name>               # delete a merged branch
git branch -D <name>               # delete even if it is not merged
git branch --show-current
```

`-d` refuses to delete a branch that still has commits you have not merged. `-D` deletes that pointer anyway. The commits remain reachable from `git reflog` for a while.

### `git switch`

Moves `HEAD` to another branch. This is the modern command for changing branches.

```bash
git switch <branch>
git switch -c <new-branch>         # create and switch
git switch -                       # previous branch
git switch --detach <hash>         # sit on a commit, not on a branch name
```

### `git checkout`

The older command that both switches branches and restores files. It still works. New habits: `git switch` for branches, `git restore` for files.

```bash
git checkout <branch>
git checkout -b <new-branch>       # create and switch
git checkout -- path/to/file       # discard uncommitted edits in that file
```

The `--` means “the next words are file paths.”

### `git worktree`

Checks the same repository out into a second folder, so one folder can stay on `main` while another is on a hotfix.

```bash
git worktree add ../app-hotfix hotfix/login
git worktree list
git worktree remove ../app-hotfix
```

---

## 5. Join work

### `git merge`

Brings another branch’s commits into the branch you are on. When the histories have both moved, Git creates a merge commit with two parents.

```bash
git merge <branch>
git merge --no-ff <branch>         # always create a merge commit
git merge --squash <branch>        # stage the combined changes, you commit once
git merge --abort                  # give up and return to the pre-merge state
git merge --continue               # after you have fixed conflicts
```

`--squash` does not finish the commit for you. It leaves the result staged so you can write one message.

A conflict means both sides changed the same lines. Git writes markers into the file:

```text
<<<<<<< HEAD
your side
=======
their side
>>>>>>> branch-name
```

Edit the file until only the code you want remains, then:

```bash
git add path/to/file
git merge --continue
```

### `git rebase`

Copies your commits onto the tip of another branch, so the history reads as a straight line.

```bash
git switch feature
git rebase main
git rebase -i HEAD~5               # reorder, squash, reword, or drop the last 5 commits
git rebase --continue
git rebase --skip
git rebase --abort
```

Rebase the commits that are still only on your computer. After other people have those commits, a later push rewrites the branch they already fetched.

### `git cherry-pick`

Copies one existing commit onto the current branch as a new commit.

```bash
git cherry-pick <hash>
git cherry-pick <hash1> <hash2>
git cherry-pick -n <hash>          # apply the changes, do not commit yet
git cherry-pick -x <hash>          # mention the source hash in the message
git cherry-pick --abort
```

### `git revert`

Creates a new commit that undoes an older commit. History stays in place, so this is the safe undo on a shared branch.

```bash
git revert <hash>
git revert --no-commit <hash>      # stage the undo, you commit later
```

### `git mergetool`

Opens a visual tool to resolve conflicts.

```bash
git mergetool
```

### `git rerere`

Short for “reuse recorded resolution.” After you turn it on, Git remembers how you fixed a conflict and can reuse that fix when the same conflict comes back.

```bash
git config rerere.enabled true
```

### `git range-diff`

Compares two versions of the same patch series, for example your branch before and after a rebase.

```bash
git range-diff main@{yesterday} main
git range-diff origin/feature feature
```

### `git merge-tree`

Computes a merge and prints the result. It does not change your files or the staging area.

```bash
git merge-tree $(git merge-base A B) A B
```

---

## 6. Undo and recover

### `git reset`

Moves the current branch pointer. What happens to your files depends on the mode.

```bash
git reset --soft HEAD~1     # undo the commit, keep changes staged
git reset --mixed HEAD~1    # undo the commit, keep changes in the files, unstaged
git reset HEAD~1            # same as --mixed
git reset --hard HEAD~1     # undo the commit and discard those changes in the files
git reset --hard <hash>
```

`--mixed` is the default. `git reset path/to/file` unstages that file and is the older spelling of `git restore --staged`.

> [!WARNING]
> `--hard` throws away uncommitted work in the working folder.

### `git clean`

Deletes files and folders that Git is not tracking. Run the preview first.

```bash
git clean -n          # show what would be deleted
git clean -f          # delete untracked files
git clean -fd         # also delete untracked folders
git clean -fdx        # also delete ignored files
```

> [!WARNING]
> `-fdx` removes ignored build output and local files. Check `-n` before you run it.

### `git reflog`

Shows where `HEAD` and branches have been, including commits that no longer have a branch name.

```bash
git reflog
git switch -c recover HEAD@{3}
git reset --hard HEAD@{3}
```

This is the usual way to get back a commit after a reset or a rebase.

### `git fsck`

Checks that objects in the database are connected and readable. It can also list dangling commits that no branch points at.

```bash
git fsck
git fsck --lost-found
```

---

## 7. Pause work

### `git stash`

Shelves uncommitted changes so you can switch branches, then brings them back later.

```bash
git stash push -m "wip login"
git stash push -m "wip" -- path/to/file
git stash push -u -m "wip with new files"    # include untracked files
git stash push -p                             # choose hunks
git stash list
git stash show -p stash@{0}
git stash apply stash@{0}                    # bring it back, keep the stash entry
git stash pop                                 # bring the latest back and drop that entry
git stash drop stash@{0}
git stash branch fix/login stash@{0}          # new branch starting from that stash
git stash clear                               # delete every stash entry
```

---

## 8. Remotes

### `git remote`

Manages the nicknames and URLs of other repositories.

```bash
git remote -v
git remote add origin <url>
git remote add upstream <url>
git remote remove upstream
git remote rename origin upstream
git remote show origin
git remote prune origin          # drop remote-tracking branches deleted on the server
```

`origin` is your fork or your own remote. `upstream` is a common nickname for the original project you forked.

### `git fetch`

Downloads new commits, branches, and tags from a remote. It does not change your current branch’s files.

```bash
git fetch
git fetch --all
git fetch --prune
git fetch origin <branch>
```

### `git pull`

Downloads with `git fetch`, then integrates those commits into the current branch. The default integration is a merge. `--rebase` replays your local commits on top instead.

```bash
git pull
git pull --rebase
git pull origin main
git pull --prune
```

### `git push`

Uploads your commits and updates a branch on the remote.

```bash
git push
git push -u origin HEAD              # push this branch and remember the link
git push origin <branch>
git push origin --delete <branch>
git push --tags
git push --force-with-lease
```

`--force-with-lease` updates the remote branch only when it still matches the remote state you last fetched. If someone else pushed in the meantime, Git stops.

> [!WARNING]
> `git push --force` overwrites the remote branch even when someone else has pushed. Shared branches such as `main` are the wrong place for that.

### `git ls-remote`

Lists branches and tags on a remote without merging anything into your checkout.

```bash
git ls-remote origin
git ls-remote --heads origin
```

### `git bundle`

Packs part of the repository into one file you can copy when there is no shared server.

```bash
git bundle create repo.bundle --all
git clone repo.bundle my-copy
```

### `git request-pull`

Prints a summary you can send to ask someone to pull your branch.

```bash
git request-pull main origin feature
```

### `git backfill`

Downloads objects that a partial clone skipped.

```bash
git backfill
```

A partial clone is created with a filter, for example:

```bash
git clone --filter=blob:none <url>
```

---

## 9. Tags and releases

### `git tag`

Names a commit. A lightweight tag is only a name. An annotated tag (`-a`) stores a message, tagger, and date, and is the usual choice for a release.

```bash
git tag                          # list
git tag -a v1.2.0 -m "Release 1.2.0"
git tag v1.2.0 <hash>            # tag an older commit
git tag -d v1.2.0                # delete the local tag
git push origin v1.2.0
git push origin --tags
git push origin --delete v1.2.0
```

### `git verify-tag`

Checks the cryptographic signature on a tag.

```bash
git verify-tag v1.2.0
```

### `git verify-commit`

Checks the cryptographic signature on a commit.

```bash
git verify-commit <hash>
```

Signing when you commit:

```bash
git commit -S -m "Message"
```

### `git archive`

Exports a commit as a tar or zip of the files, without the `.git` history.

```bash
git archive --format=zip --output=src.zip HEAD
git archive --format=tar HEAD | gzip > src.tar.gz
```

---

## 10. Find the commit that broke something

### `git bisect`

Walks through history by halves. You mark the current commit good or bad until Git names the first bad commit.

```bash
git bisect start
git bisect bad                  # current commit is broken
git bisect good <known-good>
# test the project, then:
git bisect good                 # or: git bisect bad
git bisect reset                # return to the branch you started on
```

If you have a command that exits non-zero when the bug is present, Git can run the search:

```bash
git bisect start
git bisect bad
git bisect good <known-good>
git bisect run ./test.sh
```

---

## 11. Ignore files, hooks, and config

### What Git ignores

A `.gitignore` file lists paths Git should leave untracked: build output, secrets, and local editor files.

```gitignore
node_modules/
.env
*.log
```

A pattern already tracked stays tracked until you remove it from the index:

```bash
git rm -r --cached node_modules
```

### `git check-ignore`

Shows whether a path is ignored, and which rule matched.

```bash
git check-ignore -v path/to/file
```

### Hooks

Hooks are scripts Git runs at moments you choose, such as before a commit or before a push. They live in `.git/hooks`. `git help hooks` lists the moments.

### `git hook`

Runs one hook the same way Git would, which is useful when you are testing the script.

```bash
git hook run pre-commit
```

### Related manual pages

| Topic | What it means |
| --- | --- |
| `git help ignore` | The ignore pattern language. |
| `git help attributes` | Per-path settings such as line endings, in `.gitattributes`. |
| `git help revisions` | How names like `HEAD~2` and `main..feature` are parsed. |
| `git help mailmap` | A `.mailmap` file that merges two author names or emails into one. |
| `git help modules` | The `.gitmodules` file used by submodules. |
| `git help repository-layout` | What the files inside `.git` mean. |
| `git help cli` | How Git’s command line is structured. |

### `git check-attr`

Prints the attributes that apply to a path.

```bash
git check-attr -a path/to/file
```

### `git check-mailmap`

Shows the canonical name and email after `.mailmap` is applied.

```bash
git check-mailmap "Old Name <old@example.com>"
```

### `git credential`

Gets, approves, or rejects a stored username and secret. Helpers do the actual storage.

```bash
git credential approve
git credential reject
```

You normally let Git call this. Typing secrets into the shell history is a poor place to keep them.

### `git credential-cache`

Keeps the secret in memory for a limited time.

### `git credential-store`

Saves the secret in a plain file on disk.

---

## 12. History tools

These read history. They are safe to run while you are looking around.

### `git show-branch`

Shows which commits sit on which of several branches.

```bash
git show-branch main feature
```

### `git cherry`

Lists commits on the current branch whose changes are not on the upstream branch yet. It compares the change itself, so a rebased copy can still count as already applied.

```bash
git cherry -v
```

### `git rev-parse`

Turns a name into a hash, and can print repository paths.

```bash
git rev-parse HEAD
git rev-parse --abbrev-ref HEAD          # current branch name
git rev-parse --show-toplevel            # repository root
```

### `git rev-list`

Lists commit hashes. `git log` is the human-readable view of this.

```bash
git rev-list --count HEAD        # how many commits
git rev-list main..feature       # commits reachable from feature, excluding main
```

Two dots `main..feature` means commits reachable from `feature` and not from `main`.

### `git merge-base`

Finds a shared ancestor of two commits, usually the commit where the branches split.

```bash
git merge-base main feature
```

### `git name-rev`

Turns a hash back into a branch or tag description.

```bash
git name-rev <hash>
```

### `git for-each-ref`

Lists refs (branches and tags) in a format you choose. Useful in scripts.

```bash
git for-each-ref --sort=-committerdate refs/heads
```

### `git ls-files`

Lists files Git knows about in the index and working folder.

```bash
git ls-files
git ls-files -u          # unmerged paths during a conflict
```

### `git show-ref`

Lists local refs and their hashes.

```bash
git show-ref
```

### `git refs`

Low-level listing and updating of refs. Everyday listing is `git branch`, `git tag`, and `git show-ref`.

---

## 13. Keep the repository healthy

### `git gc`

Packs loose objects and cleans old cruft so the repository takes less space and reads faster.

```bash
git gc
```

### `git maintenance`

Runs optimize tasks, and can schedule them.

```bash
git maintenance run
git maintenance start
```

### `git prune`

Deletes objects that nothing reachable points at. `git gc` already calls this. You rarely run it yourself.

```bash
git prune
```

### `git repack`

Packs unpacked objects into pack files.

```bash
git repack -Ad
```

### `git pack-refs`

Packs branch and tag pointers into one file for faster access.

```bash
git pack-refs --all
```

### `git count-objects`

Reports how many loose objects exist and how much space they use.

```bash
git count-objects -vH
```

### `scalar`

A helper for large repositories that ships with Git as its own program, so you type `scalar`, not `git scalar`. It clones and registers a repo with settings aimed at speed on big trees.

```bash
scalar clone <url>
scalar register
```

### `git sparse-checkout`

Checks out only part of the file tree, which helps when the repository is huge.

```bash
git sparse-checkout init --cone
git sparse-checkout set src/app docs
git sparse-checkout disable
```

### `git submodule`

Tracks another repository pinned to a commit inside this one.

```bash
git submodule add <url> path/to/lib
git submodule update --init --recursive
git submodule status
```

### `git filter-branch`

Rewrites many commits, for example to strip a file from all of history. It is slow and easy to damage a repository with. Prefer `git filter-repo` for that job.

> [!WARNING]
> History rewrite changes commit ids. Everyone who already cloned the old history has to reset their copy.

### `git filter-repo`

A separate program (it shows up under external commands) that rewrites history in a safer, faster way than `filter-branch`. Install it on its own; it is not always shipped inside Git.

### `git fast-export`

Dumps repository data as a text stream. Migration tools use it.

### `git fast-import`

Reads that stream and builds repository objects. The pair moves history between systems.

### `git replace`

Makes Git pretend one object is another, without rewriting every commit.

```bash
git replace <old-commit> <new-commit>
git replace -d <old-commit>
```

---

## 14. Patches and email

Some projects exchange commits as patch files instead of pulling a branch.

### `git format-patch`

Writes commits as email-ready patch files.

```bash
git format-patch main
git format-patch -1 HEAD
```

### `git am`

Applies a mailbox of patches and creates a commit for each one.

```bash
git am 0001-fix-login.patch
git am --abort
git am --continue
```

### `git apply`

Applies a patch to files or to the staging area. It does not create a commit.

```bash
git apply change.patch
git apply --index change.patch
```

### `git send-email`

Sends patch files as email.

```bash
git send-email *.patch
```

### `git imap-send`

Sends patches to an IMAP mailbox.

### `git quiltimport`

Imports a quilt patch series onto the current branch.

---

## 15. Other version systems

These bridge Git and older or different tools. You only need one if that other system is where the project still lives.

| Command | What it means |
| --- | --- |
| `git svn` | Use Git locally against a Subversion server. |
| `git p4` | Exchange work with Perforce. |
| `git cvsimport` | Import a CVS repository into Git. |
| `git cvsexportcommit` | Export one Git commit to a CVS checkout. |
| `git cvsserver` | Let CVS clients talk to a Git repository. |
| `git archimport` | Import a GNU Arch repository. |

---

## 16. Graphical and support tools

`gitk` and `gitweb` are separate programs. You run `gitk` directly, and `git instaweb` starts `gitweb` for you. Some installs, including the Git that ships with macOS, leave the graphical tools out.

| Command | What it means |
| --- | --- |
| `gitk` | A repository browser for history and diffs. |
| `git gui` | A portable graphical window for everyday Git. |
| `git citool` | The commit window from `git gui`. |
| `git instaweb` | Opens a local web view of this repository. |
| `gitweb` | The web frontend that `instaweb` serves. |
| `git bugreport` | Collects details for a bug report about Git itself. |
| `git diagnose` | Builds a zip of diagnostic information about your Git setup. |

```bash
gitk --all
git gui
git citool
```

---

## 17. Commands Git uses internally

You can use Git for years and never type these. They are the pieces behind the commands above: scripts, servers, and Git itself call them.

<details>
<summary><b>Low-level commands that change data</b> (20 commands)</summary>

| Command | What it means |
| --- | --- |
| `git apply` | Apply a patch. See [Patches](#14-patches-and-email). |
| `git checkout-index` | Copy staged files into the working folder. |
| `git commit-graph` | Write a file that makes history walks faster. |
| `git commit-tree` | Create a commit object from a tree id. |
| `git hash-object` | Compute a file’s Git id, and optionally store the blob. |
| `git index-pack` | Build the index for a pack file that already exists. |
| `git merge-file` | Three-way merge of a single file. |
| `git merge-index` | Run a merge helper on each unmerged file. |
| `git mktag` | Create a tag object with extra validation. |
| `git mktree` | Build a tree object from `ls-tree` style text. |
| `git multi-pack-index` | Write one index that covers many pack files. |
| `git pack-objects` | Create a pack file of objects. |
| `git prune-packed` | Remove loose copies of objects that are already packed. |
| `git read-tree` | Load a tree into the index. |
| `git replay` | Replay commits onto a new base. Experimental, and it works on bare repos too. |
| `git symbolic-ref` | Read or change the branch name `HEAD` points at. |
| `git unpack-objects` | Turn a pack stream into loose objects. |
| `git update-index` | Edit the staging area directly. |
| `git update-ref` | Move a branch or tag pointer in a safe, atomic way. |
| `git write-tree` | Save the current index as a tree object. |

</details>

<details>
<summary><b>Low-level commands that only look</b> (22 commands)</summary>

| Command | What it means |
| --- | --- |
| `git cat-file` | Print the type, size, or contents of an object. |
| `git cherry` | See [History tools](#12-history-tools). |
| `git diff-files` | Diff the working folder against the index. |
| `git diff-index` | Diff a tree against the working folder or the index. |
| `git diff-pairs` | Diff blob pairs you pass in. |
| `git diff-tree` | Diff two trees. |
| `git for-each-ref` | See [History tools](#12-history-tools). |
| `git for-each-repo` | Run a Git command in each repo from a configured list. |
| `git get-tar-commit-id` | Read the commit id embedded in a `git archive` tar. |
| `git ls-files` | See [History tools](#12-history-tools). |
| `git ls-remote` | See [Remotes](#8-remotes). |
| `git ls-tree` | List the entries inside a tree object. |
| `git merge-base` | See [History tools](#12-history-tools). |
| `git name-rev` | See [History tools](#12-history-tools). |
| `git pack-redundant` | Find pack files whose objects are already in other packs. |
| `git rev-list` | See [History tools](#12-history-tools). |
| `git rev-parse` | See [History tools](#12-history-tools). |
| `git show-index` | List the entries in a pack index. |
| `git show-ref` | See [History tools](#12-history-tools). |
| `git unpack-file` | Write one blob out to a temporary file. |
| `git var` | Print a logical value, such as `GIT_DEFAULT_BRANCH`. |
| `git verify-pack` | Check that a pack file is intact. |

</details>

<details>
<summary><b>Low-level sync</b> (5 commands)</summary>

| Command | What it means |
| --- | --- |
| `git daemon` | A simple Git server. |
| `git fetch-pack` | The download half that `git fetch` uses. |
| `git http-backend` | Serves Git over HTTP on a web server. |
| `git send-pack` | The upload half that `git push` uses. |
| `git update-server-info` | Writes extra files for old HTTP servers that cannot run Git. |

</details>

<details>
<summary><b>Internal helpers</b> (18 commands)</summary>

| Command | What it means |
| --- | --- |
| `git check-attr` | See [Ignore, hooks, and config](#11-ignore-files-hooks-and-config). |
| `git check-ignore` | See [Ignore, hooks, and config](#11-ignore-files-hooks-and-config). |
| `git check-mailmap` | See [Ignore, hooks, and config](#11-ignore-files-hooks-and-config). |
| `git check-ref-format` | Says whether a branch or tag name is legal. |
| `git column` | Prints items in columns. |
| `git credential` | See [Ignore, hooks, and config](#11-ignore-files-hooks-and-config). |
| `git credential-cache` | Memory helper for credentials. |
| `git credential-store` | Disk-file helper for credentials. |
| `git fmt-merge-msg` | Builds the default merge commit message. |
| `git hook` | See [Ignore, hooks, and config](#11-ignore-files-hooks-and-config). |
| `git interpret-trailers` | Reads or adds trailer lines such as `Signed-off-by`. |
| `git mailinfo` | Pulls the author and the patch out of one email. |
| `git mailsplit` | Splits a mailbox file into separate messages. |
| `git merge-one-file` | The standard helper that merges a single file. |
| `git patch-id` | Id of a change that ignores line-number noise, so the same edit can be recognized after a move. |
| `git sh-i18n` | Translation setup used by Git’s own shell scripts. |
| `git sh-setup` | Common setup used by Git’s own shell scripts. |
| `git stripspace` | Trims extra blank lines and comment lines from message text. |

</details>

---

## 18. Manual pages that are not commands

`git help -a` also lists documents. You open them with `git help <name>`. Nothing here is a command you run on your repository.

The everyday documents (`ignore`, `attributes`, `hooks`, `revisions`, `mailmap`, `modules`, `repository-layout`, `cli`) are already explained in [section 11](#11-ignore-files-hooks-and-config).

<details>
<summary><b>Show the manual pages</b> (11 pages)</summary>

| Manual | What it means |
| --- | --- |
| `git help format-bundle` | How a bundle file is laid out. |
| `git help format-chunk` | A shared building block inside some Git data files. |
| `git help format-commit-graph` | How the commit-graph speed-up file is stored. |
| `git help format-index` | How the staging-area file is stored. |
| `git help format-pack` | How a pack file is stored. |
| `git help format-signature` | How a cryptographic signature is stored. |
| `git help protocol-capabilities` | What a Git client and server can agree to do. |
| `git help protocol-common` | Rules shared by Git’s network protocols. |
| `git help protocol-http` | How Git talks over HTTP. |
| `git help protocol-pack` | How pack data moves across the network. |
| `git help protocol-v2` | The newer Git network protocol. |

</details>

---

## 19. Tricks and methods

Ways to combine the commands above into faster, safer everyday work.

### Keep pulls boring

```bash
git config --global pull.ff only
git config --global fetch.prune true
git config --global rebase.autoStash true
git config --global merge.conflictStyle zdiff3
```

`pull.ff only` updates your branch only when Git can move the pointer straight forward. If both sides have new commits, Git stops and waits for you to merge or rebase. `fetch.prune` drops remote-tracking branches that were deleted on the server. `rebase.autoStash` shelves local edits before a rebase and puts them back after. `zdiff3` writes the original lines into a conflict as well, so you can see what both sides started from.

[`rerere`](#git-rerere) remembers a conflict fix and can reuse it next time.

### Read a big diff faster

```bash
git diff --stat                  # how many lines changed in each file
git diff --name-only
git diff --check                 # trailing whitespace and conflict-marker mistakes
git diff --color-moved           # a moved block stays visible as a move
git diff main...HEAD             # the same comparison a pull request shows
git log -G 'pattern'             # commits whose diff text matches
git log -L :functionName:path/file
git blame -w path/to/file        # ignore whitespace when naming an author
```

`-S` (see [`git log`](#git-log)) finds commits that added or removed a string. `-G` finds commits where that pattern shows up anywhere in the diff. `-L` follows one function, or a line range such as `-L 10,40:path/to/file`.

### Keys inside `git add -p`

| Key | What it means |
| --- | --- |
| `y` | Stage this hunk. |
| `n` | Leave this hunk unstaged. |
| `s` | Split this hunk into smaller pieces. |
| `e` | Open the hunk and edit it before staging. |
| `a` | Stage this hunk and all later hunks in the file. |
| `d` | Leave this hunk and all later hunks unstaged. |
| `q` | Stop. Hunks already staged stay staged. |

### Fix an older commit with a fixup

```bash
# on the commit you want to fold into, copy its hash
git commit --fixup <hash>
git rebase -i --autosquash <hash>~1
```

`--fixup` makes a commit whose only job is to be glued onto that older commit. `--autosquash` moves it into place and marks it `fixup`, so the older message stays and the extra message disappears. Do this on commits that are still only on your computer.

### Words in an interactive rebase

`git rebase -i` opens a list. You change the word at the start of a line, save, and close.

| Word | What it means |
| --- | --- |
| `pick` | Keep the commit as it is. |
| `reword` | Keep the changes, write a new message. |
| `edit` | Stop on this commit so you can change files, then `git rebase --continue`. |
| `squash` | Melt into the previous commit and combine the messages. |
| `fixup` | Melt into the previous commit and keep the previous message. |
| `drop` | Delete this commit from the replay. |
| `exec` | Run a shell command here, such as `exec npm test`. A failing command stops the rebase. |

### Plant your commits on a different base

```bash
git rebase --onto main old-base feature
```

Take the commits that are on `feature` and after `old-base`, and replay them on `main`. `old-base` itself is left behind. The same shape removes a commit from the middle of a branch: `git rebase --onto <good> <bad> branch` replays everything after `<bad>` onto `<good>`.

### Copy a stretch of commits

```bash
git cherry-pick <start>..<end>
```

Two dots copy every commit after `<start>`, up to and including `<end>`. `<start>` itself stays where it is.

### Undo a merge commit

```bash
git revert -m 1 <merge-hash>
```

A merge has two parents, so Git needs to know which line is the main one. `-m 1` means parent 1: the branch you were on when you merged. The new commit removes the changes that the merge brought in. History stays in place.

### Test the staged snapshot before you commit

```bash
git add -p
git stash push --keep-index -m "unrelated edits"
# run your tests; the working folder now matches the index
git commit -m "Why this change exists"
git stash pop
```

`--keep-index` shelves the unstaged edits and leaves the staged ones in the folder, so the tests run on the snapshot you are about to save.

### Ask history a direct question

```bash
git branch -a --contains <hash>     # every branch that already has this commit
git branch --merged                 # tips already inside the branch you are on
git branch --no-merged              # tips that still have work of their own
git log --diff-filter=D --summary   # commits that deleted a file
```

`--merged` is a list of branch names you can usually delete with `git branch -d`, because their commits are already on the branch you are on.

### Point a remote at a new URL

```bash
git remote set-url origin <new-url>
git remote -v
```

The nickname `origin` stays. The address behind it changes.

### Fill in a shallow clone

```bash
git fetch --unshallow
```

A clone made with `--depth 1` has a short history. `--unshallow` downloads the rest.

### Publish under a different branch name

```bash
git push -u origin HEAD:feature/login
git branch -u origin/feature          # remember the link without pushing
```

`HEAD:feature/login` means “send the commit I am on, and call that remote branch `feature/login`.”

### A commit with no file changes

```bash
git commit --allow-empty -m "Retrigger checks"
```

The snapshot matches the previous commit. Teams use this when a check should run again and the files are already correct.

### A branch with no parents

```bash
git switch --orphan gh-pages
```

The next commit starts a new history. Tracked files from the old branch are removed from the folder. Untracked files stay. People use this for a docs site or a public release branch that should not contain the old commits.

### A tracked file you only change on your machine

```bash
git update-index --skip-worktree config/local.json
git update-index --no-skip-worktree config/local.json
git ls-files -v | grep '^S'
```

`skip-worktree` hides your local edits to a tracked file from `git status`. The `S` in `ls-files -v` marks those paths. Remove the mark before you edit that file for everyone else, or a later pull can surprise you.

`git update-index --assume-unchanged` is a speed hint: Git may skip the “did this huge file change?” check. It is a poor place to hide real edits.

### Extra lines on a commit

```bash
git commit -s -m "Fix parser"     # adds a Signed-off-by line
git commit -v                     # the editor also shows the diff; the diff is not saved in the message
```

### Fetch one GitHub pull request

```bash
git fetch origin pull/123/head:pr-123
git switch pr-123
```

GitHub stores each pull request at `pull/<number>/head`. This copies it onto a local branch named `pr-123`. The number is the pull request number.

---

## Short recipes

### First save on a new project

```bash
git init
git add -A
git commit -m "Initial commit"
git branch -M main
git remote add origin <url>
git push -u origin main
```

### Save today’s work

```bash
git status
git diff
git add -A
git commit -m "Why this change exists"
git push
```

### Bring a feature branch up to date

```bash
git switch main
git pull
git switch feature
git rebase main
```

### Undo the last commit and keep editing

```bash
git reset --soft HEAD~1
```

### Sync a fork

`upstream` is the original repository. `origin` is your fork.

```bash
git remote add upstream https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

### Make your local `main` match upstream exactly

This discards local commits on `main` that are not in upstream.

```bash
git fetch upstream
git switch main
git reset --hard upstream/main
git push --force-with-lease origin main
```

> [!WARNING]
> `--hard` drops uncommitted work. `--force-with-lease` rewrites that branch on your fork. Use this when your fork’s `main` should become a copy of upstream, and you have fetched first.

---

<div align="center">

If this guide saved you a search, a star helps other people find it. Fork it to keep your own copy and add your team’s commands.

[![Star this repo](https://img.shields.io/badge/Star%20this%20repo-%E2%AD%90-yellow?style=for-the-badge&logo=github)](https://github.com/BhawaniSingh029/git-commands-common-to-advanced)
[![Fork this repo](https://img.shields.io/badge/Fork%20this%20repo-blue?style=for-the-badge&logo=github)](https://github.com/BhawaniSingh029/git-commands-common-to-advanced/fork)

Found a mistake or a missing command? [Open an issue](https://github.com/BhawaniSingh029/git-commands-common-to-advanced/issues) or send a pull request.

</div>
