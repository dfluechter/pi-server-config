<a id="readme-top" href="https://github.com/dfluechter/pi-server-config">
  <img src="docs/assets/hero-banner.png" alt="pi-server-config Hero Banner" width="100%">
</a>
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
        <li><a href="#hardware--infrastruktur">Hardware &amp; Infrastruktur</a></li>
        <li><a href="#module--wichtige-befehle">Module &amp; wichtige Befehle</a></li>
        <li><a href="#technologien--tech-stack">Technologien &amp; Tech-Stack</a></li>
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
    <li><a href="#disaster-recovery--backup-strategie">Disaster Recovery &amp; Backup-Strategie</a></li>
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

---

<a id="verwendung"></a>

### Module & wichtige Befehle

#### 1. DNS, Ad-Blocking & DHCP (Pi-hole v6 + Unbound)
- Autoritativer DHCP-Server im Heimnetzwerk (statische Host-IPv4 auf `eth0`) und einheitliche lokale Domain `.home` (`raspi5.home`, `paperless.home`) ohne `.local`-Konflikte.
- Lokaler rekursiver DNS-Resolver über **Unbound** (`127.0.0.1#5335`) mit aktiver **DNSSEC**-Validierung und monatlichem Systemd-Timer (`unbound-root-hints.timer`) für `root.hints`.
- Getrennte Filtergruppen (`Default` & `Android-Spiele`) inkl. CLI-Toggle (`pihole-games-toggle`) und token-geschütztem LAN-Webhook (`pihole-games-webhook`, 30-Minuten-Auto-Off).

```bash
# Weboberfläche
# http://pi.hole/admin  oder  http://raspi5.home/admin

# Pi-hole-Gruppe Android-Spiele per CLI steuern
sudo pihole-games-toggle status
sudo pihole-games-toggle on
sudo pihole-games-toggle off
sudo pihole-games-toggle toggle

# LAN-Webhook vom Smartphone
# http://<PI-IPv4>:8765/toggle?token=<WEBHOOK_TOKEN>

# Unbound & Root-Hints-Timer prüfen
sudo unbound-checkconf
sudo systemctl list-timers unbound-root-hints.timer
sudo systemctl start unbound-root-hints.service
```

#### 2. Dokumentenmanagement & Scan-Workflow (Paperless-ngx + Docker)
- Containerisierter **Paperless-ngx**-Stack über `paperless/docker-compose.yml` (PostgreSQL, Valkey, Gotenberg, Tika) auf Port `8010`.
- Direkte Scan-to-SMB-Integration für den Netzwerkdrucker über die Samba-Freigabe `paperless-consume`.

```bash
# Weboberfläche
# http://paperless.home:8010

# Stack prüfen und aktualisieren
cd ~/paperless
chmod 600 ~/paperless/.env
docker compose ps
docker compose pull && docker compose up -d
```

#### 3. Media & Dateifreigaben (Jellyfin & Samba)
- **Jellyfin Media Server** mit angepassten Systemd-Overrides (`config/system/systemd/jellyfin.service.conf`).
- **Samba** (`config/samba/smb.conf`) für lokale Netzwerkfreigaben (u. a. `paperless-consume`) und persistente Speicher-Mounts (`fstab`, im Repo mit maskierten Zugangsdaten).

```bash
# Samba-Freigabe für den Dokumenten-Import
# \\raspi5.home\paperless-consume
```

