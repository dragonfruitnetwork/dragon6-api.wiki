## Overview
Ubisoft uses a Ticketing system as an access code for accessing user information. This is good as we can have a server with a Ubisoft login to get the tickets and distribute them to clients for use, without worrying about anyone decompiling the source to get your credentials. In Dragon6, we refer to the ticket and token as the same thing, but when a token is requested, the function will only want the string, not the whole class. This means it is compatible with your own system.

Dragon6 can do the above in 2 lines of code. Scroll to the bottom to see how...

## To get a Token
Send a POST Request to `https://public-ubiservices.ubi.com/v3/profiles/sessions` with:

- An empty content body
- A `Ubi-Appid` Header (a guid for your app - you can generate one yourself)
- `Authentication` Header: Should be in the form: `Basic [base64 encoding of login in the format username:password]`
- `Content-Type`: `application/json`

You will get a JSON response if successful with lots of fields in:

|Name|JSON Name|Summary|Acceptable Data|Example|
|---|---|---|---|---|
|Username|`nameOnPlatform`|The logged in user's name|`string`|`Curry.`|
|Profile Id|`profileId`|The logged in user's profile id|`Guid`|`14c01250-ef26-4a32-92ba-e04aa557d619`|
|User Id|`userId`|The logged in user's profile id across **all** Ubisoft games|`Guid`|`14c01250-ef26-4a32-92ba-e04aa557d619`|
|Platform Id|`idOnPlatform`|Id of the player on their original console|`string`|`14c01250-ef26-4a32-92ba-e04aa557d619`|
|Platform Name|`platformType`|User's platform|`string`|`uplay`|

These are the same as the Account Info Lookup, with the addition with ones we **actually** want:

|Name|JSON Name|Summary|Acceptable Data|Example|
|---|---|---|---|---|
|Ticket|`ticket`|The ticket we need to use to access stats from|A **very** long `string`|`ewII....`|
|Expiration|`expiration`|The time the `ticket` will expire and not work anymore|`string` or `DateTime`|`2020-01-24T07:53:40Z`|

### Notes

- The login must be a Ubisoft Club login, usually with the email address as the username. Social logins probably won't work for this
- 2FA may or may not interfere with this: YMMV
- The two components above are the only ones we actually need, and if we know that the token is valid then we only need the Ticket...
- This ticket is now passed as the authentication header instead of the email and password in the form: `Ubi_v1 t={Ticket}` for any future requests. The `token` variable in Dragon6 functions represents the `Ticket` string.
- You can create a second Ubisoft Account and use that, even if it doesn't have a copy of the game registered to it
- They Expire: Please cache the token and don't generate too many in a short time - your account will become locked and every time you request a key, the account's cooldown will be reset. They last approx. 2 hours, so you should be good.

### In Dragon6

This gets a token:

- The Token class is under `DragonFruit.Six.API.Helpers`.
- Set the login with `Token.SetCredentials("user@example.com", "password123");`
- Run `await Token.GetToken()`
- The function will either return a Token class with all the data you need or fail and throw an exception, likely because the login was either not set or was incorrect.

```
using DragonFruit.Six.API.Helpers;

Token.SetCredentials("user@example.com", "password123"); //this login is static - it will remain unchanged until recalled
var token = await Token.GetToken();

//when a token is requested, pass the ticket (token.Ticket)
//save the token somewhere and use this one if the expiry is more than 10 mins out.
```