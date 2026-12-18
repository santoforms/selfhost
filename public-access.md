# Santo Forms: public access

By default the app listens on port 8090 of every address of the server, over plain HTTP, and believes it is at
`http://localhost:8090`. Before others use it, give it its real address. Settings go into `.env` next to `docker-compose.yml` (create it with
`(umask 077 && touch .env)`); after every change run `docker compose up -d --wait`.

## The address: `BASE_URL`

Set it to the address users open, without a trailing slash, before anyone else uses the app. Every emailed link
(sign-in codes, invitations, password resets) is built from it:

```
BASE_URL=https://forms.funky.io
```

Anyone who can open the app can sign up; with HTTPS and an https `BASE_URL`, sign-up also asks an automatic captcha.
To require a proven email address, see [mail.md](mail.md#hardening).

## HTTPS with a reverse proxy

Point the domain's DNS record at the server and open ports 80 and 443. Then put a reverse proxy with TLS in front of
`127.0.0.1:8090` and let the app listen only there, so the proxy is the only way in (ufw / firewalld do not filter
ports Docker publishes):

```
CHECKI_BIND=127.0.0.1:8090
```

 A Caddyfile for [Caddy](https://caddyserver.com), which gets the certificate itself:

```
forms.funky.io {
    reverse_proxy 127.0.0.1:8090
}
```

Then add to `.env` (without it all users share one rate limit):

```
CHECKI_TRUSTED_PROXY_HEADERS=X-Forwarded-For
```

nginx, with a certificate from e.g. certbot:

```nginx
server {
    listen 443 ssl;
    server_name forms.funky.io;
    ssl_certificate     /etc/letsencrypt/live/forms.funky.io/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/forms.funky.io/privkey.pem;
    client_max_body_size 60m;            # uploads up to 50 MB
    location / {
        proxy_pass http://127.0.0.1:8090;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_buffering off;             # live updates (server-sent events)
        proxy_read_timeout 1h;
    }
}
```

with `CHECKI_TRUSTED_PROXY_HEADERS=X-Real-IP` in `.env`. Any other proxy must overwrite one header with the client
address (name it in `CHECKI_TRUSTED_PROXY_HEADERS`) and must not buffer server-sent events. Trust a header only while
the proxy is the only way in: keep `CHECKI_BIND=127.0.0.1:8090`. A proxy in a container cannot reach the host's
`127.0.0.1`; publish the app on an address it can reach (`CHECKI_BIND`, below) and keep that address off the internet.

## A trusted LAN without a proxy

The default already listens everywhere; set the address users open (your server's instead of `192.168.1.20`):

```
BASE_URL=http://192.168.1.20:8090
```

Leave `CHECKI_TRUSTED_PROXY_HEADERS` unset. To listen only on the LAN, add `CHECKI_BIND=192.168.1.20:8090` (ufw /
firewalld do not filter ports Docker publishes). Passwords and form data travel unencrypted: only on a network you
trust, never open to the internet. Anonymous (public) form fills cannot be sent over
plain HTTP — their captcha needs HTTPS or `localhost`; signed-in users fill forms as usual.
