## Troubleshooting
### VM and storages displayed as IDs with a question mark icon
Grey question marks after an update are **almost always caused by the pvestatd service stalling**, usually because it hangs trying to reach unresponsive storage or a misconfigured metric server. ⁠

1. Check logs: `journalctl -u pvestatd` and run `pvesm status` — if it freezes, storage is the culprit.
    
2. Quick fix: `systemctl restart pvestatd` (may also need pvedaemon, pveproxy, pve-cluster restarted). ⁠
    
3. If it recurs, remove unreachable entries from `/etc/pve/storage.cfg` (NFS/CIFS/iSCSI shares) and any broken external metric server config, then restart services again.