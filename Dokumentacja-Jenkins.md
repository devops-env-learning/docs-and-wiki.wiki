## Założenia
Jenkins zostanie skonfigurowany na kontenerze LXC na VM Ubuntu 24. Następnie zostanie przygotowany pod użycie na Proxmoxie.
## Setup
- Stworzyć kontener LXC ubuntu24_jenkins
```bash
sudo lxc-create -n ubuntu24_jenkins -t download -- --dist ubuntu --release noble --arch amd64
```