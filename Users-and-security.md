Without users, anyone on your local network who can open the app has full access, and every page shows a reminder.
Requests from outside the local network (the internet, also through a reverse proxy) are refused until an
administrator exists, so an app published by mistake is not open to everyone. Open **Users** and create an
administrator to require a login; you are logged in as that administrator right away. Then add more users with one of four roles:

| Role | Can |
|---|---|
| Administrator | Everything, also deleting files, organizing them, the settings, the users and the backups |
| Editor | What a player does, and also uploads, synchronizes, checks and compresses games, and keeps favorites, the wishlist and collections; deletes nothing and changes no settings |
| Player | Looks at the library and downloads games, updates, DLC and cheats |
| Guest | Looks at the library, without downloading anything |

- Passwords are stored as bcrypt hashes in `users.json` in the data folder. Every user can change their own password
  in **My account**; a new password ends the other sessions of that user. A password needs at least 10 characters and
  cannot be a very common one or the user name.
- **API keys** let Home Assistant and scripts sign in without a password (see [Notifications and API](Notifications-and-API)).
  Each user makes and revokes their own in **My account**; only an Argon2id hash of each key is kept in `users.json`,
  so backups hold no key that works. A key does at most what its user does at the time, the keys of a deleted user go
  with them, a key cannot make other keys, and a wrong key counts as a failed login of its address.
- Logins last 30 days; **Log out** ends the session for good, also on a copied cookie.
- **Protection against brute force and bots** (a botnet trying lists of user names and passwords): after a few failed
  logins each attempt is slowed down a little, and after 10 the address **and** the account are blocked, so guessing
  one account from many addresses, or many accounts from one address, are both stopped. The block grows with each
  further failure (up to a day for an address, an hour for an account), and a flood from many addresses at once slows
  every attempt. Behind a reverse proxy the real client address is used, not the proxy's, and forged forwarded
  addresses from outside the local network are ignored.
- An administrator can also be set with the environment variables `SLM_AUTH_USERNAME` and `SLM_AUTH_PASSWORD`, which
  is useful when a password was forgotten. A weak `SLM_AUTH_PASSWORD` (shorter than 10
  characters or very common) still works, so nobody is locked out, but the log and the pages of the administrators ask
  to change it.

- If another service already protects the app (a reverse proxy with its own login, a VPN) and you want no users, set
  `SLM_ALLOW_REMOTE_WITHOUT_LOGIN=true` so it also answers outside the local network.
- Without login the app answers only to addresses (`192.168.1.2:3030`), names without a domain (`tower:3030`) and
  names of the local network (`.local`, `.lan`, `.home.arpa`, `.internal`, `.ts.net`…), so a web site cannot point
  a name of its own at the app and use it (DNS rebinding). To open it by another name, list it in
  `SLM_ALLOWED_HOSTS` (names separated by commas, `.example.com` for every name under a domain).

### The setup code of the first administrator

Being on the local network is not enough to create the first administrator. Behind Docker Desktop, Podman without root or a tunnel (Cloudflare, Tailscale Funnel…), a visitor from the internet can arrive with a private address, or with the one of the server itself. So, while there are no users, the app writes a **setup code** in its log every time it starts:

```
======================================================================
SETUP CODE  7KQ4-M2XD-9HPA
There is no administrator yet. This code is asked when the first one
is created, in Users or in the setup wizard. It works once, and it
changes every time the app starts.
======================================================================
```

Write it in **Users** or in the last steps of the setup wizard, with the user name and password of the administrator. Small letters, spaces and dashes are fine.

| Where | The log |
|---|---|
| Unraid | **Docker** tab, click the icon of the app, **Logs** |
| Synology | Container Manager, Container, the app, Details, Log |
| Portainer | Containers, the app, Logs |
| Docker | `docker logs switch-library-manager-web` |
| Windows and macOS | The window of the program, which opens with it |

- The code works once: after the first administrator exists it is never asked again. It changes every time the app starts, and when someone opens Users or the wizard it is written again, so it is always among the last lines of the log.
- It is never shown in the app, in the API or in the activity log.
- After 10 wrong codes it is blocked for everyone for 15 minutes, and longer if the wrong codes go on (up to an hour). Starting the app again gives a new code and ends the block.
- A backup with users, restored while there are none, also asks for the code (the copies the app makes itself do not: they only hold the accounts this app already had).
- Installations that already have users do not change. With `SLM_AUTH_USERNAME` and `SLM_AUTH_PASSWORD` there is no code: that administrator comes from the settings of the container.

Use HTTPS (for example behind a reverse proxy) when the app can be reached from outside your network: the app then
marks its cookies as secure and tells the browser to keep using HTTPS.

