# OpenClaw Deployment Guide

Diese Anleitung beschreibt die Installation und Konfiguration von OpenClaw auf einer Debian-VM im User-Mode.

## Voraussetzungen

- Debian 12+ mit systemd
- Node.js v22+ und npm
- Git
- `loginctl enable-linger` für den Benutzer

## Schnellstart

### 1. Linger aktivieren (einmalig als root)

```bash
sudo loginctl enable-linger sbin
```

**Wichtig:** Dies erlaubt dem User-Service, nach Logout weiterzulaufen.

### 2. openclaw CLI installieren

```bash
# NPM global prefix einrichten (falls nicht vorhanden)
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH="$HOME/.npm-global/bin:$PATH"

# In ~/.bashrc hinzufügen:
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc

# OpenClaw über GitHub Package installieren
# GitHub PAT mit read:packages Berechtigung erforderlich
npm install -g @elwinehlers/openclaw --registry=https://npm.pkg.github.com
```

### 3. Verzeichnisstruktur anlegen

```bash
mkdir -p ~/.openclaw/{workspace,storage}
mkdir -p ~/.config/systemd/user
```

### 4. Konfiguration kopieren

```bash
cp openclaw.json ~/.openclaw/workspace/
cp exec-approvals.json ~/.openclaw/workspace/
```

### 5. Environment Variables setzen

Erstelle `~/.openclaw/.env`:

```bash
# NVIDIA NIM API Key für kimi-k2.5
NVIDIA_API_KEY=dein_nvidia_api_key_hier

# OpenClaw interner API Key (optional)
OPENCLAW_API_KEY=dein_openclaw_key_hier
```

Lade die Variablen:

```bash
set -a && source ~/.openclaw/.env && set +a
```

### 6. Systemd Service installieren

```bash
cp openclaw-gateway.service ~/.config/systemd/user/
systemctl --user daemon-reload
```

### 7. Service starten

```bash
systemctl --user start openclaw-gateway
systemctl --user status openclaw-gateway
```

## Befehlsübersicht (User-Mode)

| Befehl | Beschreibung |
|--------|--------------|
| `systemctl --user status openclaw-gateway` | Status anzeigen |
| `systemctl --user start openclaw-gateway` | Service starten |
| `systemctl --user stop openclaw-gateway` | Service stoppen |
| `systemctl --user restart openclaw-gateway` | Service neu starten |
| `systemctl --user enable openclaw-gateway` | Autostart aktivieren |
| `systemctl --user disable openclaw-gateway` | Autostart deaktivieren |
| `journalctl --user -u openclaw-gateway -f` | Logs live anzeigen |

## Wichtige Hinweise

### API-Keys

- **Keine Keys in Config-Dateien hardcoden!**
- Verwende Environment Variables oder `.env` Datei
- NVIDIA API Key unter: https://build.nvidia.com/

### Sicherheit

- `exec-approvals.json` definiert erlaubte Tools
- sensitive Operationen erfordern "ask" (Bestätigung)
- Service läuft unter User-Rechten (kein root nötig)

### Troubleshooting

**Service startet nicht:**
```bash
journalctl --user -u openclaw-gateway --no-pager -n 50
```

**Config-Validierung:**
```bash
openclaw gateway config.validate --config ~/.openclaw/workspace/openclaw.json
```

**Berechtigungen prüfen:**
```bash
ls -la ~/.openclaw/
ls -la ~/.config/systemd/user/
```

## Dateien im Überblick

| Datei | Zweck |
|-------|-------|
| `openclaw.json` | Hauptkonfiguration (Models, Tools, Provider) |
| `exec-approvals.json` | Tool-Berechtigungen |
| `openclaw-gateway.service` | systemd Unit-Datei |
| `README.md` | Diese Anleitung |

---

**Status:** 🟢 Deployment-Ready | **Model:** moonshotai/kimi-k2.5 via NVIDIA NIM
