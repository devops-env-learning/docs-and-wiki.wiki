# Założenia
Artifactory zostanie skonfigurowane na kontenerze LXC na VM Ubuntu 24. Następnie zostanie przygotowane pod użycie na Proxmoxie.

# Setup
- Komendy LXC wymagają uprawnień roota więc poniższe komendy (te z poziomu VM należy wykonywać jako root - `sudo su`)
- Stworzyć kontener LXC ubuntu24-artifactory
  ```bash
  lxc-create -n ubuntu24-artifactory -t download -- --dist ubuntu --release noble --arch amd64
  ```
- Uruchomić kontener i przejść do jego konsoli
  ```bash
  lxc-start ubuntu24-artifactory && lxc-attach ubuntu24-artifactory
  ```
- Stworzyć użytkownika artifactory
  ```bash
  useradd -r -U -s /usr/sbin/nologin artifactory
  ```
- Zainstalować wget, gnupg i postgresql, które są wymagany do instalacji i podstawowej konfiguracji Artifactory
  ```bash
  apt update && apt install -y wget gnupg postgresql
  ```
- Stworzyć użytkownika i bazę danych w Postgresie dla Artifactory
  ```bash
  sudo -u postgres psql -c "CREATE USER artifactory WITH PASSWORD 'artipass';"
  sudo -u postgres psql -c "CREATE DATABASE artifactory OWNER artifactory;"
  ```
- Ustawić repozytorium jfrog, aby umożliwić instalację Arifactory
  ```bash
  wget -qO - https://releases.jfrog.io/artifactory/api/gpg/key/public | sudo apt-key add -;
  echo "deb https://releases.jfrog.io/artifactory/artifactory-debs noble main" | sudo tee -a /etc/apt/sources.list;
  ```
- Zainstalować Artifactory (zainstalowana zostanie najnowsza wersja OSS)
  ```bash
  sudo apt update && sudo apt install -y net-tools jfrog-artifactory-oss
  ```
- Ustawić podstawowy config w `/opt/jfrog/artifactory/var/etc/system.yaml` (usunąć obecny)
  ```bash
  shared:
    database:
      type: postgresql
      driver: org.postgresql.Driver
      url: "jdbc:postgresql://localhost:5432/artifactory"
      username: artifactory
      password: artipass
  jfconnect:
    enabled: false
  ```
- Wyjść z kontenera komendą `exit`
- Wyłączyć kontener ubuntu24-artifactory
  ```bash
  lxc-stop ubuntu24-artifactory
  ```
- Przejść do rootfs kontenera z poziomu VM
  ```bash
  cd /var/lib/lxc/ubuntu24-artifactory/rootfs
  ```
- Spakować cały rootfs do pliku tar.gz - w takiej formie kontenery LXC przyjmuje Proxmox
  ```bash
  tar -czf ubuntu24-artifactory.tar.gz *
  ```
- Wejść na `https://192.168.80.128:8006` i zalogować się
- Przejść do Datacenter -> pve -> local (pve)
- Kliknąć w zakładkę `CT Templates` -> Upload i wrzucić kontener `ubuntu24-artifactory.tar.gz`

# Tworzenie kontenera LXC z Artifactory na Proxmox
- Przejść na stronę https://192.168.80.128:8006 i zalogować się na root
- Kliknąć w `Create CT` w Proxmoxie w prawym górnym rogu strony
- W zakładce `General`
  * Node - dowolny numer 
  * Hostname - np. artifactory
  * **Odznaczyć** checkbox `Unprivileged container` 
  * Podać hasło (to będzie hasło do roota na kontenerze, niezależnie czy inny użytkownik na nim istnieje)
- W zakładce template wybrać storage, na którym znajduje się spakowany kontener Artifactory, np. `local`, oraz wybrać kontener jako template
- W zakładce Disks wybrać storage, na którym będzie działać kontener, np. `local-lvm` i przydzielić mu miejsce, np. 50gb - lepiej dać mniej bo dołożyć zawsze można, a z ucinaniem miejsca jest problem
- W zakładce `CPU` dać np. 2 rdzenie
- W zakładce `Memory` dać np. 4096 mb
- W zakładce `Network` ustawić IPv4 static (przykładowa konfiguracja mojej sieci NAT na VMWare)
  * IPv4: 192.168.80.201/24
  * Gateway: 192.168.80.2
- Resztę zakładek przeklikać
- Po stworzeniu kontenera, uruchomić kontener

# Podstawowa konfiguracja
- W przeglądarce przejść na http://192.168.80.201:8081 i poczekać aż usługa w pełni się uruchomi
- Zalogować się na defaultowego użytkownika admin:password
- Po zalogowaniu się kliknąć w `Get Started`
- Ustawić nowe hasło dla użytkownika admin
- `Set Base URL` skipnąć
- `Configure Default Proxy` skipnąć
- `Create Repositories` wybrać repozytorium Generic - na początek, potem można dodać nowe, innego typu
- W `Summary` kliknąć Finish
- Teraz po lewej stonie w menu można przejść do utworzonego repozytorium i przyszłych artefaktów na nim -> `Artifactory` -> `Artifacts`
- Defaultowe repozytorium nazywa się `generic-local`