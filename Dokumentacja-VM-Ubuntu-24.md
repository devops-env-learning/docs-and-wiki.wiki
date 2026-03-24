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
