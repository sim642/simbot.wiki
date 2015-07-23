simbot logs all the channel topics in channels which it has joined. This allows for some related commands to be run in a channel:
* `=topics <count> <channel>` - lists last topics in `channel` (defaults to current channel) with their setter and timestamp, use optional count parameter to set how many to show (defaults to 3)
* `=topicdiff <channel>` - outputs a word-diff between current and previous topic in `channel` (defaults to current channel) to show changes
* `=topicrestore <id>` - restores a previous topic by ID (from `=topics`) (defaults to previous topic ID)
* `=topicsed <sed>` - performs a [[sed]] replacement on topic which matches `<pre>` (without `<pre>` the current one is used)
