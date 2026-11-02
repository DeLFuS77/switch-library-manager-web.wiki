After every synchronization the app can tell you about new updates and DLC of your games. Set the channels in
**Settings > Notifications**: each one is a row that opens, says where it sends and shows **On** once it is saved.
Use as many as you like; only new items are reported. The setup wizard sets one of them. The Telegram bot can also
answer questions about your library: see [Telegram bot](Telegram-bot).

| Channel | What to write |
|---|---|
| Discord | The URL of a webhook of the channel (Channel settings > Integrations > Webhooks) |
| Telegram | The token of a bot made with @BotFather and the ID of the chat |
| ntfy | The address of the topic, as in the app of ntfy (`https://ntfy.sh/my-topic` or a server of your own), and an access token if the topic is protected |
| Gotify | The address of the server and the token of an application (Apps > Create Application) |
| Pushover | Your user key and the token of an application (Create an Application, on pushover.net) |
| Email | The SMTP server, its port and its security (STARTTLS on 587, SSL/TLS on 465, or none for a server of your network that takes mail without a password), the user and the password (with Gmail or Outlook, an app password) and the addresses it goes to |
| Other webhook | Any address that takes a JSON message `{"title", "message", "items"}`: Home Assistant, n8n... |

Tokens and passwords are not shown again: the page shows `********`, and a password or a token written in an
address (`https://user:password@...`, `?token=...`) is hidden the same way. **Send a test notification** says how
each channel went: green when every one got it, orange with the reason of each one that failed, red when none did.

What is told, each with its switch:

- New updates and DLC of your games
- Your wishlist: a wished game that comes out, or gets new DLC
- **New cheats for my games**: the [cheats](Cheats) database gets cheats for the version of a game you have, or a game
  you updated has cheats for its new version. The first time, the games that have cheats already are only recorded,
  so you are not sent hundreds of them at once
- New games and DLC that appear in your folders

## API

The JSON API lists the library and its statistics and downloads files. It is described in
[OpenAPI](https://github.com/DeLFuS77/switch-library-manager-web/blob/master/resources/static/openapi.json) format, also served by the app at `/api/openapi.json`.

| Endpoint | Description |
|---|---|
| `GET /api/titles` | Games in the library with their updates and DLC |
| `GET /api/statistics` | The numbers of the Statistics page |
| `GET /api/titles/{titleId}/archive.zip` | All files of a game as one ZIP |
| `GET /api/titles/{titleId}/cheats.zip`, `GET /api/cheats.zip` | The cheats of a game, or of the library, for the SD card (see [Cheats](Cheats)) |
| `GET /export/library.csv`, `/export/library.json` | Library export |
| `GET /sync`, `POST /sync` | Synchronization status, start a synchronization |
| `GET /api/tasks`, `GET /api/tasks/events` | Running and recent tasks, and their live updates |
| `GET /api/keys`, `POST /api/keys`, `DELETE /api/keys/{id}` | Your API keys: list them, make one, revoke one |
| `GET /healthz` | Health check, without login |

When a login is required, API clients sign in with an **API key**. Make one in **My account > API keys > Make a
key**: give it a name (where it is used, e.g. "Home Assistant") and a permission, **Read only** (looks and downloads,
enough for Home Assistant) or the role of your account. The key is shown once, when it is made: copy it then, as only
a hash of it is kept. It never does more than its user does at the time, and the list shows when each key was last
used. If a key is lost, revoke it and make another; your password does not change. Administrators see and revoke the
keys of every user in **Users**.

Send the key in the `Authorization` header of every request:

```bash
curl -H "Authorization: Bearer slm_..." http://192.168.1.10:3000/api/statistics
```

Example Home Assistant sensor, with the key in `secrets.yaml` as `switch_library_key: "Bearer slm_..."`:

```yaml
rest:
  - resource: http://192.168.1.10:3000/api/statistics
    headers:
      Authorization: !secret switch_library_key
    scan_interval: 3600
    sensor:
      - name: Switch games
        value_template: "{{ value_json.games }}"
      - name: Switch games with a missing update
        value_template: "{{ value_json.gamesWithUpdate }}"
      - name: Switch missing DLC
        value_template: "{{ value_json.missingDlc }}"
```

**From a user name and password to a key:** make a read-only key with the user Home Assistant signs in with, put
`switch_library_key: "Bearer <the key>"` in `secrets.yaml`, replace `username` and `password` in the sensor with the
`headers` above, and reload the REST entities (or restart Home Assistant). Then take the password out of
`secrets.yaml`. HTTP basic authentication still works, so nothing breaks while you change it.

A wrong key counts as a failed sign-in, like a wrong password. The user of `SLM_AUTH_USERNAME` keeps no keys: create a
user in **Users** for them.
