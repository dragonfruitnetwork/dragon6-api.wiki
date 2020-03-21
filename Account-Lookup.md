## Overview

Ubisoft has a 5-component identification system for identifying an account. These 5 elements are:

|Name|JSON Name|Summary|Acceptable Data|Example|
|---|---|---|---|---|
|Username|`nameOnPlatform`|The user's chosen name|`string`|`Curry.`|
|Profile Id|`profileId`|The Id used for getting stats|`Guid`|`14c01250-ef26-4a32-92ba-e04aa557d619`|
|User Id|`userId`|Id of the player across **all** Ubisoft games|`Guid`|`14c01250-ef26-4a32-92ba-e04aa557d619`|
|Platform Id|`idOnPlatform`|Id of the player on their original console|`string`|`7729747787525340203`|
|Platform Name|`platformType`|User's platform|`string`|`uplay`|

### Notes

- A user can **not** be looked up on Ubisoft servers by their **Profile Id** at this time, all other identifiers (minus platform for obvious reasons) can be used.
- The Platform **must** be specified to search for a user
- Platform name will either be `uplay`, `psn` or `xbl`
- A PC account's Profile Id, User ID and Platform ID are likely to be identical, as the account is directly from UPlay/Ubisoft Club

### In Dragon6

This example searches for a PC user by their username:

- To search by another component, change the `LookupMethod` to the one you want, IntelliSense should help with this.
- If you want to mass search users, pass a list of usernames in place of `"Curry."` - you'll get a list of accounts out at the end
- The function will ignore any element that fails to lookup (i.e. if you search for a user that doesn't exist you'll either get an error (on a single account lookup) or an empty list if you passed a list of queries

```
//create your own implementation of `Dragon6Client`, create an instance and use the extension method
var userInfo = d6Client.GetUser(Platforms.PC, LookupMethod.Name, "Curry.", token);
```

