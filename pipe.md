Creates pipes between channels and provides other features as well. A pipe means that all messages, notices and actions will be relayed to the other channel by simbot directly. All the commands of this plugin require auth level 8 thus are not available for normal users.

Piping commands:
* `=pipe <channel>` - creates a two-way pipe between current channel and specified channel
* `=owpipe <channel>` - creates a one-way pipe from current channel to specified channel
* `=unpipe` - stops current channel's active pipe

Single commands:
* `=msg <text>` - makes simbot say `text` to current channel
* `=msg <channel>: <text>` - makes simbot say `text` to `channel`
* `=me <text>` - makes simbot ACTION `text` to current channel
* `=me <channel>: <text>` - makes simbot ACTION `text` to `channel`
* `=notice <text>` - makes simbot notice `text` to current channel
* `=notice <channel>: <text>` - makes simbot notice `text` to `channel`
