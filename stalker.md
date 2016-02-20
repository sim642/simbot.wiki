Stalker plugin is the most unique part of simbot. Every user simbot sees is tracked and kept a record of. The stalking plugin creates relations between different nicknames and hostnames used by the same person through nickname changes. It is not possible to hide oneself from the all seeing eye of simbot. There are several commands to make use of this data: 

* `=stalk <nick>` - simplest command, which returns the list of other nicknames related to the given nick
* `=dstalk <nick>` *(experimental)* - deep stalking command, works on temporary guest nicks such as the ones with *IForgotToIdentify* which under normal circumstances are ignored
* `=seen <nick>` - shows the last and first seen time of an user through its relational abilities
* `=seen2 <nick>` - shows the last and first seen time of an user without its relational abilities
* `=ustalk <nick>` - sends the querier a more detailed stalk result list including full hostmasks and respective last seen times
* `=istalk <nick>` *(experimental)* - returns the [[infobot info|info]] of related nicks
* `=is <nick1> <nick2>` - checks whether the two nicknames are related or not
