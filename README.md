![AKOMT Banner Image](https://github.com/user-attachments/assets/36ef1733-0b3a-493e-9115-a36ff9249c28)
This is a long term repository for all things things nerdy, technical and fun that I've discovered, learned,  Googled or AI'd into into my head.  Where possible all files are in Markdown and have been created using either Obsidian or by hand via Neovim.

# TO DO
![[TODO.base]]

# Notes
## Obsidian
[Obsidian App](https://obsidian.md/)
### Plugins
- Git: [GitHub](https://github.com/vinzent03/obsidian-git)
- Script Viewer: [GitHub](https://github.com/viggomeesters/obsidian-script-viewer)
### Hotkeys
Recommended only, these settings are not tracked in GitHub.

| Action                                        | Shortcut           |
| --------------------------------------------- | ------------------ |
| Git: Commit-and-sync                          | `Ctrl + Shift + C` |
| Git: Open source control view (right sidebar) | `Ctrl + Shift + G` |
| Outline: Show outline (right sidebar)         | `Ctrl + Shift + O` |
| Files: Show file explorer (left sidebar)      | `Ctrl + Shift + D` |
| Toggle left sidebar                           | `Alt + Shift + ←`  |
| Toggle right sidebar                          | `Alt + Shift + →`  |

## GitHub
https://github.com/Timbo74/AKOMT
### Setup GIT
```bash
git config --global user.email "tim@timbo74.com"
git config --global user.name "Tim Coombes"
```
### Clone Repository into current folder
```powershell
git clone git@github.com:Timbo74/AKOMT.git
```

### Push to Repository
```powershell
git add .
git commit -m "cleaned up folders"
git push
```
One liner version:
```powershell
git add . && git commit -m "cleaned up folders" && git push
```

### Updates
- 6/11/2026 - Added notes for the Obsidian app.
- 5/11/2026 - Added ```.gitignore``` to ignore ```/.obsidian``` path if it is present.
- 10/11/2026 - Updated `.gitignore` to allow syncing of `bookmarks.json` & `hotkeys.json` in the `.obsidian` folder.