# Git Command Cheat Sheet

Nov 20, 2026 · @Cath

## 1. Setup and configuration

Run these once per machine (`--global`) or once per repository (no flag).

| Command | What it does |
| --- | --- |
| `git config --global user.name "Your Name"` | Sets the name recorded on your commits |
| `git config --global user.email "you@example.com"` | Sets the email recorded on your commits |
| `git config --global init.defaultBranch main` | Names the first branch of new repos `main` |
| `git config --list` | Shows all current settings |
| `git config --show-origin --get-regexp 'objectformat'` | Shows matching settings and the file each one comes from |
| `git config --global --unset <setting>` | Removes a global setting |
| `git init` | Turns the current folder into a new Git repository |
| `git init -b main` | Same, with `main` as the first branch |
| `git init --object-format=sha1` | Chooses the hash format (`sha1` or `sha256`); it must match the remote repository |
| `git rev-parse --show-object-format` | Shows the hash format of the current repository |
| `git clone <url>` | Copies a remote repository to your machine |
| `git clone <url> <folder>` | Clones into a folder with the name you choose |

## 2. SSH keys

An SSH key lets Git talk to GitHub or GitLab without a password. It is a pair: the private key stays on your computer, the public key (`.pub`) goes on the website. One key can be added to several sites.

| Command | What it does |
| --- | --- |
| `ls -la ~/.ssh` | Lists your keys: `id_ed25519` (private) and `id_ed25519.pub` (public) |
| `ssh-keygen -t ed25519 -C "you@example.com"` | Creates a key pair; press Enter at "Enter file" to save it in `~/.ssh/id_ed25519` |
| `ssh-keygen -c -C "new label" -f ~/.ssh/id_ed25519` | Changes only the key's label (comment); the key stays the same |
| `cat ~/.ssh/id_ed25519.pub` | Shows the public key, to paste on the website |
| `ssh -T git@github.com` | Tests the connection to GitHub ("Hi \<user>! You've successfully authenticated") |
| `ssh -T git@ssh.gitlab.uliege.be` | Tests the connection to GitLab ULiège |
| `find ~ -name "*.pub" -mmin -60` | Finds public keys created in the last hour, wherever they are |
| `rm ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub` | Deletes a key pair |

### Add the public key to a site

- **GitHub:** avatar → Settings → SSH and GPG keys → New SSH key → paste the `.pub` line.
- **GitLab:** avatar → Preferences → SSH Keys → Add new key → paste the `.pub` line.
- To remove a key from a site, delete it on that same page.

### Rules

- Never share or commit the **private** key (the file without `.pub`).
- At "Enter file in which to save the key", just press **Enter**. Typing a word (such as `no`) creates the key under that name **in the current folder**, possibly inside a repository.
- The first connection asks to confirm the site's fingerprint. Answer `yes` if it matches the one the site publishes; it is then saved in `~/.ssh/known_hosts`.
- `Permission denied (publickey)` means the site does not have your public key yet.

## 3. Create a new repository (local and remote)

Create the repository locally, create an **empty** one online, link them, then push.

1. `mkdir ~/projects/my-project`, then `cd ~/projects/my-project`
2. `git init -b main`
3. Add a file (for example `README.md`), then `git add .` and `git commit -m "Initial commit"`
4. On GitHub: **+ → New repository**. Leave README, .gitignore and license **unticked** so it is empty, and keep the default **SHA-1** format.
5. `git remote add origin git@github.com:<user>/my-project.git`
6. `git push -u origin main`

With GitHub's `gh` tool, steps 4 to 6 are one command: `gh repo create my-project --private --source=. --remote=origin --push`.

### Delete a repository

| Command or action | What it does |
| --- | --- |
| GitHub: Settings → Danger Zone → Delete this repository | Deletes the repository online, for everyone; your local copy stays |
| `gh repo delete <user>/<repo>` | Same from the terminal (once before: `gh auth refresh -h github.com -s delete_repo`) |
| `git remote remove origin` | Only removes the link between your local repository and the remote one |

## 4. Everyday workflow

The basic loop is: edit files, `git add` them to the staging area, then `git commit` to save a snapshot.

