# Santo Forms: mail

Santo Forms works without mail. With an SMTP server it also:

- sends a sign-in code by email as a second login step (next to the authenticator app);
- mails invitations, reminders and security alerts, and runs export actions of the kind "email";
- lets people reset a forgotten password;
- can require a proven email address at sign-up ([Hardening](#hardening)).

You need an SMTP server that may send for an address of your domain: your mail provider's, your own, or a
transactional mail service. Set [`BASE_URL`](public-access.md#the-address-base_url) first: emailed links are built from it.

1. In the superuser area `<BASE_URL>/_/` (the server administrator's admin UI, see the README's "Next steps"), open
   **Settings → Mail settings**.
2. Change **Sender address** to that address of your domain (the name is already Santo Forms).
3. Turn on **Use SMTP mail server**. Enter host, port, username, password.
4. **Save changes**, then **Send test email**.

![Settings → Mail settings, Save changes, Send test email](media/mail-settings.webp)

Removing the SMTP server turns the email code off again (users then log in with password and, if set up, the
authenticator app).

## Hardening

By default anyone who can open the app can sign up (with HTTPS and `BASE_URL` set to the https address, sign-up also
asks an automatic captcha; on plain http only a rate limit applies), and the email address is not checked: it counts as proven only after a password reset by mail. With mail working, require a proven address at
sign-up: a new account then confirms its address with a mailed code. In `.env`:

```
CHECKI_SIGNUP_EMAIL_VERIFICATION=required
```

Then `docker compose up -d --wait`. Switch back any time with `off` (or by removing the line).
