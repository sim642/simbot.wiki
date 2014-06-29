Acts as a bridge between IRC and Omegle, which allows to collaboratively talk to strangers on [Omegle](http://www.omegle.com/) in a channel, but all of the functionality works when simply PMing simbot as well. Each channel/PMer can have one simultaneous ongoing Omegle session, but the plugin supports however many at once in different channels.

* `=omegle <interests> <language>` - starts an Omegle session, optionally it is possible to give a comma separated list of interests and a language code
* `=unomegle` - ends Omegle session
* `> <text>` - sends text to stranger in a channel
* `simbot, <text>` - sends text to stranger in a channel
* `<text>` - sends text to stranger in PM
* `=reomegle <interests> <language>` - ends Omegle session with current stranger and starts a new one, optionally allows to change preferences
* `=autoomegle` - toggles automatic next stranger picking after one has disconnected
* `=lang <language>` - sets language code to be used for next strangers
* `=interests <interests>` - sets comma separated list of interests to be used for next strangers