| Command | What it does |
| --- | --- |
| `git status` | Shows changed, staged and untracked files, and any merge in progress |
| `git add <file>` | Stages one file for the next commit |
| `git add .` | Stages every change in the current folder |
| `git add -p` | Stages changes piece by piece, asking for each one |
| `git commit -m "message"` | Saves the staged changes as a commit |
| `git commit -am "message"` | Stages all tracked, modified files and commits in one step |
| `git commit --amend` | Edits the last commit (message or content); only if not pushed yet |
| `git diff` | Shows unstaged changes |
| `git diff --staged` | Shows staged changes about to be committed |
| `git log` | Lists commit history |
| `git log --oneline --graph --all` | Compact history with a branch graph |
| `git log --oneline -3 <branch>` | The last 3 commits of a branch |
| `git log --oneline A..B` | Commits that are in `B` but not in `A` |
| `git --no-pager <command>` | Prints the output directly, without the pager that ends in `(END)` (quit the pager with `q`) |
| `git show <commit>` | Shows the details and changes of one commit |
| `git rm <file>` | Deletes a file and stages the deletion |
| `git rm --cached <file>` | Stops tracking a file but keeps it on disk |
| `git mv <old> <new>` | Renames or moves a file and stages it |

In the commands of this sheet, words in angle brackets such as `<branch>` are placeholders: replace the whole thing, brackets included, with a real name.

## 5. Branches

A branch is a movable pointer to a line of work. `git switch` is the modern way to change branches; `git checkout` still works.

### List and switch

| Command | What it does |
| --- | --- |
| `git branch` | Lists local branches (current one marked with `*`) |
| `git branch -a` | Lists local and remote branches |
| `git branch -r` | Lists only the remote branches your machine knows (`origin/...`) |
| `git branch -v` | Lists branches with their last commit |
| `git branch -vv` | Also shows each branch's remote branch and whether it is ahead or behind |
| `git switch <branch>` | Moves to an existing branch |
| `git switch <name>` | If only `origin/<name>` exists, creates the local branch from it and links them |
| `git switch -` | Goes back to the previous branch |
| `git checkout <branch>` | Older equivalent of `git switch` |

Git refuses to switch while a merge is in progress or files would be overwritten: commit, `git stash`, or cancel the merge first.

### Create a branch

| Command | What it does |
| --- | --- |
| `git branch <name>` | Creates a branch but stays where you are |
| `git switch -c <name>` | Creates a branch where you are (with your commits) and moves to it |
| `git checkout -b <name>` | Older equivalent of `git switch -c` |
| `git switch -c <name> <commit-or-branch>` | Creates a branch starting from a given point |
| `git switch -c <name> --track origin/<name>` | Creates a local branch from the remote one and links them |
| `git push -u origin <name>` | Publishes the new branch and links it (`-u`), so plain `git push` and `git pull` work after |

Start a new feature from the latest `dev`: `git switch dev`, `git pull`, then `git switch -c <name>`.

### Link a branch to a remote branch (tracking)

| Command | What it does |
| --- | --- |
| `git branch --set-upstream-to=origin/<name>` | Links the current branch to `origin/<name>` |
| `git branch -u origin/<name> <branch>` | Same, for another branch |
| `git log --oneline HEAD..origin/<name>` | Commits on the remote branch that you don't have (to pull) |
| `git log --oneline origin/<name>..HEAD` | Your commits that the remote branch doesn't have (to push) |

If both `git log` lists show commits, the branches have **diverged**: run `git pull` (or `git merge`) before pushing. Never use `git push --force` on a shared branch.

### Rename a branch

| Command | What it does |
| --- | --- |
| `git branch -m <new-name>` | Renames the current branch |
| `git branch -m <old> <new>` | Renames another branch |

### Delete a branch

| Command | What it does |
| --- | --- |
| `git branch -d <name>` | Deletes a local branch, only if it is already merged |
| `git branch -D <name>` | Force-deletes a local branch, even if unmerged |
| `git push origin --delete <name>` | Deletes the branch on the remote |
| `git push origin --delete <a> <b> <c>` | Deletes several remote branches at once |
| `git push origin :<name>` | Older syntax for deleting a remote branch |
| `git fetch --prune` | Removes local references to remote branches that no longer exist |

You cannot delete the branch you are on: switch to another branch first. A branch deleted with `-D` by mistake can usually be recovered with `git reflog` and `git branch <name> <commit>`. Deleting a merged branch loses nothing: its commits stay in the history, and merge requests stay visible online.

### Clean up merged branches

| Command | What it does |
| --- | --- |
| `git --no-pager branch -r --merged origin/main` | Remote branches whose commits are all in `main`: safe to delete |
| `git --no-pager branch -r --no-merged origin/main` | Remote branches with work that is not in `main` |
| `git rev-list --count origin/main..origin/<branch>` | Number of commits a branch would lose if deleted |
| `git branch --merged dev` | Local branches already merged into `dev` |

GitLab's "merged" badge and its "Delete merged branches" button only compare with the **default branch** (usually `main`). To clean up automatically, tick "Delete source branch" when creating a merge request.

### Archive branches before deleting them

