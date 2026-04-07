# Problem synchronizacji czasu na Proxmox
U mnie był problem z synchronizacją czasu, wymagana była dodatkowa konfiguracja. Bez tego rozjeżdżał się czas nie tylko na Proxmoxie, ale również na kontenerach na nim postawionych
- Odpalić terminal Proxmoxa i zalogować się na root'a
- Wykonać
```bash
apt update && apt install chrony -y
systemctl enable chrony
systemctl start chrony
chronyc tracking

```
