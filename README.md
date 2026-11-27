# BFBackup for TOS 7

This package installs the BFBackup 1.16.1 controller on `x86_64` and `aarch64`. It supports local file backups and backups with separately installed BFBackup peers.

1. Start the app. In TOS Docker Manager, open a terminal for the `bfbackup` container and run `cat /config/.tos-admin-password` to read the generated administrator password.
2. Open `http://NAS-IP:19540` on a trusted network and sign in. Use the current password after changing it. Restrict web access to your LAN or VPN.
3. Place files to back up in the NAS directory mounted at `/mnt/backup/source`. In **Backup jobs**, create a local copy job from `/mnt/backup/source` to `/mnt/backup/destination` and run it. Docker Manager shows the host paths for these mounts. A backup on the same NAS volume does not protect against failure of that volume.
4. For a remote backup, add a peer in the controller and configure the peer with its token and TLS endpoint `NAS-IP:19541`. [Upstream instructions](https://github.com/delsol-ger/bfbackup/tree/v1.16.1)

The package stores controller settings and history under `/config`, with file copies under `/mnt/backup/destination`. Keep app data and copies when reinstalling. Restrict the host directories to the app user and administrators, and keep important backups on separate storage.

[Privacy policy](PRIVACY.md) · [Source and license](https://github.com/delsol-ger/bfbackup) · [Official image](https://hub.docker.com/r/delsolger/bfbackup)
