# Założenia
Kontener LXC do budowania kontenerów LXC zostanie stworzony na [VM Ubuntu 24](https://github.com/devops-env-learning/docs-and-wiki/wiki/Dokumentacja-VM-Ubuntu-24). Następnie zostanie przygotowany pod użycie na Proxmoxie do budowania kontenerów przez Ansible.

# Setup
- Stworzyć kontener LXC
```bash
lxc-create -n ubuntu24-ansible -t download -- --dist ubuntu --release noble --arch amd64
```
- Uruchomić i podpiąć się pod kontener
```bash
lxc-start ubuntu24-ansible && lxc-attach ubuntu24-ansible
```
- Zainstalować wymagane pakiety
```bash
apt update && apt install -y lxc lxc-templates sshpass ansible openssh-server
```
- Zmienić hasło do użytkownika ubuntu
```bash
passwd ubuntu
```
- Wyjść z kontenera komendą `exit` i wyłączyć kontener
```
lxc-stop ubuntu24-ansible
```
- Przejść do rootfs kontenera i spakować go zgodnie z wymaganiami template'u LXC na Proxmox
```bash
cd /var/lib/lxc/ubuntu24-ansible/rootfs
tar -czf ubuntu24-ansible.tar.gz *
```
- Wejść na `https://192.168.80.128:8006` i zalogować się
- Przejść do Datacenter -> pve -> local (pve)
- Kliknąć w zakładkę CT Templates -> Upload i wrzucić kontener `ubuntu24-ansible.tar.gz`