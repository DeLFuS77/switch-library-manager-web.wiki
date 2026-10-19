![The Series page](https://raw.githubusercontent.com/wiki/DeLFuS77/switch-library-manager-web/images/sagas.png)

Optional: the game pages can show how long each game takes to beat (quick, story and 100%), the library can be
sorted by it and Statistics adds up the hours of your games. The times come from [IGDB](https://www.igdb.com), free
for non-commercial use, through your own Twitch application:

1. Have a Twitch account with two-step verification enabled.
2. In [dev.twitch.tv/console](https://dev.twitch.tv/console), **Register Your Application**: any name,
   OAuth Redirect URL `http://localhost`, category *Application Integration*, client type **Confidential**.
3. Copy its **Client ID**, create a **Client Secret**, and paste both in **Settings > General > Times to beat**
   (or set `SLM_IGDB_CLIENT_ID` and `SLM_IGDB_CLIENT_SECRET`).

After the next scan, the games are looked up in the background, a few a second as IGDB asks, and the times are kept
in `timetobeat.json` in the data folder, so each game is looked up once (again after some months). The secret stays
on the server and is never shown again. Games that nobody reported on IGDB have no time.

The same keys give the **Sagas** the series of your games from IGDB, its *collections*, kept in `igdbseries.json`.

## Sagas

The Sagas page and each game page show the series of your games, "4 of 6", with the games you are missing. The
series come, in this order, from IGDB (with your keys, see above), from [Wikidata](https://www.wikidata.org) (the
series of the known Switch games, made with the titles data and free to reuse, no keys needed) and, for the games
neither knows, from their names and publishers: "Kingdom Two Crowns", "Kingdom Hearts" and "Kingdom Rush" share a
word, not a series.
