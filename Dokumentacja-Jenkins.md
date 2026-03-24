## Założenia
Jenkins zostanie skonfigurowany na kontenerze LXC na VM Ubuntu 24. Następnie zostanie przygotowany pod użycie na Proxmoxie.
## Setup
- Komendy LXC wymagają uprawnień roota więc poniższe komendy (te z poziomu VM należy wykonywać jako root - `sudo su`)
- Stworzyć kontener LXC ubuntu24_jenkins
  ```bash
  lxc-create -n ubuntu24_jenkins -t download -- --dist ubuntu --release noble --arch amd64
  ```
- Uruchomić kontener i przejść do jego konsoli
  ```bash
  lxc-start ubuntu24_jenkins && lxc-attach ubuntu24_jenkins
  ```
- Zainstalować wget, który jest wymagany podczas instalacji Jenkinsa
  ```bash
  apt update && apt install wget -y
  ```
- Przejść instalację Jenkinsa na Ubuntu, najlepiej `Long Term Support release` https://www.jenkins.io/doc/book/installing/linux/#debianubuntu
- Po instalacji Jenkinsa, wyjść z kontenera z pomocą komendy `exit`
- Wyłączyć kontener ubuntu24_jenkins
  ```bash
  lxc-stop ubuntu24_jenkins
  ```
- Przejść do rootfs kontenera z poziomu VM
  ```bash
  cd /var/lib/lxc/ubuntu24_jenkins/rootfs
  ```
- Spakować cały rootfs do pliku tar.gz - w takiej formie kontenery LXC przyjmuje Proxmox
  ```bash
  tar -czf ubuntu24_jenkins.tar.gz *
  ```
- Wejść na `https://192.168.80.128:8006` i zalogować się
- Przejść do Datacenter -> pve -> local (pve)
- Kliknąć w zakładkę `CT Templates` -> Upload i wrzucić kontener `ubuntu24_jenkins.tar.gz`