### 1. Stop the audio services

```bash
systemctl --user stop pipewire.socket pipewire-pulse.socket
systemctl --user stop wireplumber pipewire-pulse pipewire
```

### 2. Back up and remove your user audio configuration

Rather than permanently deleting the files, move them into a backup directory.

```bash
mkdir -p ~/audio-config-backup
 
for dir in \
  ~/.config/pipewire \
  ~/.config/wireplumber \
  ~/.config/pulse \
  ~/.local/state/wireplumber \
  ~/.local/state/pipewire
do
  if [ -e "$dir" ]; then
    mv "$dir" ~/audio-config-backup/
  fi
done
```

**Note:** If backup directories with the same names already exist, rename or remove those backups first to avoid conflicts.

### 3. Restart PipeWire

```bash
systemctl --user start pipewire.socket pipewire-pulse.socket
systemctl --user start pipewire pipewire-pulse wireplumber
```