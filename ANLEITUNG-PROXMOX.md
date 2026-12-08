# Datenbankserver auf Proxmox (Debian-VM mit Docker)

Diese Anleitung richtet den zentralen Datenbankserver für den AM-Client in einer **virtuellen Maschine unter Proxmox VE** ein:
Debian 13 ohne Desktop, Docker aus dem offiziellen Docker-Repository, darin die Compose-Datei aus dem Ordner „Datenbankserver“.

> Warum eine VM und kein LXC-Container? Docker in LXC funktioniert zwar mit „Nesting“, wird von Proxmox aber nicht für den
> Produktivbetrieb empfohlen. Die OCI-Funktion von Proxmox (ab 9.1) ist noch Tech-Preview und startet nur einzelne Images –
> unsere Compose-Datei hat drei Dienste (Datenbank, Sicherung, Aktualisierung). Eine VM ist die sichere Wahl.

Zeitbedarf: ca. 30 Minuten.

---

## 1. VM in Proxmox anlegen

1. Debian-ISO herunterladen: <https://www.debian.org/download> (`debian-13.x-amd64-netinst.iso`) und in Proxmox hochladen
   (*Datacenter → Knoten → local → ISO Images → Upload*).
2. **Create VM** (oben rechts) mit diesen Werten:

| Reiter | Einstellung |
|---|---|
| General | Name z. B. `am-datenbank`, ✅ *Start at boot* (unter *Advanced*) |
| OS | ISO: Debian 13 netinst, Typ Linux |
| System | ✅ *Qemu Agent* |
| Disks | Bus *SCSI*, Größe **32 GB** |
| CPU | **2** Kerne, Typ `host` |
| Memory | **4096 MB** (2048 MB genügen auch) |
| Network | Bridge `vmbr0` (Firmennetz), Modell *VirtIO* |

3. VM starten und *Console* öffnen.

## 2. Debian installieren (ohne Desktop)

Im Installer *Graphical install* oder *Install* wählen (beides gleich) und den Schritten folgen. Wichtig:

- **Root-Passwort leer lassen.** Dann bekommt der Benutzer, den du danach anlegst, automatisch `sudo`-Rechte.
- Benutzer anlegen, z. B. `admin`, mit sicherem Passwort.
- Festplatte: *Geführt – vollständige Festplatte verwenden*, *Alle Dateien auf eine Partition*.
- **Softwareauswahl:**
  - ☐ Debian desktop environment – **abwählen**
  - ☐ GNOME (und andere Desktops) – **abwählen**
  - ☑ **SSH server**
  - ☑ **Standard-Systemwerkzeuge**
- GRUB auf `/dev/sda` installieren, Neustart.

**Feste IP-Adresse:** Am einfachsten im Router/DHCP-Server eine **Reservierung** für die VM anlegen.
Die aktuelle IP zeigt nach der Anmeldung `ip -br a` (Zeile `ens18`).

Ab jetzt kannst du vom Windows-PC aus per SSH arbeiten (PowerShell oder Terminal):

```
ssh admin@IP-DER-VM
```

**„sudo: Befehl nicht gefunden“?** Dann wurde bei der Installation ein Root-Passwort gesetzt. Nachrüsten:

```bash
su -                      # Root-Passwort eingeben (der Bindestrich ist wichtig)
apt update && apt install -y sudo
usermod -aG sudo admin    # eigenen Benutzernamen einsetzen
exit
```

Danach einmal ab- und wieder anmelden; `sudo whoami` muss `root` ausgeben.

## 3. System aktualisieren und Gast-Agent installieren

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent
```

(Der Agent sorgt dafür, dass Proxmox die IP anzeigt und die VM sauber herunterfährt.)

## 4. Docker installieren (offizielles Repository)

Nicht das Debian-Paket `docker.io` nehmen – die Compose-Datei braucht ein aktuelles Docker Compose (ab 2.23).

```bash
# Schlüssel des Docker-Repositorys
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Repository eintragen
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

# Docker und Compose installieren
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Docker ohne `sudo` nutzen (danach **einmal ab- und wieder anmelden**):

```bash
sudo usermod -aG docker $USER
exit
```

Prüfen (nach erneutem `ssh admin@IP-DER-VM`):

```bash
docker run --rm hello-world
docker compose version      # muss 2.23 oder neuer sein
```

## 5. Ordner „Datenbankserver“ auf die VM kopieren

1. Auf einem Windows-PC `AM-Setup.exe` ausführen und bei **„Ordner Datenbankserver anlegen?“** **Ja** wählen
   (oder einen vorhandenen Ordner „Datenbankserver“ nehmen).
2. Auf der VM das Zielverzeichnis anlegen:
   ```bash
   sudo mkdir -p /opt/am-datenbank && sudo chown $USER: /opt/am-datenbank
   ```
3. Mit **WinSCP** (<https://winscp.net>, Protokoll *SFTP*, Anmeldung wie bei SSH) den **Inhalt** des Ordners
   „Datenbankserver“ nach `/opt/am-datenbank` ziehen. Mindestens nötig: `docker-compose.yml`.
   Alternativ in PowerShell im Ordner „Datenbankserver“:
   ```
   scp docker-compose.yml admin@IP-DER-VM:/opt/am-datenbank/
   ```

**Eigene Passwörter (empfohlen für den Echtbetrieb):** *vor* dem ersten Start `.env.beispiel` als `.env` speichern,
ausfüllen und mitkopieren (oder auf der VM: `cp .env.beispiel .env && nano .env`). Die `.env` bleibt nur auf dem Server.

## 6. Datenbankserver starten

```bash
cd /opt/am-datenbank
docker compose up -d
docker compose ps
```

Alle drei Dienste (`datenbank`, `sicherung`, `aktualisierung`) sollten *running* bzw. *healthy* zeigen.
Beim ersten Start werden Datenbank, Rechte und Konten angelegt (Standardzugangsdaten siehe [README](README.md)).

Die Dienste starten nach einem Neustart der VM automatisch (`restart: unless-stopped`).

## 7. AM-Client verbinden

Im AM-Client auf der Anmeldeseite unter **Datenbank → ändern** die **IP der VM** eintragen (Port `5432`).

## Betrieb

| Aufgabe | Befehl (in `/opt/am-datenbank`) |
|---|---|
| Status | `docker compose ps` |
| Protokoll ansehen | `docker compose logs --tail 50 datenbank` |
| Datenbank-Update sofort prüfen | `docker compose exec aktualisierung bash /aktualisierung.sh jetzt` |
| Sicherungen ansehen | `docker compose exec sicherung ls -lh /sicherungen` |
| Debian aktualisieren | `sudo apt update && sudo apt upgrade -y` |
| Stoppen (Daten bleiben) | `docker compose down` |

- **Sicherung:** Der Dienst `sicherung` erstellt nächtlich Datenbank-Sicherungen im Volume `am-sicherungen`.
  Zusätzlich die ganze VM in Proxmox sichern (*Datacenter → Backup → Add*, z. B. täglich auf einen Proxmox Backup Server oder ein NAS).
- **Firewall:** Port **5432/TCP** nur im Firmennetz freigeben (Debian hat standardmäßig keine Firewall; ist die
  Proxmox-Firewall für die VM aktiv, dort eine Regel für 5432 anlegen). **Niemals ins Internet weiterleiten.**
- **Internet:** Die VM braucht Internetzugang für Debian-Updates und die automatischen Datenbank-Updates.
- `docker compose down -v` löscht **alle Daten** – nur verwenden, wenn die Datenbank wirklich weg soll.
