## Założenia
Jenkins zostanie skonfigurowany na kontenerze LXC na VM Ubuntu 24. Następnie zostanie przygotowany pod użycie na Proxmoxie.
## Setup
- Stworzyć kontener LXC ubuntu24_jenkins
  ```bash
  sudo lxc-create -n ubuntu24_jenkins -t download -- --dist ubuntu --release noble --arch amd64
  ```
- Uruchomić kontener i przejść do jego konsoli
  ```bash
  sudo lxc-start ubuntu24_jenkins && sudo lxc-attach ubuntu24_jenkins
  ```
- Zainstalować wget, który jest wymagany w instrukcji instalacji Jenkinsa
  ```bash
  apt update && apt install wget -y
  ```
- Przejść instalację Jenkinsa na Ubuntu, najlepiej `Long Term Support release` https://www.jenkins.io/doc/book/installing/linux/#debianubuntu