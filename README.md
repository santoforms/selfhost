# Santo Forms

**[Santo Forms](https://santoforms.eu/) is a form builder for forms that must hold up later.** Build a form by hand,
from a PDF or photo with the optional AI builder, or from a [template](https://santoforms.eu/templates/); people fill it
in the browser on any device, and every submission is kept as a final PDF plus its data.

- **Rich forms**: text, numbers, dates, choices, tables of rows, photos and files, handwritten signatures, barcodes and
  QR codes; formulas compute totals as people type, and questions show only when they apply.
- **Your PDFs, fillable**: place fields on an existing PDF and fill it in the browser.
- **Records that hold up**: a submitted form is final and can be sealed with a cryptographic signature; a correction
  is a new, linked submission.
- **Delivery**: each submission can go out by email (with the PDF), by webhook, or to your own S3 bucket or SFTP server.
- **Teams**: share forms with users or groups; roles separate form builders, user admins and people who only fill in.

**This repository runs Santo Forms on your own server with Docker Compose or [Coolify](#coolify)**
(version 0.1.1). No server of your own? Use the hosted app at <https://app.santoforms.eu/>.

You download one file, `docker-compose.yml`: `standard/` is the default; `gvisor/` also sandboxes the document converter
(Gotenberg) with [gVisor](#gvisor); `coolify/` is for [Coolify](#coolify). `checki` is the app's internal name, used by its
service, the `CHECKI_*` settings and the volume `santo-forms_checki_data`.

## Requirements

- A Linux server (amd64 or arm64) with Docker Engine, the Compose plugin and `curl`.
- Run the commands as a user that may run Docker (`docker` group, or prefix `sudo`).

## Start

```sh
mkdir santo-forms && cd santo-forms
curl -fsSLo docker-compose.yml https://raw.githubusercontent.com/santoforms/selfhost/v0.1.1/standard/docker-compose.yml
docker compose up -d --wait
```

The first start generates the app's keys into its data volume. Run every later command in this folder.

## Use it

1. **Open** `http://<server address>:8090` (on the server itself <http://localhost:8090>). The app listens on port 8090
   of every address of the server, over plain HTTP; for a real address with HTTPS, see [public-access.md](public-access.md).
2. **Sign up**: **Create a Free Account**, your email, a password twice, tick **I agree to the Terms**,
   **Create account**. No mail needed; the address is not checked, and anyone who can reach the port can sign up too
   until you harden it ([mail.md → Hardening](mail.md#hardening)).

   ![Signing up](media/sign-up.webp)

3. The app offers an **authenticator app** (a 6-digit code at every login): **Set up now**, or later in
   Settings → Two-step login. Optional, but recommended.

   ![Setting up the authenticator app](media/authenticator.webp)

4. **Create Your First Tenant** (your organisation's space). Then create forms and invite people; without mail, send
   the invitation link yourself from the Invitations page (**Copy link**).

## Next steps

1. **Secure the server's admin account (superuser).** `/_/` is the **superuser area**: the admin UI of the server's
   administrator (PocketBase's), separate from the app at `/`. Until you create the superuser, the server has no
   administrator: nobody can set up mail or repair an account (for example after a lost authenticator app). While
   there is none, every start prints a one-time setup link:

   ```sh
   docker compose logs checki | grep pbinstall
   ```

   Open it with `0.0.0.0` replaced by your server's address (on the server itself: `localhost`) and choose the
   superuser's email and a new password (at least 8 characters) in the form; it signs you in. The link is valid for
   30 minutes: `docker compose restart checki` prints a fresh one (the last line), also when the logs are gone. Later, sign in at `http://<server address>:8090/_/`
   (on the server itself <http://localhost:8090/_/>).

   ![Creating the superuser](media/superuser-login.webp)

   No browser at hand? The command line does the same: replace `admin@funky.io`, then type the new password
   (nothing is shown while you type):

   ```sh
   docker compose exec checki sh -c 'printf "New superuser password: "; stty -echo; IFS= read -r PW; stty echo; echo; ./checki superuser upsert "$1" "$PW" --dir=/app/pb_data' sh admin@funky.io
   ```

   Once a superuser exists, no link is printed. Forgot its password? The command line above with its email sets a new
   one. Forgot the email too? Use a new email: that adds a second superuser; delete the old one in `_superusers`.

2. **Mail** (optional): email sign-in codes, invitation mails, password resets, and sign-up only with a proven
   address: [mail.md](mail.md).
3. **A real address with HTTPS** before others use it: [public-access.md](public-access.md).
4. **Backups**: [Backup and restore](#backup-and-restore).

## Update

The newest version is in the [README on main](https://github.com/santoforms/selfhost) and the [tags](https://github.com/santoforms/selfhost/tags). [Back up](#backup-and-restore) first;
migrations run at start. Replace `X.Y.Z` (and `standard` by `gvisor` if you use it):

```sh
curl -fsSLo docker-compose.yml https://raw.githubusercontent.com/santoforms/selfhost/vX.Y.Z/standard/docker-compose.yml
docker compose pull && docker compose up -d --wait
```
The file pins the version's image; Renovate / Dependabot can update that line for you. [Coolify](#coolify): see there.

## Backup and restore

All data is in the volume `santo-forms_checki_data`, the generated keys included: whoever has a backup can read the
stored secrets in it. PocketBase's own backups (superuser area → Settings → Backups, S3 included) contain the keys too.
To keep the keys out of the backups, set them yourself ([secrets.md](secrets.md)). Back up;
the app stops for a moment:

```sh
docker compose stop checki
docker run --rm -v santo-forms_checki_data:/data:ro -v "$PWD":/backup -e OWNER="$(id -u):$(id -g)" alpine:3.24 \
  sh -c 'f=/backup/santo-forms-$(date +%Y%m%d-%H%M).tar.gz && umask 077 && tar czf "$f" -C /data . && chown "$OWNER" "$f"'
docker compose start checki
```

Move the archive (and `.env`, if you made one) off the server. Restore, replacing the current data:

```sh
docker compose stop checki
docker run --rm -v santo-forms_checki_data:/data -v "$PWD":/backup alpine:3.24 \
  sh -c 'find /data -mindepth 1 -delete && tar xzf /backup/santo-forms-YYYYMMDD-HHMM.tar.gz -C /data'
docker compose start checki
```

New server: download `docker-compose.yml` as in Start, copy the archive (and `.env`) next to it, run `docker compose create`,
the restore's `docker run` line, `docker compose up -d --wait`.

## gVisor

[Install gVisor](https://gvisor.dev/docs/user_guide/install/) and register `runsc` with Docker. Then switch; the data stays:

```sh
curl -fsSLo docker-compose.yml https://raw.githubusercontent.com/santoforms/selfhost/v0.1.1/gvisor/docker-compose.yml
docker compose up -d --wait
```

## Coolify

[Coolify](https://coolify.io) v4 runs [`coolify/docker-compose.yml`](https://raw.githubusercontent.com/santoforms/selfhost/v0.1.1/coolify/docker-compose.yml): no published port (Coolify's
proxy adds HTTPS), `BASE_URL` from the domain, the keys generated into the volume.

1. New resource → Docker Compose Empty: paste that file, save.
2. Service `checki` → Settings: its domain, e.g. `https://forms.funky.io` (no port). Deploy.
3. Open your domain and [use it](#use-it) from step 2. Then the [Next steps](#next-steps): the superuser's setup link is in
   the `checki` container's logs in Coolify; open it with `http://0.0.0.0:8090` replaced by your domain. Or, in the
   Terminal of the `checki` container, the command-line line without `docker compose exec checki`.

Back up the volume `<uuid>_checki-data` with Coolify's storage backup, "stop during backup" on. Update: paste the next version's file,
Deploy. gVisor: `CHECKI_GOTENBERG_RUNTIME=runsc` in Environment Variables. Coolify also connects Gotenberg to its own
network and passes it all the resource's variables: there Gotenberg can reach the internet and sees API keys set as
variables.

## Settings

Settings go into a file `.env` next to `docker-compose.yml`; [`standard/.env.example`](standard/.env.example) explains every one
(`curl -fsSLO https://raw.githubusercontent.com/santoforms/selfhost/v0.1.1/standard/.env.example`). After a change, run `docker compose up -d --wait`. If the
app does not become healthy, `docker compose logs checki` says why. More: [public-access.md](public-access.md) (address,
HTTPS, LAN), [mail.md](mail.md), [secrets.md](secrets.md). Every version is also an archive:
[`v0.1.1`](https://github.com/santoforms/selfhost/archive/refs/tags/v0.1.1.tar.gz).

All rights reserved: see [LICENSE](LICENSE) and [TERMS.md](TERMS.md); the terms on [santoforms.eu](https://santoforms.eu/terms/app/#self-hosted) apply.
