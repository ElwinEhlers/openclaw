# OpenClaw – Konfiguration & Neuinstallation

Konfigurationsdateien für OpenClaw mit NVIDIA NIM (Kimi K2.5) und Telegram-Integration auf Debian.
Bei einer Neuinstallation alle Schritte der Reihe nach ausführen.

---

## Voraussetzungen

- Debian 12+ mit systemd
- Node.js 22 LTS (empfohlen via [Volta](https://volta.sh))
- `loginctl enable-linger` aktiviert
- GitHub Personal Access Token (für npm registry)

---

## Neuinstallation

### 1. Linger aktivieren (einmalig als root)

```bash
sudo loginctl enable-linger USERNAME
```

> Ermöglicht dem User-Service weiterzulaufen, auch ohne aktive Login-Session.

### 2. Node.js installieren

```bash
# Volta (empfohlen)
curl https://get.volta.sh | bash
volta install node@22

# Oder NodeSource
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt-get install -y nodejs
```

### 3. OpenClaw installieren

```bash
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

npm install -g @elwinehlers/openclaw --registry=https://npm.pkg.github.com
```

> GitHub PAT Token für den registry-Zugriff erstellen:
> GitHub → Settings → Developer settings → Personal access tokens → read:packages

### 4. Verzeichnisstruktur anlegen

```bash
mkdir -p ~/.openclaw/{workspace,storage,credentials,logs}
mkdir -p ~/.config/systemd/user
```

### 5. Repository klonen und Dateien kopieren

```bash
git clone https://github.com/ElwinEhlers/openclaw.git ~/openclaw-config
cd ~/openclaw-config

cp openclaw.json ~/.openclaw/openclaw.json
cp exec-approvals.json ~/.openclaw/workspace/exec-approvals.json
cp openclaw-gateway.service ~/.config/systemd/user/
```

**Platzhalter anpassen** – `USERNAME` durch den eigenen Benutzernamen ersetzen:

```bash
sed -i 's|USERNAME|DEINUSER|g' ~/.openclaw/openclaw.json
sed -i 's|USERNAME|DEINUSER|g' ~/.config/systemd/user/openclaw-gateway.service
```

### 6. Environment Variables setzen

```bash
cp ~/openclaw-config/.env.example ~/.openclaw/.env
nano ~/.openclaw/.env
```

Folgende Werte eintragen:

| Variable | Beschreibung | Wo erhältlich |
|---|---|---|
| `NVIDIA_API_KEY` | NVIDIA NIM API Key | https://build.nvidia.com/ → API Keys |
| `TELEGRAM_BOT_TOKEN` | Telegram Bot Token | @BotFather → `/newbot` |
| `TELEGRAM_ALLOWED_CHAT_ID` | Eigene Telegram Chat-ID | @userinfobot in Telegram |
| `OPENCLAW_GATEWAY_TOKEN` | Zufälliger Gateway Auth-Token | `openssl rand -hex 16` |

`.env` laden:

```bash
set -a && source ~/.openclaw/.env && set +a
```

### 7. Systemd Service einrichten und starten

```bash
systemctl --user daemon-reload
systemctl --user enable openclaw-gateway
systemctl --user start openclaw-gateway
systemctl --user status openclaw-gateway
```

---

## Service verwalten

| Befehl | Beschreibung |
|---|---|
| `systemctl --user start openclaw-gateway` | Starten |
| `systemctl --user stop openclaw-gateway` | Stoppen |
| `systemctl --user restart openclaw-gateway` | Neu starten (nach Config-Änderungen) |
| `systemctl --user status openclaw-gateway` | Status anzeigen |
| `journalctl --user -u openclaw-gateway -f` | Logs live verfolgen |
| `journalctl --user -u openclaw-gateway -n 50` | Letzte 50 Log-Zeilen |

---

## Dateien in diesem Repository

| Datei | Beschreibung |
|---|---|
| `openclaw.json` | Hauptkonfiguration (Modell, Telegram, Gateway) |
| `exec-approvals.json` | Erlaubte Befehle (Allowlist) |
| `openclaw-gateway.service` | systemd Unit-Datei |
| `.env.example` | Vorlage für Environment Variables – echte Werte lokal in `~/.openclaw/.env` |

---

## Konfigurationshinweise

- **`exec.ask: "off"`** – Befehle aus der Allowlist werden ohne Rückfrage ausgeführt.
- **`gateway.bind: "lan"`** – Gateway ist im lokalen Netzwerk erreichbar (Port 18789).
- **Elevated-Befehle** (systemctl, apt, ip …) erfordern die konfigurierte `TELEGRAM_ALLOWED_CHAT_ID`.
- **`dmPolicy: "pairing"`** – Neue Telegram-Chats müssen zuerst gepairt werden.

---

## Fehlersuche

**Service startet nicht:**
```bash
journalctl --user -u openclaw-gateway --no-pager -n 50
```

**Port bereits belegt:**
```bash
lsof -i :18789
```

**Environment Variables nicht geladen:**
```bash
set -a && source ~/.openclaw/.env && set +a
systemctl --user restart openclaw-gateway
```

**Config-Pfade prüfen:**
```bash
ls -la ~/.openclaw/openclaw.json
ls -la ~/.openclaw/workspace/exec-approvals.json
ls -la ~/.config/systemd/user/openclaw-gateway.service
```

---

## Sicherheit

- `.env` wird nie committet (`.gitignore` vorhanden).
- Dieses Repo enthält **keine echten API-Keys** – alle Secrets nur lokal in `~/.openclaw/.env`.
- `rm *` ist in `exec-approvals.json` explizit verboten.
- Port 18789 hinter Firewall schützen oder nur lokal zugänglich lassen.

---

## Lizenz

MIT
