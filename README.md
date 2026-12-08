# AM Oberflächentechnik – Auftragsplanung & Kalkulation

Installationsprogramm, Updates und Datenbank für den **AM-Client**: Aufträge planen,
Beschichtungspreise kalkulieren, mehrere Arbeitsplätze mit einer gemeinsamen Datenbank.

> **Download:** [**AM-Setup.exe** (neueste Version)](https://github.com/lucerado-labs/am-ap-updates/releases/latest/download/AM-Setup.exe)
> · [Alle Versionen und Versionshinweise](https://github.com/lucerado-labs/am-ap-updates/releases)

---

## Überblick

```
 Arbeitsplätze (Windows)                       Datenbankserver (Docker)
┌─────────────────────────┐   Netzwerk,       ┌──────────────────────────────┐
│ AM-Client  (Büro)       │   Port 5432       │ datenbank      PostgreSQL 16 │
│ AM-Client  (Büro)       │ ────────────────► │ sicherung      täglich 22:30 │
│ AM-Client  (Produktion) │                   │ aktualisierung Updates       │
└─────────────────────────┘                   └──────────────────────────────┘
```

- **AM-Client** – das Programm für jeden Arbeitsplatz. Läuft auch **offline** weiter, wenn die
  Datenbank kurz nicht erreichbar ist, und gleicht danach automatisch ab.
- **Datenbankserver** – eine Docker-Compose-Datei auf **einem** Rechner (Docker Desktop, Server oder NAS).
- **Updates** kommen für beides **automatisch** und sind digital signiert.

## 1. Programm installieren (jeder Arbeitsplatz)

1. [**AM-Setup.exe**](https://github.com/lucerado-labs/am-ap-updates/releases/latest/download/AM-Setup.exe) herunterladen und starten.
   Warnt Windows („Der Computer wurde durch Windows geschützt“): **Weitere Informationen → Trotzdem ausführen**.
2. **Installationsordner:** Vorschlag übernehmen oder über **Durchsuchen …** einen anderen Ordner wählen
   (ein Unterordner `AM-Oberflaechentechnik` wird angehängt) → **Installieren**. Installiert wird für den
   angemeldeten Windows-Benutzer, Administratorrechte sind nicht nötig.
3. **Ordner „Datenbankserver“ anlegen?**
   - **Ja** nur auf dem Rechner, auf dem die Datenbank mit Docker Desktop laufen soll (siehe Abschnitt 2).
     Als Datenbankserver wird `localhost` eingetragen.
   - **Nein** auf normalen Arbeitsplätzen. Im nächsten Fenster den **bestehenden Datenbankserver** eintragen
     (Rechnername oder IP, z. B. `192.168.1.50`, Port `5432`), mit **Verbindung testen** prüfen und
     **Übernehmen** – oder **Überspringen** und später auf der Anmeldeseite unter **Datenbank → ändern** eintragen.
4. Programm starten, mit Benutzername und Startpasswort anmelden und ein eigenes Passwort wählen.

Danach gibt es „**AM Auftragsplanung**“ im Startmenü und auf dem Desktop.

**Mehrere Benutzer an einem PC gleichzeitig** (ab 2.5.0): Startmenü „**AM Auftragsplanung (weiterer Benutzer)**“
öffnet einen eigenen Client mit eigener Anmeldung (auch im Programm: Zahnrad → „Fenster & Benutzer“). Wer das immer
möchte: dort „Bei jedem Programmstart einen eigenen Client öffnen“ anhaken. Ein Konto kann nur in einem Client
gleichzeitig angemeldet sein.

**Mehrere PCs ohne Fragen (Skript/Gruppenrichtlinie):**
```
AM-Setup.exe --still --server dbserver                  Programm, Datenbankserver eintragen
AM-Setup.exe --still --ziel D:\Programme --server dbserver   in einen anderen Ordner
AM-Setup.exe --still --datenbankserver                  zusätzlich Ordner „Datenbankserver“
```

**Deinstallieren:** Windows-Einstellungen → Apps → „AM Oberflächentechnik – Auftragsplanung“ → Deinstallieren
(oder `AM-Setup.exe --deinstallieren`). Entfernt wird alles, was das Programm auf dem PC angelegt hat:
Programm, Verknüpfungen, Eintrag unter „Apps“, Einstellungen, Offline-Speicher, Anmeldedaten und Protokoll.
Gibt es noch nicht übertragene Offline-Änderungen, warnt die Deinstallation vorher. Ein Ordner „Datenbankserver“
mit eigener `.env` wird vorher auf den Desktop gesichert. Die zentrale Datenbank bleibt unberührt.

## 2. Datenbankserver einrichten (einmal)

Voraussetzung: [Docker Desktop](https://www.docker.com/products/docker-desktop/) oder Docker auf einem
Server/NAS (Docker Compose ab 2.23), erreichbar für die Arbeitsplätze auf Port 5432.

**Proxmox:** Schritt-für-Schritt-Anleitung (Debian-VM ohne Desktop, Docker installieren, Ordner kopieren, starten): [ANLEITUNG-PROXMOX.md](ANLEITUNG-PROXMOX.md)

1. `AM-Setup.exe` auf diesem Rechner ausführen und bei **„Ordner Datenbankserver anlegen?“** **Ja** wählen.
   Der Ordner öffnet sich am Ende automatisch
   (im Installationsordner, Standard `%LOCALAPPDATA%\Programs\AM-Oberflaechentechnik\Datenbankserver`).
   *Tipp:* Für den Dauerbetrieb den Ordner an einen festen Ort kopieren, z. B. `C:\AM-Datenbank`.
2. Im Ordner PowerShell öffnen (Explorer-Adresszeile: `powershell` + Enter) und starten:
   ```
   docker compose up -d
   ```
   Beim ersten Start werden Datenbank, Rechte und Konten angelegt.
   Alternativ in **Portainer**: *Stacks → Add stack → Web editor* → Inhalt von `docker-compose.yml` einfügen → *Deploy*.

### Standardzugangsdaten

| Anmeldename | Rolle | Startpasswort |
|---|---|---|
| `administrator` | Administrator (inkl. Benutzerverwaltung) | `AM-Admin-2026` |
| `rahul`, `linda`, `leon`, `kevin` | Büro | `AM-Start-2026` |
| `produktion-oben`, `produktion-unten` | Produktion (nur Auftragsstatus) | `AM-Start-2026` |

Bei der **ersten Anmeldung muss jeder ein eigenes Passwort wählen.**
Für den Echtbetrieb **vor dem ersten Start** eigene Passwörter setzen: `.env.beispiel` als `.env`
speichern und ausfüllen (oder in Portainer als *Environment variables*). Details im Ordner:
`STANDARD-ZUGANGSDATEN.md`, `LIESMICH.md`.

## 3. Updates

| | Wie |
|---|---|
| **Programm** | prüft regelmäßig, lädt im Hintergrund, spielt **beim nächsten Programmstart** ein (mit Fortschrittsanzeige) – oder sofort über **Zahnrad → Updates → „Jetzt installieren und neu starten“** (ab 2.6.0). Danach zeigt es einmal an, was neu ist. |
| **Datenbank** | Dienst `aktualisierung` prüft alle 6 Stunden, **sichert vorher** und spielt neue Versionen in einem Schritt ein. |
| **Sicherheit** | Jede Version ist mit Ed25519 signiert (`version.json.sig`) und über SHA-256-Prüfsummen (`version.json`) abgesichert. Ohne gültige Signatur wird nichts eingespielt; ältere Versionen nie. |

Abschalten (falls gewünscht): Programm – `"updates": false` in `%APPDATA%\AM-Oberflaechentechnik\client.json`;
Datenbank – `AM_AUTO_UPDATE=aus`.

**Von Version 2.0.x:** einmalig `AM-Setup.exe` ausführen – ältere Versionen haben noch keine Update-Funktion.

Liegt ein Update bereit, zeigt ein **grüner Punkt am Zahnrad** oben rechts das an. Unter **Zahnrad → Updates** stehen die installierte Version, was neu ist, und der Knopf **„Nach Updates suchen“**.

### Zurück auf eine ältere Version

Alle Versionen bleiben unter [Releases](https://github.com/lucerado-labs/am-ap-updates/releases) verfügbar.
Tritt nach einem Update ein Fehler auf: beim gewünschten älteren Release `AM-Setup.exe` herunterladen und starten
(ab Version 2.2.0). Der Installer erkennt die neuere Version, fragt nach und installiert die ältere.
Automatische Updates **überspringen danach die fehlerhafte Version** und setzen erst mit der nächsten
Version (Fehlerbehebung) wieder ein. Ohne Fragen: `AM-Setup.exe --still --downgrade`.

## 4. Hilfe bei Problemen

| Problem | Lösung |
|---|---|
| Anmeldung: „Datenbankserver nicht erreichbar“ | Läuft Docker/der Container (`docker compose ps`)? Stimmt Rechnername/IP? Firewall auf dem Datenbank-Rechner: Port 5432 im Firmennetz freigeben. |
| „Benutzername oder Passwort falsch“ | Beim ersten Mal das Startpasswort verwenden. Passwort vergessen: der Administrator setzt es unter *Verwaltung → Passwort setzen* neu. |
| Leiste unten rechts zeigt „Offline“ | Weiterarbeiten ist möglich. Änderungen werden gespeichert und übertragen, sobald die Datenbank wieder da ist. Konflikte erscheinen unter „⚠“. |
| Protokoll des Programms | `%LOCALAPPDATA%\AM-Oberflaechentechnik\client.log` |
| Protokoll der Datenbank | im Datenbank-Ordner: `docker compose logs datenbank` bzw. `… aktualisierung` |
| Sicherungen holen | `docker cp am-sicherung:/sicherungen ./sicherungen` |

## Inhalt eines Releases

| Datei | Zweck |
|---|---|
| `AM-Setup.exe` | Installationsprogramm (enthält den AM-Client und die Dateien für den Datenbankserver) |
| `AM-Client-<Version>.exe` | Programmdatei für automatische Updates |
| `am-schema-<Nr>.sql` | Datenbank-Schema für automatische Datenbank-Updates |
| `version.json` / `version.json.sig` | Manifest mit Prüfsummen und Versionshinweisen / Signatur |

Releases werden ausschließlich automatisch von GitHub Actions erzeugt. Der Quellcode liegt in einem
privaten Repository. Fragen: Paradise Server IT Solutions.
