<a id="readme-top"></a>

<div align="center">

[![Validate Configs](https://github.com/dfluechter/pi-server-config/actions/workflows/validate-configs.yml/badge.svg)](https://github.com/dfluechter/pi-server-config/actions/workflows/validate-configs.yml)
[![Upstream Updates](https://github.com/dfluechter/pi-server-config/actions/workflows/check-upstream-updates.yml/badge.svg)](https://github.com/dfluechter/pi-server-config/actions/workflows/check-upstream-updates.yml)
[![Platform](https://img.shields.io/badge/Hardware-Raspberry%20Pi%205%20Rev%201.0-C51A4A?logo=raspberrypi&logoColor=white)](https://github.com/dfluechter/pi-server-config)
[![OS](https://img.shields.io/badge/OS-Debian%20%2F%20Raspberry%20Pi%20OS-A81D33?logo=debian&logoColor=white)](https://github.com/dfluechter/pi-server-config)
[![DNS](https://img.shields.io/badge/DNS-Pi--hole%20v6%20%2B%20Unbound-96060C?logo=pihole&logoColor=white)](https://github.com/dfluechter/pi-server-config)
[![Minecraft](https://img.shields.io/badge/Minecraft-PaperMC%20%2B%20Geyser%2FFloodgate-62B47A)](https://github.com/dfluechter/pi-server-config)
[![Docker](https://img.shields.io/badge/Services-Docker%20%2B%20Paperless--ngx-2496ED?logo=docker&logoColor=white)](https://github.com/dfluechter/pi-server-config)

<br />

<h1 align="center">pi-server-config</h1>

  <p align="center">
    Zentrales Konfigurations-, Automatisierungs- und Disaster-Recovery-Repository für meinen produktiven Raspberry Pi 5 Heimserver (<code>raspi5.home</code>).
    <br />
    <a href="#repository-struktur"><strong>Struktur erkunden »</strong></a>
    <br />
    <br />
    <a href="#hardware--infrastruktur">Hardware</a>
    &middot;
    <a href="#über-das-projekt">Architektur</a>
    &middot;
    <a href="#erste-schritte">Installation</a>
    &middot;
    <a href="#verwendung">Verwendung</a>
    &middot;
    <a href="#sicherheitskonzept">Sicherheit</a>
    ·
    <a href="https://dfluechter.github.io/pi-server-config/visualizer.html"><strong>🌐 Interaktive Architektur</strong></a>
  </p>
</div>

<details>
  <summary>Inhaltsverzeichnis</summary>
  <ol>
    <li>
      <a href="#über-das-projekt">Über das Projekt</a>
      <ul>
        <li><a href="#hardware--infrastruktur">Hardware & Infrastruktur</a></li>
        <li><a href="#kernkomponenten">Kernkomponenten</a></li>
        <li><a href="#technologien--tech-stack">Technologien & Tech-Stack</a></li>
      </ul>
    </li>
    <li><a href="#repository-struktur">Repository-Struktur</a></li>
    <li>
      <a href="#erste-schritte">Erste Schritte</a>
      <ul>
        <li><a href="#voraussetzungen">Voraussetzungen</a></li>
        <li><a href="#einrichtung">Einrichtung</a></li>
      </ul>
    </li>
    <li><a href="#verwendung">Verwendung</a></li>
    <li><a href="#disaster-recovery--backup-strategie">Disaster Recovery & Backup-Strategie</a></li>
    <li><a href="#sicherheitskonzept">Sicherheitskonzept</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#kontakt">Kontakt</a></li>
    <li><a href="#danksagungen">Danksagungen</a></li>
  </ol>
</details>

---

## Über das Projekt

Dieses Repository versioniert sämtliche System-, Netzwerk-, Dienst- und Gaming-Konfigurationen meines **Raspberry Pi 5** (`raspi5.home`). Ziel ist ein reproduzierbares, abgesichertes Setup mit automatisierter Konfigurations-Synchronisation (`git-sync-configs.sh`), schneller Wiederherstellung (`scripts/restore.sh` inklusive `--dry-run` und `--with-network`), lokalem Secret-Filtering per Git-Hook (`scripts/hooks/pre-commit`) und kontinuierlicher Validierung über GitHub Actions (`.github/workflows/validate-configs.yml`).

### Hardware & Infrastruktur

| Komponente | Spezifikation / Modell | Einsatzbereich |
| :--- | :--- | :--- |
| **Single-Board Computer** | Raspberry Pi 5 Model B Rev 1.0 (`BCM2712`, Quad-Core Cortex-A76, `aarch64`) | Zentrale Server-Plattform (24/7-Betrieb) |
| **Arbeitsspeicher** | 4,0 GiB LPDDR4X SDRAM + 2 GiB `zram0` Swap | JVM-Heap (PaperMC), DNS-Cache, Paperless-ngx & Jellyfin |
| **Systemlaufwerk (Boot)** | X15 Lite SSD 128 GB (`nvme0n1`, 119,2 GiB, PCIe NVMe) | Raspberry Pi OS, Datenbanken, Dokumente & Minecraft-Welt |
| **Netzwerkanbindung** | Gigabit Ethernet (`eth0`, statische IPv4, Domain `.home`) | Latenzarmer DNS-, DHCP-, Dokumenten- & Gaming-Betrieb |

### Kernkomponenten

- **DNS, Ad-Blocking & DHCP (Pi-hole v6 + Unbound):**
  - Autoritativer DHCP-Server im Heimnetzwerk (statische Host-IPv4 auf `eth0`).
  - Einheitliche lokale Such- und Zieldomain **`.home`** (`raspi5.home`) ohne `.local`-Konflikte sowie lokaler DNS-Eintrag für **`paperless.home`**.
  - Lokaler rekursiver DNS-Resolver über **Unbound** (`127.0.0.1#5335`) mit aktiver **DNSSEC**-Validierung.
  - Getrennte Filtergruppen (`Default` für alle Clients, `Android-Spiele` für temporäre Rewarded-Ad-Ausnahmen) inkl. CLI-Toggle (`pihole-games-toggle`) und token-geschütztem LAN-Webhook (`pihole-games-webhook`) mit 30-Minuten-Auto-Off.
- **Dokumentenmanagement & Scan-Workflow (Paperless-ngx + Docker):**
  - Containerisierter **Paperless-ngx**-Stack über `paperless/docker-compose.yml` (inkl. PostgreSQL, Valkey, Gotenberg und Tika) auf Port **`8010`** (`http://paperless.home:8010`).
  - Direkte Scan-to-SMB-Integration für den Netzwerkdrucker sowie Import über die Samba-Freigabe `paperless-consume`.
- **Media & Dateifreigaben (Jellyfin & Samba):**
  - **Jellyfin Media Server** mit angepassten Systemd-Overrides.
  - **Samba** (`smb.conf`) für lokale Netzwerkfreigaben (u. a. `paperless-consume`) und persistente Speicher-Mounts (`fstab`, im Repository mit maskierten Zugangsdaten).
- **Minecraft Cross-Play Server (PaperMC + Geyser + Floodgate):**
  - Performanter **PaperMC**-Server inklusive **GeyserMC** und **Floodgate** für Bedrock-Cross-Play, gestartet über `mc-start` (`/usr/local/bin/mc-start` mit Java 25 und Aikar's Flags).
  - Karten-Rendering mit **Squaremap**, Welt-Vorberechnung mit **Chunky** und Update-Skript (`minecraft/update-paper.sh`).
- **Backup, Restore, Security & CI:**
  - Automatische Übernahme produktiver Systemdateien nach `~/pi-server-config` (`git-sync-configs.sh`) inklusive Maskierung sensibler Zugangsdaten (`fstab` und Shell-Konfigurationen) sowie Erfassung von `paperless/docker-compose.yml` und `mc-start`.
  - Wiederherstellungsskript (`scripts/restore.sh`) mit `--dry-run`-Vorschau, Backup bestehender Zieldateien vor dem Überschreiben und `--with-network` für Neuinstallationen.
  - Lokaler `pre-commit`-Hook (`scripts/hooks/pre-commit`) gegen versehentliche Secrets/Tokens, Konfigurations-CI (`.github/workflows/validate-configs.yml` mit `bash -n`, `shellcheck -x`, YAML/TOML/Python-Prüfung und Secret-Scan) sowie wöchentlicher Upstream-Update-Check (`check-upstream-updates.yml`).
- **Automatisierte System-Dokumentation (`oh-my-pi` / `omp`):**
  - Ergänzend zum Konfigurations-Backup kommt in einer getrennten lokalen Arbeitsumgebung (`~/pi-workspace`) der CLI-Agent **`oh-my-pi` (`omp`)** zum Einsatz, um Dienste lesend (`read-only`) zu erfassen und maskierte Markdown-Notizen in einem lokalen Obsidian-Vault abzulegen.

### Technologien & Tech-Stack

<div align="center">

[![Tech Stack Icoziv](https://i.icoziv.workers.dev/icons?i=raspberrypi,debian,linux,docker,postgres,bash,py,git,github,githubactions,sqlite&theme=dark)](https://github.com/thuongtruong109/icoziv)

</div>

<br />

- **Hardware & OS:** Raspberry Pi 5 Model B Rev 1.0 (`aarch64`), Debian / Raspberry Pi OS (Boot von X15 Lite 128 GB NVMe SSD), NetworkManager (`nmcli`), Systemd
- **Netzwerk & DNS:** Pi-hole v6 (`pihole-FTL`), Unbound (DNSSEC), `dnsmasq`, lokale Domain `.home`
- **Container & Dienste:** Docker Engine & Docker Compose, Paperless-ngx (PostgreSQL, Valkey, Gotenberg, Tika), Jellyfin, Samba, PaperMC, GeyserMC, Floodgate, Squaremap, Chunky
- **Automatisierung, Doku & CI:** Bash, Python 3.13, `oh-my-pi` (`omp`), Git Hooks, GitHub Actions, ShellCheck, yamllint

<p align="right">(<a href="#readme-top">nach oben</a>)</p>

---

## Repository-Struktur

```text
pi-server-config/
├── .github/
│   └── workflows/
│       ├── check-upstream-updates.yml # Wöchentlicher Release-Check (PaperMC, Plugins, Pi-hole)
│       └── validate-configs.yml       # CI-Validierung (ShellCheck, YAML, TOML, Python, Secrets)
├── config/
│   ├── pihole/                        # Pi-hole v6 Konfigurationen (pihole.toml, dnsmasq.conf, custom.list)
│   ├── samba/                         # Samba Freigabe-Konfiguration (smb.conf inkl. paperless-consume)
│   ├── system/
│   │   ├── systemd/                   # Eigene Systemd-Units & Overrides (Pi-hole, Jellyfin, Webhook)
│   │   ├── usr_local_bin/             # Eigene CLI-Tools & Dienste (inkl. mc-start, git-sync-configs, pihole-games-*)
│   │   ├── bashrc / bash_aliases      # Shell-Umgebung & Aliase (Secrets maskiert)
│   │   ├── config.txt / cmdline.txt   # Boot- & Kernel-Parameter
│   │   ├── fstab                      # Mount-Konfiguration (Passwörter maskiert)
│   │   ├── resolv.conf                # Lokale DNS-Resolver-Konfiguration
│   │   ├── sshd_config                # SSH-Server-Konfiguration
│   │   └── wired-connection-1.nmconnection # Statisches IPv4-Profil (eth0)
│   └── unbound/                       # Rekursiver DNS-Resolver (/etc/unbound/unbound.conf.d/*)
├── minecraft/
│   ├── config/                        # PaperMC Konfigurationen (paper-global.yml, paper-world-defaults.yml)
│   ├── plugins/                       # Plugin-Configs (Geyser-Spigot, Squaremap, Chunky)
│   ├── server.properties              # Minecraft Server-Eigenschaften
│   └── update-paper.sh                # Automatisches PaperMC-Update-Skript
├── paperless/                         # Docker-Compose-Definition (ohne .env/Secrets)
│   └── docker-compose.yml             # Paperless-ngx, PostgreSQL, Valkey, Gotenberg & Tika
├── scripts/
│   ├── hooks/pre-commit               # Lokaler Secret- & Token-Scanner vor jedem Commit
│   ├── install-minecraft-server.sh    # Installationsskript für PaperMC
│   ├── restore.sh                     # Automatisches Restore-Skript für Neuinstallationen
│   └── status.sh                      # System- & Dienst-Statusübersicht
├── shell/
│   └── functions.sh                   # Wiederverwendbare Shell-Funktionen
├── git-sync-configs.sh                # Hauptskript zur Synchronisation aller System-Configs
└── README.md
```

---

## Erste Schritte

### Voraussetzungen

- Raspberry Pi 5 Model B Rev 1.0 mit X15 Lite 128 GB M.2 NVMe SSD
- Raspberry Pi OS Lite (64-Bit / `aarch64`) mit Hostname `raspi5` und lokaler Domain `.home`
- Installiertes `git`, `python3` (ab 3.11 für `tomllib`), `rsync`, `shellcheck` sowie Docker Engine + Docker Compose Plugin
- Konfigurierter SSH-Key (Ed25519) für GitHub-Commits

### Einrichtung

1. Repository auf dem Raspberry Pi klonen:
   ```bash
   git clone [https://github.com/dfluechter/pi-server-config.git](https://github.com/dfluechter/pi-server-config.git) ~/pi-server-config
   cd ~/pi-server-config
   ```
2. Lokalen Pre-Commit-Hook aktivieren und ausführbar machen, damit keine Secrets committet werden können:
   ```bash
   cp scripts/hooks/pre-commit .git/hooks/pre-commit
   chmod +x scripts/hooks/pre-commit .git/hooks/pre-commit
   ```
3. Erste Synchronisation der lokalen Konfigurationsdateien ausführen:
   ```bash
   bash git-sync-configs.sh
   ```

---

## Verwendung

- **Systemkonfigurationen sichern, prüfen und pushen:**
  ```bash
  cd ~/pi-server-config
  bash git-sync-configs.sh
  git status -s
  git add -A
  bash scripts/hooks/pre-commit
  git commit -m "chore(config): sync server configurations"
  git pull --rebase origin main
  git push origin main
  ```
- **Konfigurationen auf einem neu aufgesetzten Pi wiederherstellen:**
  ```bash
  bash ~/pi-server-config/scripts/restore.sh --dry-run      # Vorschau ohne Änderungen
  bash ~/pi-server-config/scripts/restore.sh --with-network # Vollständiger Restore inkl. eth0-Profil
  ```
- **Lokale Dienste im Heimnetzwerk aufrufen:**
  ```text
  Pi-hole Admin:    [http://pi.hole/admin](http://pi.hole/admin)  oder  [http://raspi5.home/admin](http://raspi5.home/admin)
  Paperless-ngx:    [http://paperless.home:8010](http://paperless.home:8010)
  Squaremap (MC):   [http://raspi5.home:8080](http://raspi5.home:8080)
  Samba Consume:    \\raspi5.home\paperless-consume
  ```
- **Paperless-ngx Stack verwalten:**
  ```bash
  cd ~/paperless
  chmod 600 ~/paperless/.env
  docker compose ps
  docker compose pull && docker compose up -d
  ```
- **Pi-hole-Gruppe `Android-Spiele` per CLI steuern:**
  ```bash
  sudo pihole-games-toggle status   # Aktuellen Status abfragen
  sudo pihole-games-toggle on       # Gruppe aktivieren
  sudo pihole-games-toggle off      # Gruppe deaktivieren
  sudo pihole-games-toggle toggle   # Zustand umschalten
  ```
- **Pi-hole-Gruppe per LAN-Webhook vom Smartphone umschalten:**
  ```text
  http://<PI-IPv4>:8765/toggle?token=<WEBHOOK_TOKEN>
  ```
- **Server-Status prüfen:**
  ```bash
  bash ~/pi-server-config/scripts/status.sh
  ```

---

## Disaster Recovery & Backup-Strategie

Da binäre SSD-Vollabbilder (`.img`) groß sind und unzensierte Zugangsdaten enthalten, ist die Wiederherstellung zweistufig aufgebaut:

1. **Konfigurations- & Code-Basis (dieses Repository):**
   - Alle System-, Netzwerk-, Pi-hole-, Unbound-, Samba-, Jellyfin-, Docker- und Minecraft-Konfigurationen sind versioniert und maskiert auf GitHub gesichert.
   - Nach einer Neuinstallation von **Raspberry Pi OS Lite (64-Bit)** auf einer M.2-SSD stellt `scripts/restore.sh` Dateien, Systemd-Units und Skripte reproduzierbar wieder her.
2. **Offline-Vollimage & Dokumenten-Backup (lokal / NAS):**
   - Komprimierte Block-Backups der gesamten 128 GB NVMe-SSD (inklusive Betriebssystem, Datenbanken, Paperless-Medienarchiv und Minecraft-Welten) sowie `paperless/export`-Sicherungen verbleiben lokal bzw. auf externen Medien/NAS.

---

## Sicherheitskonzept

- **Striktes Secret-Management:** Geheime Tokens und Zugangsdaten (z. B. `WEBHOOK_TOKEN` in `/etc/default/pihole-games-webhook`, `PAPERLESS_SECRET_KEY` und `POSTGRES_PASSWORD` in `~/paperless/.env` sowie Samba-Passwörter in `tdbsam`) bleiben ausschließlich lokal auf dem Raspberry Pi (`chmod 600`) und werden nicht ins Repository übernommen.
- **Automatische Maskierung:** `git-sync-configs.sh` bereinigt Passwörter und API-Keys in Dateien wie `/etc/fstab` oder Shell-Konfigurationen vor dem Kopieren.
- **Read-Only-System-Audits:** Dokumentationsläufe über `omp` (`server-doc-auditor`) greifen außerhalb von `~/pi-workspace` ausschließlich lesend auf das System zu und maskieren sensible Werte.
- **Zweistufige Prüfung:** Sowohl der lokale Git-Hook (`scripts/hooks/pre-commit`) als auch der GitHub-Actions-Workflow (`.github/workflows/validate-configs.yml`) prüfen Skripte, YAML/TOML/Python-Dateien und potenzielle Secret-Treffer.

---

## Roadmap

- [x] Pi-hole v6 mit Unbound (DNSSEC auf Port 5335) & autoritativem DHCP einrichten
- [x] Client-spezifische Filtergruppen (`Default` & `Android-Spiele`) inkl. 1-Klick-Webhook implementieren
- [x] PaperMC Minecraft-Server mit GeyserMC, Floodgate, Squaremap, Chunky und `mc-start` konfigurieren
- [x] Lokale Netzwerk-Domain auf `.home` (`raspi5.home`) vereinheitlichen und `.local`-Konflikte beseitigen
- [x] Docker Engine & Paperless-ngx (`http://paperless.home:8010`) inkl. Samba-Freigabe (`paperless-consume`) und Scan-to-SMB einrichten
- [x] Konfigurations-Sync (`git-sync-configs.sh`), `restore.sh`, Pre-Commit-Hook und CI-Validierung (`validate-configs.yml`) integrieren und bereinigen
- [x] Automatisierte System-Audits via `oh-my-pi` (`omp`) für den lokalen Obsidian-Vault einrichten
- [x] Wöchentlichen GitHub-Actions-Check für neue PaperMC- und Plugin-Versionen hinzufügen
- [ ] Monatlichen Systemd-Timer für automatische Unbound Root-Hints-Updates ergänzen

---

## Kontakt

**Dominik Flüchter** – [@dfluechter](https://github.com/dfluechter)  
Projekt-Link: [https://github.com/dfluechter/pi-server-config](https://github.com/dfluechter/pi-server-config)

---

## Danksagungen

- [Best-README-Template](https://github.com/othneildrew/Best-README-Template) – Strukturvorlage für diese Dokumentation
- [Icoziv Icons](https://github.com/thuongtruong109/icoziv) – Tech-Stack-Icons
- [Pi-hole](https://pi-hole.net/) & [NLnet Labs Unbound](https://nlnetlabs.nl/projects/unbound/about/)
- [Paperless-ngx](https://docs.paperless-ngx.com/) & [Docker](https://www.docker.com/)
- [PaperMC](https://papermc.io/) & [GeyserMC](https://geysermc.org/)
