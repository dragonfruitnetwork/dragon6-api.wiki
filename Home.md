Dragon6 API takes the complication of ubisoft's stats system and strips it down into an easy to follow sequence of events:

1. Get (and store) a token
2. Use token to lookup a user (by name, platform id or user id)
3. Use user's **profile id** to lookup stats
4. Token expires and this starts again

Each part of this process is explained in a different page, check out the articles on the right-hand navigation bar