# Santo Forms: secrets

The app needs three keys: `CHECKI_SECRET_KEY` (encrypts stored export credentials and authenticator-app secrets),
`CHECKI_SIGNING_PASSPHRASE` (encrypts the signing keys) and `CHECKI_ALTCHA_HMAC_KEY` (signs the captcha). They come
from ONE of two places, never both; the app decides at start.

| | Where the keys are | Backups |
|---|---|---|
| **File** (default) | Generated on the first start, on an empty volume, into `secrets.env` in the data volume | contain the keys |
| **Environment** | All three in `.env` | do not; keep `.env` apart from them |

In file mode, every backup of the volume AND every backup PocketBase makes (superuser area → Settings → Backups,
S3 uploads included) holds `secrets.env`: whoever has the backup can read the export credentials, signing keys and
authenticator-app secrets stored in it. For keys kept apart from the backups, use the environment.

Set all three or none. `CHECKI_SECRET_KEY` must be base64 of at least 32 bytes, the other two at least 32 characters;
`openssl rand -base64 32` fits all three. The app refuses to start, and `docker compose logs checki` says why, when:

- only one or two are set, or one is empty (`NAME=` counts as set), or one is too short;
- they are in `.env` AND the volume has a `secrets.env`;
- the volume holds data but has no `secrets.env` and none are set (e.g. a backup restored without it);
- `secrets.env` is damaged or not readable by the app.

`CHECKI_SECRET_KEY` and `CHECKI_SIGNING_PASSPHRASE` must never change: with new ones, stored export credentials,
authenticator apps and signing keys can no longer be read. `CHECKI_ALTCHA_HMAC_KEY` may change.

## Environment from the start

Before the first `docker compose up`:

```sh
(umask 077 && cat >> .env) <<EOF
CHECKI_SECRET_KEY=$(openssl rand -base64 32)
CHECKI_SIGNING_PASSPHRASE=$(openssl rand -base64 32)
CHECKI_ALTCHA_HMAC_KEY=$(openssl rand -base64 32)
EOF
```

## From the file to the environment

Copy the three lines from the volume into `.env`, delete the file, start again:

```sh
docker compose exec -T checki grep -v -e '^#' -e '^$' -e VERSION /app/pb_data/secrets.env | (umask 077 && cat >> .env)
chmod 600 .env
docker compose exec checki rm /app/pb_data/secrets.env
docker compose up -d --wait
```

Older backups still contain the file: restoring one means deleting `secrets.env` again (its values must match `.env`).
The empty `.secrets.env.lock` next to it is file mode's start lock; it holds no key and may stay.

## From the environment to the file

Not needed in normal use. Write `secrets.env` into the volume with the first line `CHECKI_SECRETS_FILE_VERSION=1` and
all three values (owned by the app's user, mode 600), remove them from `.env`, start again. A key left out is generated
new.
