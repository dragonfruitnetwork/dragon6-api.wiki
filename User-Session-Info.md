## Overview

Ubisoft exposes an api to get the time a user logged in (first and last times) and the number of sessions that have been played. We call this the "last seen time".

### Notes

- It doesn't track whether the user is currently in game (at the moment - see [here](https://github.com/dragonfruitnetwork/Dragon6-API/issues/95))

### Example
```c#
private void UpdateLoginTime(AccountInfo user)
{
    // use intellisense to see what's available, as we'll probably end up adding to this at some point
    var loginInfo = d6Client.GetLoginInfo(user);
}
```