```bash
git fetch --all --prune
for b in games years match; do
  git tag "archive/$b" "origin/$b"
done
git push origin 'refs/tags/archive/*'
git ls-remote --tags origin 'archive/*'
```

Pushing `'refs/tags/archive/*'` sends only these tags, unlike `git push --tags`. To restore a branch later: `git switch -c <name> archive/<name>`.

## 6. Merging and rebasing

Merge to combine branches while keeping history as it happened; rebase to replay your commits on top of another branch for a straight history. Never rebase commits others have already pulled.

| Command | What it does |
| --- | --- |
| `git merge <branch>` | Merges `<branch>` into the branch you are on (name only the branch to bring in) |
| `git merge origin/<branch>` | Merges the server's version, without updating your local copy first |
| `git merge --no-ff <branch>` | Merges and always creates a merge commit |
| `git merge --squash <branch>` | Combines all changes into one staged change to commit |
| `git merge --abort` | Cancels a merge with conflicts and restores everything as before |
| `git merge --quit` | Stops the merge but leaves half-merged files: avoid, use `--abort` |
| `git rebase <branch>` | Replays current commits on top of `<branch>` |
| `git rebase -i HEAD~3` | Interactively edits, squashes or reorders the last 3 commits |
| `git rebase --continue` | Continues after resolving a conflict |
| `git rebase --abort` | Cancels the rebase and restores the original state |
| `git cherry-pick <commit>` | Copies one commit onto the current branch |

### Merge one branch into another (example: `dev` into `Cath`)

1. `git status`: the working tree must be clean.
2. `git switch dev`, then `git pull`: get the latest `dev`.
3. `git switch Cath`, then `git pull`.
4. `git merge dev`.
5. If there are no conflicts, `git push`. "Already up to date" means there is nothing to merge; a "fast-forward" simply moves the branch forward without a merge commit.

A merge only changes the branch you are on, and only on your computer until you push.

### Resolve conflicts

1. `git status` lists the conflicted files under "both modified".
2. In each file, keep the right code (one side, the other, or both) and delete the three marker lines:

```
<<<<<<< HEAD
your version (current branch)
=======
the version from the merged branch
>>>>>>> dev
```

3. Or take one whole side for a file: `git checkout --ours <file>` (current branch) or `git checkout --theirs <file>` (merged branch).
4. `git add <file>` for each resolved file.
5. Check the code still works (run the tests).
6. `git commit` to finish the merge (rebase: `git rebase --continue`), then `git push`.

In VS Code, the buttons above each conflict (Accept Current, Accept Incoming, Accept Both) and "Resolve in Merge Editor" make this easier.

### Cancel a merge that went wrong

| Command | When to use it |
| --- | --- |
| `git merge --abort` | First choice: cancels the merge and restores the branch |
| `git update-index --refresh`, then `git merge --abort` | If the abort fails with "not uptodate" |
| `git reset --hard HEAD` | Last resort, also after `git merge --quit`: back to the last commit; deletes **all** uncommitted changes, so check `git status` first |

## 7. Remotes: sharing work

`origin` is the default name of the remote you cloned from.

| Command | What it does |
| --- | --- |
| `git remote -v` | Lists remotes and their URLs |
| `git remote add origin <url>` | Connects your repo to a remote |
| `git remote set-url origin <url>` | Changes a remote's URL (for example from SSH to HTTPS) |
| `git remote remove origin` | Removes the link to a remote (the remote repository is untouched) |
| `git ls-remote origin` | Asks the remote what branches it has, without downloading anything |
| `git fetch` | Downloads new commits without changing your files |
| `git fetch --all --prune` | Fetches every remote and forgets branches deleted online |
| `git pull` | Fetches and merges the upstream branch into yours |
| `git pull origin <branch>` | Pulls a given branch, even if yours is not linked to it |
| `git pull --rebase` | Fetches and rebases your commits on top instead of merging |
| `git push` | Sends your commits to the upstream branch |
| `git push -u origin <branch>` | First push of a branch; sets upstream so plain `git push` works after |
| `git push --force-with-lease` | Overwrites the remote branch safely (refuses if someone else pushed) |
| `GIT_TRACE_PACKET=1 git push` | Shows the exchange with the server, to debug a failing push |

Nothing reaches the server until you push: merges, resets and deletions of local branches only change your computer. In `git pull` output, `* [new branch]` and `abc..def` lines show which remote branches appeared or moved.

## 8. Undoing changes

Use `revert` on commits already pushed (it adds a new commit); `reset` rewrites history and is safe only on local commits. `--hard` permanently discards uncommitted work.

