# TL;DR
```bash
git add
git commit
git pull
git push
```
# Git & Github
```text
https://github.com/Timbo74/
```
## Setup
```powershell
git config --global user.email "tim@timbo74.com"
git config --global user.name "Tim Coombes"
```
### .GITIGNORE files
Note that `.gitignore` only affects **untracked** files; if the folder was already tracked, you must run `git rm -r --cached <folder-name>` to remove it from tracking before ignoring it.

```
file-name-to-ignore
file-with-wildcard-to-ignore*
/folderpath-to-ignore
```

## Repositories

### Creating a repo from an existing folder

Create repository in GitHub

- do not add Readme.

From the Quick setup section, select SSH and replace ```git@github.com:Timbo74/bob.git``` below with the repository URL.

```powershell
echo "# Repository Title Goes Here" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:Timbo74/bob.git
git push -u origin main
```
### Overwrite a local folder with the remote content
```bash
git fetch
git reset --hard origin/<branch_name>
```
# Git Commands

## Add

```bash
git add <pathspec>
```

### Add all files 

```bash
git add .
```

### Adding files from this folder only 
On Linux
```bash
git add $(find . -type f -maxdepth 1)
```

On Windows
```powershell
# Windows: Powershell
Get-ChildItem -File | ForEach-Object { git add -- $_.FullName }
```

```shell
# Windows: Terminal
for %f in (*) do git add -- "%f"
```
## Clone

```bash
git clone <options> <repo> <dir>
```

Examples: 
```bash
# Clone to the current directory
git clone git@github.com:Timbo74/AKOMT.git
```

## Commit

```bash
git commit
```

## Diff

```bash
git diff commit_id_1 commit_id_2 -- path/to/file
```
## Init

```bash
git init
```

## Log

```bash
git log -- path/to/file

# Compact history
git log --oneline -- path/to/file

# alternate version to track filename changes
git log --follow --oneline -- path/to/file
```

Should give results which list the commit id and message. 

```text
a84c192 Update production settings
71b32aa Add timeout configuration
df4e811 Rename config file
31c094f Initial configuration
```

## Pull

```bash
git pull
```

## Push

```bash
git push
```

## Restore

```bash
git restore --source=<commit> -- path/to/file
```

### Restore Example
A full example using multiple Git commands to find a file, pull it, commit it and finally push it to the remote repository.

```bash
git log --oneline -- path/to/file
# note the specific commit-id

# Look at the file to confirm it is the one we want.
git show <commit-id>:path/to/file

# Pull the file from the remote repository
git restore --source <commit-id> -- path/to/file

# Commit the restoration
git add path/to/file
git commit -m "Commit message"

# Pull/push to the remote repository
git pull
git push
```
## Show

```bash
# Show the contents of the file as it exists in that commit.
git show a84c192:path/to/file
```

## Status

```bash
git status
```

