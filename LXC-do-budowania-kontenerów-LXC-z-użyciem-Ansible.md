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
apt update && apt install -y lxc lxc-templates sshpass ansible openssh-server iptables dnsmasq
```
- Zmienić hasło do użytkownika ubuntu
```bash
passwd ubuntu
```
- Dodać bridge lxcbr0, do którego będą podłączane tworzone na nim kontenery, utworzyć netplan
```bash
nano /etc/netplan/00-ansible.yaml
```
- Wkleić
```bash
network:
  version: 2
  renderer: networkd

  bridges:
    lxcbr0:
      addresses:
        - 10.0.3.1/24
      interfaces: []
      parameters:
        stp: false
        forward-delay: 0
```
- Ustawić ip forwarding
```bash
echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf
```
- Ustawienie NAT dla sieci lxcbr0 (udostępnienie internetu)
- Utworzyć plik
```bash
nano /etc/systemd/system/iptables-nat.service
```
- Wkleić
```bash
[Unit]
Description=Restore iptables NAT rules
After=network-online.target

[Service]
Type=oneshot
ExecStart=/sbin/iptables -t nat -A POSTROUTING -s 10.0.3.0/24 -o eth0 -j MASQUERADE

[Install]
WantedBy=multi-user.target
```
- Zapisać i enable'ować serwić i uruchomić
```bash
systemctl enable iptables-nat && systemctl start iptables-nat
```
- Ustawić serwer DHCP dla sieci kontenerów lxcbr0
```bash
nano /etc/dnsmasq.d/lxcbr0.conf
```
- Wkleić
```bash
interface=lxcbr0
bind-interfaces
dhcp-range=10.0.3.100,10.0.3.200,12h
dhcp-option=3,10.0.3.1
dhcp-option=6,8.8.8.8
```
- Uruchomić usługę
```bash
systemctl start dnsmasq
```
- Teraz nowotworzone kontenery będą dostawać dynamicznie IP, jeśli nie zostanie ustawione statyczne w netplanie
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
- Przejść do config'u kontenera (numer odpowiada nadanemu ID kontenera podczas tworzenia)
```bash
nano nano /etc/pve/nodes/pve/lxc/102.conf
```
- Dorzucić na koniec pliku config, który umożliwi stawianie kontenera LXC na LXC
```bash
lxc.apparmor.allow_nesting: 1
lxc.cgroup2.devices.allow: a
lxc.cap.drop:
lxc.apparmor.profile: unconfined
lxc.mount.auto: proc:rw sys:rw cgroup:rw
lxc.mount.entry: securityfs /sys/kernel/security securityfs defaults 0 0
```
- Uruchomić kontener
- zalogować się na roota
```bash
sudo su
```
- Stworzyć kontener
```bash
lxc-create -n ubuntu24-test -t download -- --dist ubuntu --release noble --arch amd64
```
- Przejść do configu nowostworzonego kontenera
```bash
vim /var/lib/lxc/ubuntu24-test/config
```
- Usunąć z configu
```bash
lxc.apparmor.profile = generated
lxc.apparmor.allow_nesting = 1
```
- Dodać konfig
```bash
lxc.apparmor.allow_incomplete = 1
lxc.apparmor.profile = unconfined
```
- Zedytować konfig netplanu kontenera przed jego uruchomieniem - lub nie edytować jeśli ip ma zostać nadane dynamicznie
```bash
vim /var/lib/lxc/inner/rootfs/etc/netplan/10-lxc.yaml
```
- Podmienić w całość (adres 10.0.3.10/24 przykładowy, może być np. 10.0.3.200/24)
```bash
network:
  version: 2
  ethernets:
    eth0:
      addresses:
        - 10.0.3.10/24
      gateway4: 10.0.3.1
      nameservers:
        addresses: [8.8.8.8]
```
- Uruchomić kontener i podłączyć się pod terminal
```bash
lxc-start ubuntu24-test && lxc-attach ubuntu24-test
```
- Wykonać `apt update`, aby upewnić się, że sieć działa