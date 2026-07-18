# FlareSolverr Configuration for Jackett

This document describes how to configure FlareSolverr as a proxy for Cloudflare-protected indexers in Jackett.

## Overview

FlareSolverr is a proxy server that solves Cloudflare and other anti-bot challenges, providing Jackett with the necessary cookies to access protected sites.

## Prerequisites

- Jackett installed and running
- Docker installed (for FlareSolverr)

## Installation

### 1. Install FlareSolverr via Docker

```bash
docker run -d \
  --name flaresolverr \
  -p 8191:8191 \
  -e LOG_LEVEL=info \
  --restart unless-stopped \
  ghcr.io/flaresolverr/flaresolverr:latest
```

### 2. Verify FlareSolverr is Running

```bash
docker ps --filter "name=flaresolverr"
```

Expected output shows the container running on port 8191:
```
CONTAINER ID   IMAGE                                      PORTS                    NAMES
3acdcb8cc9c8   ghcr.io/flaresolverr/flaresolverr:latest   0.0.0.0:8191->8191/tcp   flaresolverr
```

You can also check the health endpoint:
```bash
curl http://localhost:8191
```

Expected response:
```json
{"msg": "FlareSolverr is ready!", "version": "3.3.6", ...}
```

## Configuration

### Option 1: Via Jackett Web UI

1. Open Jackett at `http://localhost:9117`
2. Click the wrench icon (⚙️) to open settings
3. Set **FlareSolverr API URL** to: `http://localhost:8191`
4. Keep **FlareSolverr Max Timeout** at default (55000ms)
5. Click **Apply server settings**

### Option 2: Via Configuration File

Edit the Jackett server configuration file directly:

**macOS:**
```bash
# Location
~/Library/Application Support/Jackett/ServerConfig.json

# Update FlareSolverr URL
jq '.FlareSolverrUrl = "http://localhost:8191"' \
  "$HOME/Library/Application Support/Jackett/ServerConfig.json" > /tmp/ServerConfig.json && \
  mv /tmp/ServerConfig.json "$HOME/Library/Application Support/Jackett/ServerConfig.json"
```

**Linux:**
```bash
# Location
~/.config/Jackett/ServerConfig.json
```

**Windows:**
```
%APPDATA%\Jackett\ServerConfig.json
```

After editing, restart Jackett:
```bash
# macOS/Linux
pkill -f jackett && /path/to/jackett --NoRestart &

# Or via Docker
docker restart jackett
```

## Testing

### Test via API

```bash
# Replace YOUR_API_KEY with your Jackett API key
curl "http://localhost:9117/api/v2.0/indexers/eztv/results/torznab/api?apikey=YOUR_API_KEY&t=search&q=test"
```

A successful response returns XML with search results.

### Test via Web UI

1. Open Jackett at `http://localhost:9117`
2. Add a Cloudflare-protected indexer (e.g., EZTV, 1337x)
3. Click **Test** on the indexer card

### Check Logs

```bash
# macOS
tail -f "$HOME/Library/Application Support/Jackett/log.txt" | grep -i flare

# Linux
tail -f ~/.config/Jackett/Logs/log.txt | grep -i flare
```

## Indexers Requiring FlareSolverr

Common public indexers that may require FlareSolverr:

- 1337x
- EZTV
- KickassTorrents
- TorrentLeech
- ExtraTorrent
- And many others...

## Troubleshooting

### Error: "Challenge detected but FlareSolverr is not configured"

**Cause:** FlareSolverr URL not set in Jackett settings.

**Solution:** Configure the FlareSolverr URL as described above.

### Error: "Connection refused (localhost:8191)"

**Cause:** FlareSolverr is not running.

**Solution:**
```bash
# Check if container exists
docker ps -a --filter "name=flaresolverr"

# Start if stopped
docker start flaresolverr

# Or create new container if it doesn't exist
docker run -d --name flaresolverr -p 8191:8191 ghcr.io/flaresolverr/flaresolverr:latest
```

### Error: "The cookies provided by FlareSolverr are not valid"

**Cause:** FlareSolverr successfully solved the challenge, but the site rejected the cookies. This is typically a site-specific issue.

**Possible solutions:**
1. Try a different indexer — some sites have additional protections
2. Update FlareSolverr to the latest version:
   ```bash
   docker pull ghcr.io/flaresolverr/flaresolverr:latest
   docker stop flaresolverr && docker rm flaresolverr
   docker run -d --name flaresolverr -p 8191:8191 ghcr.io/flaresolverr/flaresolverr:latest
   ```
3. Increase the timeout in Jackett settings
4. Check if the indexer site is experiencing issues

### Error: "FlareSolverr challenge timeout"

**Cause:** The challenge took too long to solve.

**Solution:** Increase **FlareSolverr Max Timeout** in Jackett settings (default: 55000ms).

## Configuration Reference

| Setting | Default | Description |
|---------|---------|-------------|
| FlareSolverrUrl | (empty) | URL of FlareSolverr API (e.g., `http://localhost:8191`) |
| FlareSolverrMaxTimeout | 55000 | Maximum time in ms to wait for challenge solution |

## Verified Working (as of 2026-07-18)

| Indexer | Status | Notes |
|---------|--------|-------|
| EZTV | ✅ Working | TV shows indexer |
| 1337x | ⚠️ Partial | May return invalid cookies |

## Additional Resources

- [FlareSolverr GitHub](https://github.com/FlareSolverr/FlareSolverr)
- [Jackett GitHub](https://github.com/Jackett/Jackett)
- [Jackett Wiki](https://github.com/Jackett/Jackett/wiki)
