# Założenia
Instrukcja do wykorzystania przy automatyzacji kontenera Gitea w Ansible
# Setup
- Stworzyc kontener:
```bash
lxc-create -n ubuntu24-gitea -t download -- --dist ubuntu --release noble --arch amd64
```
- Uruchomić kontener i podpiąć się pod terminal
```bash
lxc-start ubuntu24-gitea && lxc-attach ubuntu24-gitea
```
- Zainstalować wymagane pakiety
```bash
apt update && apt install -y git ca-certificates curl
```
- Stworzyć użytkownika git
```bash
sudo adduser \
  --system \
  --shell /bin/bash \
  --gecos "Git Version Control" \
  --group \
  --disabled-password \
  git
```
- Stworzyć wymagane katalogi i dać uprawnienia użytkownikowi git
```basah
sudo mkdir -p /var/lib/gitea/{custom,data,log}
sudo chown -R git:git /var/lib/gitea
sudo chmod -R 750 /var/lib/gitea
sudo mkdir -p /etc/gitea
sudo touch /etc/gitea/app.ini
sudo chown -R root:git /etc/gitea
sudo chmod -R 770 /etc/gitea
```
- Zainstalować, np. PostgreSQL i skonfigurować bazę danych (opcjonalne, ale zalecane - w innym razie będzie można użyć bazy SQLite po instalacji Gitea)
	* Instalacja PostgreSQL
```bash
apt install -y postgresql postgresql-client
```
- Tworzenie bazy danych i użytkownika (user: gitea, password: password12345)
```bash
sudo -u postgres psql <<'SQL'
CREATE DATABASE gitea WITH ENCODING 'UTF8' LOCALE 'C' TEMPLATE template0;
CREATE USER gitea WITH PASSWORD 'password12345';
GRANT ALL PRIVILEGES ON DATABASE gitea TO gitea;

\c gitea

GRANT ALL ON SCHEMA public TO gitea;
ALTER SCHEMA public OWNER TO gitea;
SQL
```
- Stworzyć plik konifguracyjny app.ini dla Gitea
```bash
vim /etc/gitea/app.ini
```
- Wrzucić config bazy danych
```bash
[database]
DB_TYPE  = postgres
HOST     = localhost:5432
NAME     = gitea
USER     = gitea
PASSWD   = password12345
SSL_MODE = disable
```
- Wejść na `https://gitea.com/commitgo/gitea-ee/releases` i wybrać najnowszą wersję gitea linux amd64, np. `gitea-25.4.3-linux-amd64`
- Kliknąć prawym przyciskiem myszy na wybraną wersję i skopiować link
- Pobrać gitea o wybranej wersji
```bash
curl -L -o gitea "https://gitea.com/commitgo/gitea-ee/releases/download/v25.4.3/gitea-25.4.3-linux-amd64"
```
- Skonfigurować 
```bash
mv gitea /usr/local/bin/gitea
chown root:root /usr/local/bin/gitea
chmod 755 /usr/local/bin/gitea
```
- Dodać serwis, który będzie uruchamiał usługę
```bash
vim /etc/systemd/system/gitea.service
```
- Wrzucić do tego pliku
```bash
[Unit]
Description=Gitea (Enterprise)
After=network.target

[Service]
RestartSec=2s
Type=simple
User=git
Group=git
WorkingDirectory=/var/lib/gitea
ExecStart=/usr/local/bin/gitea web --config /etc/gitea/app.ini
Restart=always
Environment=USER=git HOME=/var/lib/gitea GITEA_WORK_DIR=/var/lib/gitea

[Install]
WantedBy=multi-user.target
```
- Ustawić automatyczny start Gitea
```bash
systemctl enable gitea
```
- Opcjonalnie wystartować usługę
```bash
systemctl start gitea
```
- Po odpaleniu można przejść do `http://ip_kontenera:3000/`
- Ustawienia bazy danych PostgreSQL powinny uzupełnić się automatycznie (wcześniej dodane do configu app.ini)
- Wystarczy kliknąć `Install Gitea`