The Stats Endpoint for general stats supports:

- Casual Stats
- Overall Ranked Stats
- Operator Stats
- Weapon Stats

These can be acquired through the use of a comma-separated list of queries passed in the request url. The server will respond with a JSON object with a level for the user's profile id and the stats inside.

All that is needed to get these stats is the `AccountInfo` and a valid `token` string.

## In Dragon6

```
using DragonFruit.Six.API;

//use your custom Dragon6Client
var userStats = d6Client.GetStats(account, token);

```