| Task                        | Command                          |
| --------------------------- | -------------------------------- |
| **Refresh package list**    | `apt update`                     |
| **Install a package**       | `apt install <pkg>`              |
| **Install a .deb package**  | `apt install ./package-name.deb` |
| **Remove a package**        | `apt remove <pkg>`               |
| **Upgrade packages**        | `apt upgrade`                    |
| **Full system upgrade**     | `apt full-upgrade`               |
| **Search for a package**    | `apt search <term>`              |
| **View package info**       | `apt show <pkg>`                 |
| **List installed packages** | `apt list --installed`           |

## Sources
These sources are primarily defined in the main configuration file `/etc/apt/sources.list` and additional files within the `/etc/apt/sources.list.d/`.