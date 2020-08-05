## Overview
Ubisoft uses a JWT-based ticket system as an access code for accessing user information. This is good as we can have a server with a Ubisoft login to get the tickets and distribute them to clients for use, without worrying about anyone decompiling the source to get your credentials. In Dragon6, we refer to the ticket and token as the same thing, but when a token is requested, the function will only want the string, not the whole class. This means it is compatible with your own system.

Dragon6 can do the above in 2 lines of code. Scroll to the bottom to see how...

### Notes

- The login must be a Ubisoft Club login, usually with the email address as the username. Social logins probably won't work for this
- 2FA may or may not interfere with this: YMMV
- The two components above are the only ones we actually need, and if we know that the token is valid then we only need the Ticket...
- This ticket is now passed as the authentication header instead of the email and password in the form: `Ubi_v1 t={Ticket}` for any future requests. The `token` variable in Dragon6 functions represents the `Ticket` string.
- You can create a second Ubisoft Account and use that, even if it doesn't have a copy of the game registered to it
- They Expire: Please cache the token and don't generate too many in a short time - your account will become locked and every time you request a key, the account's cooldown will be reset. They last approx. 2 hours, so you should be good.

### Dragon6
> This code should be inside the StatsClient, where a function is required to fetch a token.

```
    /// <summary>
    /// Tells the Dragon6 Client how to get a token in the case it's restarted or expired
    /// </summary>
    protected override TokenBase GetToken()
    {
        if (File.Exists(_tokenFile))
        {
            // if we have a file with some potentially valid keys, try that first
            var token = FileServices.ReadFile<UbisoftToken>(_tokenFile);

            if (!token.Expired)
                return token;
        }

        // store logins somewhere that is NOT in the code (this will lookup ubi_user and ubi_password in the user env vars on windows)
        var username = Environment.GetEnvironmentVariable("ubi_user", EnvironmentVariableTarget.User);
        var password = Environment.GetEnvironmentVariable("ubi_password", EnvironmentVariableTarget.User);
        var newToken = this.GetUbiToken(username, password);

        // write new token to disk async (non-blocking)
        _ = Task.Run(() => FileServices.WriteFile(_tokenFile, newToken));
            
        // return to keep going
        return newToken;
    }
```