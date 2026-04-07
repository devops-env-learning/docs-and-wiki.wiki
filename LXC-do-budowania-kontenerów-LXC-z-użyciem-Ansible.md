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
# Tworzenie kontenera LXC na Proxmox
- Przejść na stronę https://192.168.80.128:8006 i zalogować się na root
- Kliknąć w `Create CT` w Proxmoxie w prawym górnym rogu strony
- W zakładce `General`
  * Node - dowolny numer 
  * Hostname - np. ansible
  * **Odznaczyć** checkbox `Unprivileged container` 
  * Podać hasło (to będzie hasło do roota na kontenerze, niezależnie czy inny użytkownik na nim istnieje)
- W zakładce template wybrać storage, na którym znajduje się spakowany kontener ubuntu24-ansible, np. `local`, oraz wybrać kontener jako template
- W zakładce Disks wybrać storage, na którym będzie działać kontener, np. `local-lvm` i przydzielić mu miejsce, np. 40gb - lepiej dać mniej bo dołożyć zawsze można, a z ucinaniem miejsca jest problem
- W zakładce `CPU` dać np. 2 rdzenie
- W zakładce `Memory` dać np. 4096 mb
- W zakładce `Network` ustawić IPv4 static (przykładowa konfiguracja mojej sieci NAT na VMWare)
  * IPv4: 192.168.80.202/24
  * Gateway: 192.168.80.2
- Resztę zakładek przeklikać
- Po stworzeniu kontenera, uruchomić kontener
# Dodatkowa niezbędna konfiguracja