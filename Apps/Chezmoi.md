
https://www.chezmoi.io/

# Install
```bash
apt-get install chezmoi
```

```powershell
winget install twpayne.chezmoi
```


## Start using chezmoi on your current machine

Assuming that you have already [installed chezmoi](https://www.chezmoi.io/install/), initialize chezmoi with:

`chezmoi init`

This will create a new git local repository in `~/.local/share/chezmoi` where chezmoi will store its source state. By default, chezmoi only modifies files in the working copy.

Manage your first file with chezmoi:

`chezmoi add ~/.bashrc`

This will copy `~/.bashrc` to `~/.local/share/chezmoi/dot_bashrc`.

Edit the source state:

`chezmoi edit ~/.bashrc`

This will open `~/.local/share/chezmoi/dot_bashrc` in your `$EDITOR`. Make some changes and save the file.

Alternatives to `chezmoi edit`

You don't have to use `chezmoi edit` to edit your dotfiles. See [this FAQ entry](https://www.chezmoi.io/faq/#how-do-i-edit-my-dotfiles-with-chezmoi) for more details.

See what changes chezmoi would make:

`chezmoi diff`

Apply the changes:

`chezmoi -v apply`

All chezmoi commands accept the `-v` (verbose) flag to print out exactly what changes they will make to the file system, and the `-n` (dry run) flag to not make any actual changes. The combination `-n` `-v` is very useful if you want to see exactly what changes would be made.

Next, open a shell in the source directory, to commit your changes:

`chezmoi cd git add . git commit -m "Initial commit"`

[Create a new repository on GitHub](https://github.com/new) called `dotfiles` and then push your repo:

`git remote add origin git@github.com:$YOUR_GITHUB_USERNAME/dotfiles.git git branch -M main git push -u origin main`

Configuring automatic git adds, commits, and pushes

chezmoi can be configured to automatically [add, commit, and push](https://www.chezmoi.io/user-guide/daily-operations/#automatically-commit-and-push-changes-to-your-repo) changes to your repo.

chezmoi can also be used with [GitLab](https://gitlab.com/), or [BitBucket](https://bitbucket.org/), [Source Hut](https://sr.ht/), or any other git hosting service.

Finally, exit the shell in the source directory to return to where you were:

`exit`