| Command | What it does |
| --- | --- |
| `git restore <file>` | Discards unstaged changes to a file |
| `git restore .` | Discards all unstaged changes |
| `git restore --staged <file>` | Unstages a file but keeps its changes |
| `git reset --soft HEAD~1` | Undoes the last commit, keeps changes staged |
| `git reset HEAD~1` | Undoes the last commit, keeps changes unstaged |
| `git reset --hard HEAD~1` | Undoes the last commit and deletes its changes |
| `git reset --hard HEAD` | Back to the last commit: deletes all uncommitted changes, ends a stuck merge |
| `git commit --amend --no-edit` | Rewrites the last commit with what is staged (only if not pushed) |
| `git revert <commit>` | Creates a new commit that undoes `<commit>` |
| `git clean -n` / `git clean -fd` | Previews / deletes untracked files and folders |
| `git reflog` | Lists every position HEAD has been in; used to recover lost commits |
| `rm -rf .git` | Deletes the whole Git history of a folder (files stay); then `git init` to start over |

### Stash: put work aside temporarily

| Command | What it does |
| --- | --- |
| `git stash` | Saves uncommitted changes and cleans the working folder |
| `git stash -u` | Also stashes untracked files |
| `git stash list` | Lists saved stashes |
| `git stash pop` | Re-applies the latest stash and removes it |
| `git stash apply` | Re-applies the latest stash and keeps it |
| `git stash drop` | Deletes the latest stash |

## 9. Tags and useful extras

| Command | What it does |
| --- | --- |
| `git tag` | Lists tags |
| `git tag -a v1.0 -m "Release 1.0"` | Creates an annotated tag on the current commit |
| `git tag <name> <commit-or-branch>` | Creates a tag on a given commit or branch |
| `git push origin v1.0` / `git push --tags` | Publishes one tag / all tags |
| `git push origin 'refs/tags/archive/*'` | Publishes only the tags matching a pattern |
| `git ls-remote --tags origin` | Lists the tags on the remote |
| `git tag -d v1.0` | Deletes a local tag |
| `git push origin --delete v1.0` | Deletes a tag on the remote |
| `git blame <file>` | Shows who last changed each line |
| `git log -p <file>` | Shows the full change history of one file |
| `git grep "text"` | Searches tracked files for text |
| `git bisect start` | Starts a binary search to find the commit that introduced a bug |
| `git config --global alias.st status` | Creates a shortcut (`git st` = `git status`) |
| `git help <command>` | Opens the manual for any command |

### Typical feature-branch cycle

1. `git switch main` then `git pull` — start from the latest main.
2. `git switch -c feature/login` — create your branch.
3. Edit, then `git add .` and `git commit -m "Add login"` — repeat as needed.
4. `git push -u origin feature/login` — publish and open a pull request.
5. After it is merged: `git switch main`, `git pull`, `git branch -d feature/login`, and `git push origin --delete feature/login` if the remote branch still exists.

## 10. Common errors and fixes

| Message | Cause | Fix |
| --- | --- | --- |
| There is no tracking information for the current branch | The local branch is not linked to a remote branch | `git branch --set-upstream-to=origin/<branch>`, or once: `git pull origin <branch>` |
| fatal: cannot switch branch while merging | A merge is in progress | Finish it (`git add`, `git commit`) or cancel it (`git merge --abort`) |
| `<file>`: needs merge / you need to resolve your current index first | Conflicted files remain, often after `git merge --quit` | `git status`, then `git reset --hard HEAD` (deletes uncommitted changes) |
| error: Entry '`<file>`' not uptodate. Cannot merge. | A file was edited during the merge | `git update-index --refresh`, then `git merge --abort`; otherwise `git reset --hard HEAD` |
| CONFLICT (content): Merge conflict in `<file>` | Both branches changed the same lines | Resolve the conflicts (section 6) or `git merge --abort` |
| The authenticity of host '...' can't be established | First SSH connection to that site | Check the fingerprint, answer `yes` |
| Permission denied (publickey) | The site does not have your public SSH key | Add `~/.ssh/id_ed25519.pub` to the site, test with `ssh -T` (section 2) |
| the receiving end does not support this repository's hash algorithm | Local and remote repositories use different formats (SHA-1 vs SHA-256) | Compare `git rev-parse --show-object-format` with `object-format=` in `GIT_TRACE_PACKET=1 git push`; recreate one side in the same format |
| zsh: parse error near `\n` | A placeholder such as `<branch-name>` was typed as is | Replace it, brackets included, with a real name |
| zsh: command not found: merge | `git` was left out | Type `git merge ...` |
| Output ends with `(END)` and nothing more happens | Git opened the pager | Press `q`, or use `git --no-pager <command>` |
