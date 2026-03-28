# Instalacja VM Ubuntu 24 na VMware Workstation PRO
## Pobranie iso Ubuntu 24 desktop
- Pobrać instalator Ubuntu 24 desktop ze strony [ubuntu](https://ubuntu.com/download/desktop)
## Proces stworzenia maszyny Ubuntu 64-bit
- Uruchomić VMWare Workstation PRO
- Create a New Virtual Machine
- Custom (advanced)
- Workstation 25H2 or later
- I will install the operating system later
- Linux -> wybrać wersję Ubuntu 64-bit
- Nadać nazwę, np. Ubuntu
- Procesor, np. 1 cpu, 4 rdzeni
- Pamięć, np. 8gb = 8192 MB
- NAT network
- LSI Logic (Recommanded)
- SCSI (Recommended)
- Create a new virtual disk
- Maximum disk size (GB) - na start z 200GB + zaznaczyć opcję `Store virtual disk as a single file`
- Zapisać dysk wirtualny (.vmdk) na w miare możliwosci szybkim dysku
- W kolejnym kroku wybrać `Customize Hardware` wybrać `New CD/DVD (SATA)` i po prawej stronie wybrać `Use ISO image file` i wybrać wcześniej ściągnięty instalator .iso
- Zapisać i uruchomić VM
- Uruchomić VM
## Proces instalacji Ubuntu
- Podczas uruchamiania wybrać opcję `Try or install Ubuntu`
- Po uruchomieniu maszyny powinno automatycznie pojawić się okno instalatora
- Wybrać język, np. English
- Przeklikać wszystko do okna, w którym wybrać należy `Install Ubuntu`
- Interactive Installation
- Default selection
- Przeklikać do momentu, w którym należy wyvbrać `Erase disk and install Ubuntu`
- W kolejnym oknie wpisz nazwę nowo tworzonego użytkownika i hasło
- W kolejnym oknie wybierz strefe czasową
- Install
- Po instalacji wybierz `Restart now`
- Jeśli podczas uruchamiania VM pojawi się komunikat `Please remove the installation medium and press Enter` to wciśnij `Enter`
- Po wyłączeniu VM można odmontować .iso Ubuntu
- PPM na nazwę VM -> `Settings` -> `CD/DVD (SATA)` i po prawej stronie wybrać `Use physical drive` albo całkowicie usunąć napęd, na dole `Remove`
## Instalacja podstawowego oprogramowania
- Uruchomić terminal `CtrlL+Alt+T`
- LXC
``` bash
sudo apt install lxc lxc-templates -y
```
- Docker -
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