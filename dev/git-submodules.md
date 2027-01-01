# Git Submodules Cheat Sheet

A submodule keeps one Git repository as a subdirectory of another. This is useful for libraries, frameworks or other projects that yours depends on. The parent repository records one specific commit of each submodule.

## Add a submodule

The submodule's repository must already exist. Git creates the folder and clones the content for you.

```console
git submodule add <repository-url> <path/to/submodule>
git commit -m "Add submodule"
```

Without a path, Git uses the repository name as the folder name.

## Clone a project with submodules

```console
git clone --recurse-submodules <repository-url>
```

After a normal clone, the submodule directories are empty. Fill them with:

```console
git submodule update --init --recursive
```

## Update submodules

Check out the commits recorded in the parent repository, for example after `git pull`:

```console
git submodule update --init --recursive
```

Move the submodules to the latest commit of their remote branch, then record the new state in the parent repository:

```console
git submodule update --remote
git add <path/to/submodule>
git commit -m "Update submodule"
```

## Change code inside a submodule

Submodules are usually in a "detached HEAD" state, so switch to a branch before committing.

```console
cd <path/to/submodule>
git switch <branch-name>
git commit -am "Your commit message"
git push
```

Then record the new commit in the parent repository with `git add <path/to/submodule>` and a commit. Push the submodule first. Otherwise, others cannot fetch the commit that the parent points to.

## Remove a submodule

```console
git submodule deinit -f <path/to/submodule>
git rm -f <path/to/submodule>
git commit -m "Remove submodule"
```

`git rm` also removes the entry from `.gitmodules`. `-f` discards local changes in the submodule, so push anything you want to keep first. To add a submodule at the same path again later, also delete `.git/modules/<path/to/submodule>`.
