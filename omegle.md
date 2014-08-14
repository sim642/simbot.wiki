Acts as a bridge between IRC and Omegle, which allows to collaboratively talk to strangers on [Omegle](http://www.omegle.com/) in a channel, but all of the functionality works when simply PMing simbot as well. Each channel/PMer can have one simultaneous ongoing Omegle session, but the plugin supports however many at once in different channels.

### Commands
* `=omegle <params>` - starts an Omegle session, optionally allows to set starting parameters (check section below for all supported parameters)
* `=unomegle` - ends Omegle session
* `> <text>` - sends text to stranger in a channel
* `simbot, <text>` - sends text to stranger in a channel
* `<text>` - sends text to stranger in PM
* `=reomegle <params>` - ends Omegle session with current stranger and starts a new one, optionally allows to change preferences using parameters (described in the section below)
* `=recaptcha <text>` - solve a given reCaptcha to continue using Omegle

Setting commands:
* `=autoomegle` - toggles automatic next stranger picking after one has disconnected
* `=lang <language>` - sets language code to be used for next strangers
* `=interests <interests>` - sets comma separated list of interests to be used for next strangers
* `=question <question>` - sets spy mode question to given question

College mode commands:
* `=collegeemail <email>` - sends a verification request to a `.edu` college email address to be added to the selection of colleges
* `=collegeverify <link>` - completes college email verification given by the link from the email Omegle sent
* `=colleges` - lists all verified colleges that can be used with Omegle's college mode
* `=college <name>` - turns on college mode with given college from `=colleges` list
* `=collegemode <my/any>` - tells Omegle to only get strangers from my college or any college

### Parameters
`<params>` is a space-separated list of supported parameters. The following are supported:
* `auto` - enables `=autoomegle`
* `my/any` - sets `=collegemode`
* `spyee` - starts Omegle in spyee mode, i.e. answer other people's questions
* any two letter combination - sets `=lang`
* any college from `=colleges` - sets `=college`
* any comma-separated list - sets `=interests`
* anything after a `:` - sets `=question`