# osu!daily API
## https://osudaily.net/api/
## Api Version : Alpha 1.0

### Overview

The intent of this API is to make publicly available all gathered data, for other developers to use it in their own projects. This wiki is highly inspired from [the osu-api wiki](https://github.com/ppy/osu-api/wiki).

## Terms of use

The data is public, you can do whatever you want with it. But please, use the API with caution as my server won't be able to handle high traffic (at all). I highly recommend caching the results and limiting your rate at 1 per second **at most**, while I get some sort of idea of the traffic and its influence over osudaily's performance.

## Requesting access 

Any osudaily user can request an API key from https://osudaily.net/api.php

# Documentation

## User

### /api/user

##### Overview
Retrieve general user data, with also the possibility of retrieving all the collected data since the registration.

###### URL
    /api/user
###### Parameters
- `k` - api key **(required)**.
- `m` - mode (0 = osu!, 1 = Taiko, 2 = CtB, 3 = osu!mania). Optional, all modes are returned by default.
- `min` - minimized. Optional, specifies wether you'll get the full history or just the latest data. Only the latest data is returned by default. Set it to 0 to get the full history.
###### Response
A JSON string containing the user's information, and his data in all modes / the specified mode.
```javascript
[{
	"id"          : "0",                         // The osu!daily user ID
	"osu_id"      : "4579132",                   // The osu! user ID
	"username"    : "Adri",                      // The osu! username
	"country"     : "1",                         // The user's country, according to the osu!daily country list (see below)
	"last_update" : "YYYY-MM-DD HH:mm:ss",       // The last update's timestamp
        "modes"       :  [{                          // Array of modes' data
                 "mode"        : "3"                 // The mode for the data. In this example, mania.
                 // If minimized is set to 0
                 "lines"       : []                  // Array of data with their own timestamp "date" in an array sorted from oldest to newest. 
                 // The following are the same as each element in the "lines" value
                 // If minimized is not set to 0
                 "pp"          : "6569.37"           // The amount of pp (float)
                 "rankworld"   : "1306"              // The world rank (int)
                 "rankcountry" : "25"                // The country rank (int)
                 "rankedscore" : "6258466818"        // The ranked score (bigint)
                 "totalscore"  : "19590450641"       // The total score (bigint)
                 "accuracy"    : "95.4759"           // The accuracy (float)
                 "playcount"   : "33653"             // The number of plays (int)
                 "level"       : "99.2043"           // The level (float)
                 "SS"          : "4084"              // The number of SS ranks (int)
                 "S"           : "2093"              // The number of S ranks (int)
                 "A"           : "178"               // The number of A ranks (int)
        
        },{...}]
}]
```