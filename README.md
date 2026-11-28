Erste Schritte
Voraussetzungen
Raspberry Pi 5 Model B Rev 1.0 mit X15 Lite 128 GB M.2 NVMe SSD

Raspberry Pi OS Lite / Debian 13 (64-Bit / aarch64) mit Hostname raspi5 und lokaler Domain .home

Installiertes git, python3 (ab 3.11 für tomllib), rsync, curl, jq sowie Docker Engine + Docker Compose Plugin

Konfigurierter SSH-Key (Ed25519) für GitHub-Commits

Einrichtung
Repository auf dem Raspberry Pi klonen:

Bash
git clone [https://github.com/dfluechter/pi-server-config.git](https://github.com/dfluechter/pi-server-config.git) ~/pi-server-config
cd ~/pi-server-config
Lokalen Pre-Commit-Hook aktivieren, damit keine Secrets committet werden können:

Bash
cp scripts/hooks/pre-commit .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
Erste Synchronisation der lokalen Konfigurationsdateien ausführen:

Bash
bash git-sync-configs.sh
Verwendung
Systemkonfigurationen sichern:

Bash
cd ~/pi-server-config && bash git-sync-configs.sh
git status -s
git add . && git commit -m "chore(config): sync server configurations" && git push
Konfigurationen auf einem neu aufgesetzten Pi wiederherstellen:

Bash
bash ~/pi-server-config/scripts/restore.sh --dry-run      # Vorschau ohne Änderungen
bash ~/pi-server-config/scripts/restore.sh --with-network # Vollständiger Restore inkl. eth0-Profil
Lokale Dienste im Heimnetzwerk aufrufen:

Plaintext
Pi-hole Admin:    [http://pi.hole/admin](http://pi.hole/admin)  oder  [http://raspi5.home/admin](http://raspi5.home/admin)
Paperless-ngx:    [http://paperless.home:8010](http://paperless.home:8010)
Squaremap (MC):   [http://raspi5.home:8080](http://raspi5.home:8080)
Samba Consume:    \\raspi5.home\paperless-consume
PaperMC aktualisieren & starten (Fill v3 API + Java 25 / Aikar's Flags):

Bash
~/minecraft-server/update-paper.sh          # Neueste Version laden, SHA256 prüfen & paper.jar aktualisieren
~/minecraft-server/update-paper.sh <VERSION> # Gezielte Minecraft-Version laden
mc-start                                    # Startet paper.jar mit Java 25 & Aikar's Flags
Paperless-ngx Stack verwalten:

Bash
cd ~/paperless
docker compose ps                           # Container-Status prüfen
docker compose pull && docker compose up -d # Images aktualisieren
Pi-hole-Gruppe Android-Spiele per CLI steuern:

Bash
sudo pihole-games-toggle status   # Aktuellen Status abfragen
sudo pihole-games-toggle on       # Gruppe aktivieren
sudo pihole-games-toggle off      # Gruppe deaktivieren
sudo pihole-games-toggle toggle   # Zustand umschalten
Pi-hole-Gruppe per LAN-Webhook vom Smartphone umschalten:

Plaintext
http://<PI-IPv4>:8765/toggle?token=<WEBHOOK_TOKEN>
Server-Status prüfen:

Bash
bash ~/pi-server-config/scripts/status.sh
Disaster Recovery & Backup-Strategie
Da binäre SSD-Vollabbilder (.img) mehrere Gigabyte groß sind und unzensierte Zugangsdaten enthalten, ist die Wiederherstellung bewusst zweistufig aufgebaut:

Konfigurations- & Code-Basis (dieses Repository):

Alle System-, Netzwerk-, Pi-hole-, Unbound-, Samba-, Jellyfin-, Docker- und Minecraft-Konfigurationen sind versioniert und maskiert auf GitHub gesichert.

Nach einer Neuinstallation von Raspberry Pi OS Lite (64-Bit) auf einer M.2-SSD stellt scripts/restore.sh sämtliche Dateien, Systemd-Units und Skripte reproduzierbar wieder her.

Offline-Vollimage & Dokumenten-Backup (lokal / NAS):

Komprimierte Block-Backups der gesamten 128 GB NVMe-SSD (inklusive Betriebssystem, SQLite-/PostgreSQL-Datenbanken, Paperless-Medienarchiv und Minecraft-Welten) sowie paperless/export-Sicherungen werden ausschließlich lokal auf externen Speichermedien oder im Heimnetzwerk (NAS/Samba) abgelegt, um im Hardware-Notfall eine 1:1-Wiederherstellung per Raspberry Pi Imager zu ermöglichen.

Sicherheitskonzept
Striktes Secret-Management: Geheime Tokens und Zugangsdaten (z. B. WEBHOOK_TOKEN in /etc/default/pihole-games-webhook, PAPERLESS_SECRET_KEY, POSTGRES_PASSWORD in ~/paperless/.env sowie Samba-Passwörter in tdbsam) verbleiben ausschließlich lokal auf dem Raspberry Pi (chmod 600) und werden nicht ins Repository kopiert.

Automatische Maskierung: git-sync-configs.sh bereinigt Passwörter und API-Keys in Dateien wie /etc/fstab oder .bashrc vor dem Kopieren.

Read-Only-System-Audits: Dokumentationsläufe über omp (server-doc-auditor) greifen außerhalb von ~/pi-workspace ausschließlich lesend auf das System zu und maskieren alle Netzwerk- und Authentifizierungsdaten.

Zweistufige Prüfung: Sowohl der lokale Git-Hook (scripts/hooks/pre-commit) als auch der GitHub-Actions-Workflow (.github/workflows/validate-configs.yml) blockieren Commits bzw. Pull Requests, sobald verdächtige Schlüssel oder Tokens erkannt werden.

Roadmap
[x] Pi-hole v6 mit Unbound (DNSSEC auf Port 5335) & autoritativem DHCP einrichten

[x] Client-spezifische Filtergruppen (Default & Android-Spiele) inkl. 1-Klick-Webhook implementieren

[x] PaperMC Minecraft-Server mit GeyserMC, Floodgate, Squaremap und Chunky konfigurieren

[x] update-paper.sh auf PaperMC Fill v3 API (SHA256, sort -V, Symlink paper.jar) und mc-start auf Java 25 + Aikar's Flags umstellen

[x] Lokale Netzwerk-Domain auf .home (raspi5.home) vereinheitlichen und .local-Konflikte beseitigen

[x] Docker Engine & Paperless-ngx (http://paperless.home:8010) inkl. Samba-Freigabe (paperless-consume) und HP-Scan-to-SMB einrichten

[x] Konfigurations-Sync (git-sync-configs.sh), Pre-Commit-Hook und CI-Validierung aufsetzen

[x] Automatisierte System-Audits via oh-my-pi (omp) für den lokalen Obsidian-Vault einrichten

[x] Automatisches Restore-Skript (scripts/restore.sh) für schnelle Neuinstallationen ergänzen

[x] Wöchentlichen GitHub-Actions-Check für neue PaperMC- und Plugin-Versionen hinzufügen

[ ] git-sync-configs.sh und scripts/restore.sh um ~/paperless/docker-compose.yml erweitern

[ ] Monatlichen Systemd-Timer für automatische Unbound Root-Hints-Updates ergänzen

Kontakt
Dominik Flüchter – @dfluechter

Projekt-Link: https://github.com/dfluechter/pi-server-config

Danksagungen
Best-README-Template – Strukturvorlage für diese Dokumentation

Icoziv Icons & ReadmeCodeGen SVG Icons Generator – Tech-Stack-Icons

Pi-hole & NLnet Labs Unbound

Paperless-ngx & Docker

PaperMC & GeyserMC
