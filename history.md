Allows accessing ZNC logs for simbot. This plugin is used as back end for other plugins such as [[sed]]. 

### Commands
* `=history <params>` - replies with channel history lines matching given parameters
* `=historycount <params>` - replies with number of channel history lines matching given parameters

### Parameters
* `number` - number of lines returned (defaults to 15, limited to 50)
* `#channel` - channel which's history to return (defaults to current channel)
* `/regex/` - filters lines by given regex (defaults to all lines)
