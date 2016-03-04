Allows accessing ZNC logs for simbot. This plugin is used as back end for other plugins such as [[sed]]. 

### Commands
* `=history <params>` - replies with channel history lines matching given parameters
* `=gistory <params>` - calls `=history` with given parameters with `gist` included
* `=historycount <params>` - replies with number of channel history lines matching given parameters

### Parameters
* `<channel>` - `channel` which's history to return (defaults to current channel)
* `<nick>` - filter only `nick`'s lines (defaults to not filtering)
* `/<re>/<reopt>` - filter lines by given `re` using options `reopt` (defaults to not filtering)
* `<mode>` - filter only mode changes involving `mode` (defaults to not filtering)
* `+<mode>` - filter only mode changes adding `mode` (defaults to not filtering)
* `-<mode>` - filter only mode changes removing `mode` (defaults to not filtering)
* `<n>` - return <n> lines or matches (when filtering)
* `-<n>` - return <n> lines as context before match (when filtering)
* `+<n>` - return <n> lines as context after match (when filtering)
* `strip` - strip IRC color codes
* `gist` - create a [[gist]] paste instead of sending history over IRC
