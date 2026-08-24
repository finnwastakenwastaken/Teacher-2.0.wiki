# Manual installation

You only need this if `./install.sh` fails partway and you want to finish the
job yourself. The installer performs exactly these steps, in this order.

Start from [[Installation]] if you have not already cloned the code into
`/opt/teacher`.

---

## Install Docker

```bash
apt install -y ca-certificates curl git ufw openssl
```

```bash
install -m 0755 -d /etc/apt/keyrings && curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc && chmod a+r /etc/apt/keyrings/docker.asc
```

```bash
printf 'Types: deb\nURIs: https://download.docker.com/linux/debian\nSuites: trixie\nComponents: stable\nSigned-By: /etc/apt/keyrings/docker.asc\n' > /etc/apt/sources.list.d/docker.sources
```

```bash
apt update && apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

---

## Create the settings file

```bash
cp .env.example .env && chmod 600 .env
```

Open `.env` in an editor (`nano .env`) and set four things:

| Setting | Value |
|---|---|
| `APP_KEY` | the output of the command below, including the `base64:` prefix |
| `DB_PASSWORD` | the output of `openssl rand -hex 24` |
| `APP_URL` | `https://lesmateriaal.yourdomain.com` |
| `CLOUDFLARE_TUNNEL_TOKEN` | the token from Cloudflare |

```bash
docker compose run --rm app php artisan key:generate --show
```

Leave `ADMIN_EMAIL` and `ADMIN_PASSWORD` **empty** — you will claim the account
in the browser. Setting only one of them stops the site from starting at all.

Set `ADMIN_SETUP_TOKEN` to the output of `openssl rand -hex 16` so the claim
screen requires a code.

Leave everything else as it is. In particular `FILESYSTEM_DISK=local` and
`MEDIA_X_ACCEL=true` must stay as they are; changing them breaks the file
protection and the video serving respectively. See [[Server Security]] for why.

---

## Start it

```bash
docker compose --profile tunnel up -d --build
```

The first build takes several minutes. Watch it with:

```bash
docker compose logs -f app
```

Wait for `[entrypoint] Ready.`, then press `Ctrl+C` to stop watching.

---

## Close the firewall

```bash
ufw allow OpenSSH && ufw deny 80/tcp && ufw deny 443/tcp && ufw --force enable
```

**Always allow SSH before enabling the firewall**, or you will lock yourself
out of the machine.

---

Now go back to [[Installation]] section 7 and claim the admin account.
