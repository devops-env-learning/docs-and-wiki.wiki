# Założenia
Jenkins zostanie skonfigurowany na kontenerze LXC na VM Ubuntu 24. Następnie zostanie przygotowany pod użycie na Proxmoxie.

# Setup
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

# Tworzenie kontenera LXC z Jenkinsem na Proxmox
- Przejść na stronę https://192.168.80.128:8006 i zalogować się na root
- Kliknąć w `Create CT` w Proxmoxie w prawym górnym rogu strony
- W zakładce `General`
  * Node - dowolny numer 
  * Hostname - np. jenkins
  * **Odznaczyć** checkbox `Unprivileged container` 
  * Podać hasło (to będzie hasło do roota na kontenrze, niezależnie czy inny użytkownik na nim istnieje)
- W zakładce template wybrać storage, na którym znajduje się spakowany kontener jenkinsa, np. `local`, oraz wybrać kontener jako template
- W zakładce Disks wybrać storage, na którym będzie działać kontener, np. `local-lvm` i przydzielić mu miejsce, np. 20gb - lepiej dać mniej bo dołożyć zawsze można, a z ucinaniem miejsca jest problem
- W zakładce `CPU` dać np. 2 rdzenie
- W zakładce `Memory` dać np. 2048 mb
- W zakładce `Network` ustawić IPv4 static (przykładowa konfiguracja mojej sieci NAT na VMWare)
  * IPv4: 192.168.80.200/24
  * Gateway: 192.168.80.2
- Resztę zakładek przeklikać
- Po stworzeniu kontenera, uruchomić kontener

# Podstawowa konfiguracja
- Przejść w przeglądarce na http://192.168.80.200:8080
- Zgodnie z tym co wyświetla się na stronie podać hasło administratora, która znajduje się w kontenerze Jenkinsa
  * Przejść z na Proxmox https://192.168.80.128:8006/
  * W zakłądce `pve` znaleźc kontener Jenkinsa, kliknąć na niego i w zakładkę console
  * Zalogować się do użytkownika root, podając hasło ustawione podczas konfiguracji kontenera
  * Wykonać komendę `cat /var/lib/jenkins/secrets/initialAdminPassword`, skopiować hasło i wprowadzić je na stronie Jenkinsa
- Wybrać customowy wybór wtyczek
  * Dashboard view
  * OWASP Markup Formatter
  * Build Timeout
  * Credentials Binding
  * SSH Agent
  * Timestamper
  * Workspace Cleanup
  * Ant
  * Gradle
  * Pipeline
  * GitHub Branch Source
  * Pipeline: GitHub Groovy Libraries
  * Pipeline Graph View
  * Copy Artifact
  * Git
  * Git Parameter
  * GitHub
  * SSH Build Agents
  * Matrix Authorization Strategy
  * Email Extension
  * Mailer
  * Dark Theme
  * Locale
- Kliknąć Install
- Stwórz nowego użytkownika z prawami administratora
- W kolejnym kroku pozostaw adres IP, taki jaki jest
- Zaakceptuj i przejdź do Jenkinsa
- Wejdź w ustawienia -> Appearance i ustaw checkbox `Ignore browser preference and force this language to all users`, upewnij się że jest ustawiony język angielski
