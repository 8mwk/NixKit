# NixKit

A Blueprint extension for the Pterodactyl panel: easy server creation for approved users, plus Lavalink addresses.

> Untested. Try it on a test panel and back up first.

## Features

- Create servers from allowed nests, within RAM, disk and CPU limits
- Resize and delete servers made with NixKit 1.1.0
- Default and per-user limits
- Node RAM and disk capacity check
- Lavalink status, player count, and Shoukaku and Riffy configs
- Discord webhook logs for create, resize, delete and failed creation

## Requirements

- Pterodactyl panel with [Blueprint](https://blueprint.zip/guides/admin/install)
- A node with free allocations
- Lavalink v4 (only for the Lavalink features)

## Install

Replace `YOUR_USERNAME` with your GitHub username.

```bash
cd /var/www/pterodactyl
wget -O nixkit.blueprint https://github.com/YOUR_USERNAME/nixkit/raw/main/nixkit.blueprint
blueprint -install nixkit
```

Run the same commands to update.

## Setup

Open `https://YOUR_PANEL/extensions/nixkit/admin` as an admin.

| Setting | Format |
|---|---|
| Users | `email` or `email\|ram\|disk\|cpu\|servers` (MB, MB, %, count) |
| Lavalink | `name\|domain\|port\|password\|ssl` (or `plain`) |
| Webhook | `https://discord.com/api/webhooks/...` |

Also choose the allowed nests, node and default limits. Users need an existing panel account. Never commit real passwords or webhook URLs.

## Limitations

- NixKit does not create DNS or Cloudflare Tunnel records
- CPU capacity is not checked
- Eggs that need a value with no default (such as a bot token) may fail
- A node with `-1` overallocation has no capacity limit

## Uninstall

```bash
cd /var/www/pterodactyl
blueprint -remove nixkit
```
