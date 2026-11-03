![The Series page](https://raw.githubusercontent.com/wiki/DeLFuS77/switch-library-manager-web/images/sagas.png)

Optional: the game pages can show how long each game takes to beat (quick, story and 100%) and its scores, the
library can be sorted by them and Statistics adds up the hours of your games and shows their scores. The times and
the scores come from [IGDB](https://www.igdb.com), free for non-commercial use, through your own Twitch application:

1. Have a Twitch account with two-step verification enabled.
2. In [dev.twitch.tv/console](https://dev.twitch.tv/console), **Register Your Application**: any name,
   OAuth Redirect URL `http://localhost`, category *Application Integration*, client type **Confidential**.
3. Copy its **Client ID**, create a **Client Secret**, and paste both in **Settings > General > Times to beat and
   scores** (or set `SLM_IGDB_CLIENT_ID` and `SLM_IGDB_CLIENT_SECRET`).

After the next scan, the games are looked up in the background, a few a second as IGDB asks, and the times and scores
are kept in `timetobeat.json` in the data folder, so each game is looked up once (again after some months). The secret
stays on the server and is never shown again. Games that nobody reported on IGDB have no time.

## Scores

With the same keys, each game page shows its scores on IGDB under the publisher: the one of the **critics** (the
reviews of other sites) and the one of the **players** (the users of IGDB), each with how many reviews or votes it
comes from. A score is green from 75, orange from 50 and grey below; from 90 it shines. Games without reviews or votes
show none.

The library can be sorted by **Score** and, in **Filters › Score**, show only the games of 70, 80 or 90 or more. Both
use the score of the critics, or the one of the players when a game has no reviews. Games looked up before 1.70.0
are looked up once more to get their scores.

**Statistics** has a **Scores** tab: the averages of the critics and of the players, how many games have a score of 90
or more, 75 to 89, 50 to 74 or less, and the ten best games of your library. If you rate your games with the stars of
**My rating** on their pages, it also sets your average against the one of IGDB for the same games (a star is 20),
with the games you rated much higher or lower.

The same keys give the **Sagas** the series of your games from IGDB, its *collections*, kept in `igdbseries.json`.

## Sagas

The Sagas page and each game page show the series of your games, "4 of 6", with the games you are missing. The
series come, in this order, from IGDB (with your keys, see above), from [Wikidata](https://www.wikidata.org) (the
series of the known Switch games, made with the titles data and free to reuse, no keys needed) and, for the games
neither knows, from their names and publishers: "Kingdom Two Crowns", "Kingdom Hearts" and "Kingdom Rush" share a
word, not a series.