**Behind Cloudflare.** With a Cloudflare Tunnel (`cloudflared` on your network) nothing needs to be set: the app reads
the visitor's address from Cloudflare's `CF-Connecting-IP` header, so the login protection blocks the attacker and not
Cloudflare. If Cloudflare connects to the app directly (a proxied DNS record pointing at your public address), set
`SLM_TRUSTED_PROXIES=cloudflare` so its headers are believed only from [Cloudflare's addresses](https://www.cloudflare.com/ips/).
`SLM_TRUSTED_PROXIES` also takes other proxy addresses or ranges, separated by commas. Cloudflare's own protections
(for example a WAF rate limiting rule on `/login.html`, or Cloudflare Access) can be added on top.

### Signing in through Authelia, Authentik or Cloudflare Access

If a sign-in portal already protects the app, the people it lets in can open the app as their user, without its
password. Turn it on in **Settings › Sign-in portal**, or with environment variables; a variable wins over its option,
which Settings then shows locked. Passwords, basic authentication and API keys keep working. While the app has no
user the portal does nothing: the first administrator still needs the setup code of the log.

**Who is who.** Each person is matched with a user of the app by the name the portal sends or by the email set for
the user in **Users › Edit** (*Email for the sign-in portal*); you can also match by name only, or by email only, the
strictest. Cloudflare Access sends an email only, so it always matches by email. A person without a user gets the
login page, which says who the portal named; the app can instead make them a user, as a guest or a player, never an
administrator nor an editor, and without a password. The members of a group of the portal, such as `slm-admins`, can
be administrators while they are in it (only with the groups header).

**The header of a proxy (Authelia, Authentik).** With the forward auth of nginx, Traefik or Caddy, the portal names
the person in a header: `Remote-User`, `Remote-Email` and `Remote-Groups` for Authelia, `X-authentik-username`,
`X-authentik-email` and `X-authentik-groups` for Authentik. Anybody can write a header, so the app believes it only
when the request comes from an address of `SLM_TRUSTED_PROXIES`, and never from an address of Cloudflare, through
which anybody can send anything. With `SLM_TRUSTED_PROXIES` empty, no header is believed. From any other address the
header is ignored, the person gets the login page, and Activity notes it once an hour.

The proxy must replace these headers on every request, as the forward auth of Authelia and Authentik does. A tunnel
that only passes requests on, like cloudflared, does not: behind a Cloudflare Tunnel, use Cloudflare Access.

**Cloudflare Access.** Cloudflare signs every request it lets through and adds the token in `Cf-Access-Jwt-Assertion`.
The app checks its signature with the public keys of your team (downloaded over https from
`https://<team>.cloudflareaccess.com/cdn-cgi/access/certs` and kept for six hours), and that it is for your
application (the AUD tag), from your team and not expired. Set the team (`myteam` for `myteam.cloudflareaccess.com`)
and the AUD tag, which is in **Zero Trust › Access › Applications ›** your application **› Overview**.

**Log out.** Signed in by the portal, Log out goes to its exit: the address you set (Authelia:
`https://auth.example.com/logout`; Authentik: `/outpost.goauthentik.io/sign_out`), or the logout page of Cloudflare
Access. Without one, the app says that the portal keeps the session.

**Activity** notes each sign-in through the proxy or with Cloudflare Access (once a day per person and address), the
users the portal makes, a person without a user, a header from an address that is not trusted and a token that is
not valid. Settings shows the last sign-in and the last problem.

| Variable | Meaning |
|---|---|
| `SLM_AUTH_PROXY_HEADER` | The header of the user name; set, the header is believed |
| `SLM_AUTH_PROXY_EMAIL_HEADER`, `SLM_AUTH_PROXY_GROUPS_HEADER` | The headers of the email and the groups (`Remote-Email`, `Remote-Groups`) |
| `SLM_CF_ACCESS_TEAM`, `SLM_CF_ACCESS_AUD` | The team of Cloudflare Zero Trust and the AUD tag of the application; set, Cloudflare Access is believed |
| `SLM_AUTH_PROXY_MATCH` | `name` or `email` to match people only by name or only by email; empty, by either |
| `SLM_AUTH_PROXY_NEW_USERS` | `guest` or `player` to make a user for a person without one; empty, none is made |
| `SLM_AUTH_PROXY_ADMIN_GROUP` | The group of the portal whose members are administrators |
| `SLM_AUTH_PROXY_LOGOUT_URL` | Where Log out sends the people signed in by the portal |

### Signing in with OpenID Connect (PocketID, Authentik, Keycloak)

With a provider of OpenID Connect, the login page shows a button, such as **Log in with PocketID**, above the form with
the password. The person signs in at the provider and comes back with the usual session of the app (30 days, as with a
password): unlike the header of a proxy, the provider is asked only at sign-in. Turn it on in **Settings › Sign-in
portal › Sign in with OpenID Connect**, or with environment variables; a variable wins over its option, which Settings
then shows locked. Passwords, basic authentication and API keys keep working. While the app has no user the button
does nothing: the first administrator still needs the setup code of the log.

**Setting it up.** In the provider, make a client for the app, with the redirect address of the app:
`https://switch.example.com/login/oidc/callback`, the address you open the app with followed by
`/login/oidc/callback`. Settings shows it with a **Copy** button. Then give the app:

- the address of the provider (the issuer): PocketID `https://id.example.com`, Authentik
  `https://auth.example.com/application/o/<slug>/` (with the slash at the end), Keycloak
  `https://kc.example.com/realms/<realm>`. When it is wrong, Settings says so under the field as it saves, and when the
  provider calls itself by another address, it tells which one;
- the client ID and the client secret. The secret is never shown again once saved; leave the field empty to keep it,
  and empty the client ID to remove both. A public client has no secret;
- the name on the button (**Log in with SSO** when empty) and the scopes (`openid profile email groups` when empty;
  `openid` is always asked for).

**PocketID**: add an OIDC client with the redirect address in **Callback URLs**. **Authentik**: an application with an
**OAuth2/OpenID Provider**, client type Confidential, with the redirect address in **Redirect URIs**. **Keycloak**: an
OpenID Connect client with **Client authentication** on and the redirect address in **Valid redirect URIs**; for the
administrators group, a **Group Membership** mapper with the claim name `groups` and **Full group path** off.

**What the app checks.** The provider is read over https only, also when it redirects, and so are all the addresses
it gives. Each sign-in carries a `state` kept in a signed cookie of the browser for ten minutes, a `nonce` and a PKCE
secret; the ID token must be signed with the keys of the provider, for this client (audience), from this issuer, not
expired and with the nonce of the sign-in. A sign-in that fails goes back to the login page, which says so, and
**Activity** notes it once an hour by address; after ten failures from one address the app stops asking the provider
for a while, without keeping that address out of the password.

**Who is who.** As with the sign-in portal: by the name the provider sends (`preferred_username`) or by the email set
for the user in **Users › Edit**, or only one of them. An email the provider does not say it verified
(`email_verified: true`) is not used, so nobody can give the provider the email of another person and come in as
them; Authentik marks the emails as not verified by default since 2025.10, and people are then matched by name. The
first sign-in links the user with the account of the provider (its `sub`): from then on only that account signs in as
the user, whatever name it takes at the provider, and another account that takes the name or the email is not them.
Setting another email for the user in **Users › Edit** links it again at the next sign-in. Until the first sign-in,
an account that takes the name of a user can claim it: with a provider where people choose their own name, match by
email only, or let them sign in once while you watch. The user of `SLM_AUTH_USERNAME` signs in with its password
only, as it has nowhere to keep the link. A person without a
user gets the login page, which says who the provider named; the app can instead make them a user, as a guest or a
player, never an administrator nor an editor, and without a password. The members of the administrators group come in
as administrators (from the `groups` claim), while that group is the one set in Settings; changing the group in
Settings takes it away from the sessions opened with the other one.

**Log out.** Log out ends the session of the app and, when the provider has a page to end its own
(`end_session_endpoint`), opens it, with the ID token of the sign-in so the provider knows whose session it is.

| Variable | Meaning |
|---|---|
| `SLM_OIDC_ISSUER` | The address of the provider (issuer); set, the button is on |
| `SLM_OIDC_CLIENT_ID`, `SLM_OIDC_CLIENT_SECRET` | The client of the app in the provider |
| `SLM_OIDC_BUTTON` | The name on the button |
| `SLM_OIDC_SCOPES` | The scopes asked for |

`SLM_AUTH_PROXY_MATCH`, `SLM_AUTH_PROXY_NEW_USERS` and `SLM_AUTH_PROXY_ADMIN_GROUP` of the sign-in portal apply too.

**Verifying the downloads.** Every program of a release and every Docker image comes with a signed provenance
(Sigstore, through GitHub) that proves it was built by this repository's workflows from the tagged source, and the
images carry the list of what is in them (SBOM). With the [GitHub CLI](https://cli.github.com/):

```bash
gh attestation verify switch-library-manager-web-<version>-windows-x64.zip -R DeLFuS77/switch-library-manager-web
gh attestation verify oci://docker.io/delfus77/switch-library-manager-web:latest -R DeLFuS77/switch-library-manager-web
```

`SHA256SUMS.txt` in each release has the checksums of the files.

To report a security problem privately, see [SECURITY.md](https://github.com/DeLFuS77/switch-library-manager-web/blob/master/SECURITY.md).

To report bugs, ask for features or contribute code, see [CONTRIBUTING.md](https://github.com/DeLFuS77/switch-library-manager-web/blob/master/CONTRIBUTING.md).

Other protections: other web sites cannot send actions to the app (CSRF), pages cannot be shown inside other sites,
only the app's own scripts run, request sizes and slow connections are limited, covers are only downloaded from the
internet (never from addresses of your network) and the settings, users and session files are readable only by the
app.