#### 4. Minecraft Cross-Play Server (PaperMC + GeyserMC + Floodgate)
- Performanter **PaperMC**-Server inklusive **GeyserMC** und **Floodgate** für Bedrock-Cross-Play, gestartet über `/usr/local/bin/mc-start` (Java 25 & Aikar's Flags).
- Karten-Rendering mit **Squaremap**, Welt-Vorberechnung mit **Chunky** und automatisiertes Update über `minecraft/update-paper.sh`.

```bash
# Web-Karte
# http://raspi5.home:8080

# Server starten / aktualisieren / neu aufsetzen
mc-start
bash ~/minecraft-server/update-paper.sh
bash ~/pi-server-config/scripts/install-minecraft-server.sh
```

#### 5. Backup, Restore, Security & CI
- Automatische Übernahme produktiver Systemdateien nach `~/pi-server-config` per `git-sync-configs.sh` inklusive Maskierung sensibler Zugangsdaten (`fstab`, Shell-Konfigurationen, `server.properties`).
- Wiederherstellungsskript (`scripts/restore.sh`) mit `--dry-run`-Vorschau, Backup bestehender Zieldateien und `--with-network` für Neuinstallationen.
- Lokaler `pre-commit`-Hook (`scripts/hooks/pre-commit`) sowie GitHub Actions (`validate-configs.yml` & `check-upstream-updates.yml`).

```bash
# Systemkonfigurationen sichern, prüfen und pushen
cd ~/pi-server-config
bash git-sync-configs.sh
git status -s
git add -A
bash scripts/hooks/pre-commit
git commit -m "chore(config): sync server configurations"
git pull --rebase origin main
git push origin main

# Konfigurationen auf einem neu aufgesetzten Pi wiederherstellen
bash ~/pi-server-config/scripts/restore.sh --dry-run
bash ~/pi-server-config/scripts/restore.sh --with-network

# System- & Dienst-Statusübersicht
bash ~/pi-server-config/scripts/status.sh
```

#### 6. Automatisierte System-Dokumentation (oh-my-pi / omp)
- Ergänzend zum Konfigurations-Backup läuft in einer getrennten lokalen Arbeitsumgebung (`~/pi-workspace`) der CLI-Agent **oh-my-pi (`omp`)** (`server-doc-auditor`), um Dienste ausschließlich lesend (*read-only*) zu erfassen und maskierte Markdown-Notizen in einem lokalen Obsidian-Vault abzulegen.

---

### Technologien & Tech-Stack
- **Hardware & OS:** Raspberry Pi 5 Model B Rev 1.0 (`aarch64`), Debian / Raspberry Pi OS (Boot von X15 Lite 128 GB NVMe SSD), NetworkManager (`nmcli`), Systemd
- **Netzwerk & DNS:** Pi-hole v6 (`pihole-FTL`), Unbound (DNSSEC), `dnsmasq`, lokale Domain `.home`
- **Container & Dienste:** Docker Engine & Docker Compose, Paperless-ngx (PostgreSQL, Valkey, Gotenberg, Tika), Jellyfin, Samba, PaperMC, GeyserMC, Floodgate, Squaremap, Chunky
- **Automatisierung, Doku & CI:** Bash, Python 3.13, `oh-my-pi` (`omp`), Git Hooks, GitHub Actions, ShellCheck, `yamllint`

---

<p align="right">(<a href="#readme-top">nach oben</a>)</p>

## Repository-Struktur

```text
pi-server-config/
├── .github/
│   └── workflows/
│       ├── check-upstream-updates.yml    # Wöchentlicher Release-Check (PaperMC, Plugins, Pi-hole)
│       └── validate-configs.yml          # CI-Validierung (ShellCheck, YAML, TOML, Python, Secrets)
├── config/
│   ├── pihole/                           # Pi-hole v6 Konfigurationen (pihole.toml, dnsmasq.conf, custom.list)
│   ├── samba/                            # Samba Freigabe-Konfiguration (smb.conf inkl. paperless-consume)
│   ├── system/
│   │   ├── systemd/                      # Eigene Systemd-Units & Overrides (Pi-hole, Unbound-Timer, Jellyfin, Webhook)
│   │   ├── usr_local_bin/                # Eigene CLI-Tools & Dienste (mc-start, git-sync-configs, pihole-games-*)
│   │   ├── bashrc / bash_aliases         # Shell-Umgebung & Aliase (Secrets maskiert)
│   │   ├── config.txt / cmdline.txt      # Boot- & Kernel-Parameter
│   │   ├── fstab                         # Mount-Konfiguration (Passwörter maskiert)
│   │   ├── resolv.conf                   # Lokale DNS-Resolver-Konfiguration
│   │   ├── sshd_config                   # SSH-Server-Konfiguration
│   │   └── wired-connection-1.nmconnection # Statisches IPv4-Profil (eth0)
│   └── unbound/                          # Rekursiver DNS-Resolver (/etc/unbound/unbound.conf.d/*)
├── minecraft/
│   ├── config/                           # PaperMC Konfigurationen (paper-global.yml, paper-world-defaults.yml)
│   ├── plugins/                          # Plugin-Configs (Geyser-Spigot, Squaremap, Chunky)
│   ├── server.properties                 # Minecraft Server-Eigenschaften (Secrets maskiert)
│   └── update-paper.sh                   # Automatisches PaperMC-Update-Skript
├── paperless/                            # Docker-Compose-Definition (ohne .env/Secrets)
│   └── docker-compose.yml                # Paperless-ngx, PostgreSQL, Valkey, Gotenberg & Tika
├── scripts/
│   ├── hooks/pre-commit                  # Lokaler Secret- & Token-Scanner vor jedem Commit
│   ├── install-minecraft-server.sh       # Installationsskript für PaperMC
│   ├── restore.sh                        # Automatisches Restore-Skript für Neuinstallationen
│   └── status.sh                         # System- & Dienst-Statusübersicht
├── shell/
│   └── functions.sh                      # Wiederverwendbare Shell-Funktionen
├── git-sync-configs.sh                   # Hauptskript zur Synchronisation aller System-Configs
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
```bash
git clone git@github.com:dfluechter/pi-server-config.git ~/pi-server-config
cd ~/pi-server-config
cp scripts/hooks/pre-commit .git/hooks/pre-commit
chmod +x scripts/hooks/pre-commit .git/hooks/pre-commit
bash git-sync-configs.sh
```

---

## Disaster Recovery & Backup-Strategie

Da binäre SSD-Vollabbilder (`.img`) groß sind und unzensierte Zugangsdaten enthalten, ist die Wiederherstellung zweistufig aufgebaut:
1. **Konfigurations- & Code-Basis (dieses Repository):** Alle System-, Netzwerk-, Pi-hole-, Unbound-, Samba-, Jellyfin-, Docker- und Minecraft-Konfigurationen sind versioniert und maskiert auf GitHub gesichert. Nach einer Neuinstallation von **Raspberry Pi OS Lite (64-Bit)** stellt `scripts/restore.sh` Dateien, Systemd-Units und Skripte reproduzierbar wieder her.
2. **Offline-Vollimage & Dokumenten-Backup (lokal / NAS):** Komprimierte Block-Backups der gesamten 128 GB NVMe-SSD sowie `paperless/export`-Sicherungen verbleiben lokal bzw. auf externen Medien/NAS.

---

## Sicherheitskonzept

- **Striktes Secret-Management:** Geheime Tokens und Zugangsdaten (`WEBHOOK_TOKEN` in `/etc/default/pihole-games-webhook`, `PAPERLESS_SECRET_KEY` und `POSTGRES_PASSWORD` in `~/paperless/.env`, Samba-Passwörter in `tdbsam`) bleiben ausschließlich lokal auf dem Raspberry Pi (`chmod 600`).
- **Automatische Maskierung:** `git-sync-configs.sh` bereinigt Passwörter und API-Keys vor dem Kopieren ins Repository.
- **Read-Only-System-Audits:** Dokumentationsläufe über `omp` (`server-doc-auditor`) greifen außerhalb von `~/pi-workspace` ausschließlich lesend zu und maskieren sensible Werte.
- **Zweistufige Prüfung:** Sowohl `scripts/hooks/pre-commit` als auch `.github/workflows/validate-configs.yml` prüfen Skripte, YAML/TOML/Python-Dateien und potenzielle Secret-Treffer.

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
- [x] Monatlichen Systemd-Timer für automatische Unbound Root-Hints-Updates ergänzen

---

## Kontakt

**Dominik Flüchter** – [@dfluechter](https://github.com/dfluechter)  
Projekt-Link: [https://github.com/dfluechter/pi-server-config](https://github.com/dfluechter/pi-server-config)

## Danksagungen
- [Best-README-Template](https://github.com/othneildrew/Best-README-Template) – Strukturvorlage für diese Dokumentation
- [Icoziv Icons](https://github.com/thuongtruong109/icoziv) – Tech-Stack-Icons
- [Pi-hole](https://pi-hole.net/) & [NLnet Labs Unbound](https://nlnetlabs.nl/projects/unbound/about/)
- [Paperless-ngx](https://docs.paperless-ngx.com/) & [Docker](https://www.docker.com/)
- [PaperMC](https://papermc.io/) & [GeyserMC](https://geysermc.org/)
