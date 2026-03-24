## Instalacja VM Ubuntu 24 na VMWare Workstation PRO
- TODO
## Instalacja podstawowego oprogramowania
- LXC
``` bash
sudo apt install lxc lxc-templates -y
```
- Docker
Przejść instalacje z instrukcji https://docs.docker.com/engine/install/ubuntu/ + dodanie użytkownika do grupy docker (żeby można było korzystać z komend docker bez użycia sudo) https://docs.docker.com/engine/install/linux-postinstall/
## Konfiguracja shared folderu pomiędzy hostem, a VM 
Czasami trzeba wymieniać się plikami pomiędzy hostem (np. Windowsem), a VM. W tym celu można skonfigurować katalog, który będzie dostępny zarówno z poziomu hosta, jak i VM.
- Konfiguracja shared folderu na VM w VMWare
  * Wyłącz maszynę wirtualną (jeśli działa)
  * Kliknij PPM w nazwę VM i `Settings` → zakładka `Options`
  * Wybierz `Shared Folders`
  * Ustaw `Always enabled`
  * Kliknij Add… i wybierz folder na hoście
  * Zaznacz `Enable this share`
  * Zaakceptuj klikając `OK`
- Konfiguracja z poziomu VM
  * Uruchom VM
  * W terminalu zainstaluj wymagane paczki
    ```bash
    sudo apt update
    sudo apt install open-vm-tools open-vm-tools-desktop
    ```
  * Stwórz katalog, w którym będzie montowany shared folder
    ```bash
    sudo mkdir -p /mnt/hgfs
    ```
  * Ustaw w /etc/fstab automatyczne montowanie shared folderu przy starcie systemu, w tym celu otwórz plik w edytorze
    ```bash
    sudo nano /etc/fstab
    ```
  * Na koniec pliku doklej poniższą linię
    ```bash
    .host:/ /mnt/hgfs fuse.vmhgfs-fuse allow_other,defaults 0 0
    ```
  * Zrestartuj VM albo wykonaj komendę
    ```bash
    sudo systemctl daemon-reload
    ```
  * Powinien być dostępny shared folder w /mnt/hgfs i gotowy do wymiany plików z hostem