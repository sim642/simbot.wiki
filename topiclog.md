simbot logs all the channel topics in channels which it has joined. This allows for some related commands to be run in a channel:
* `=topics <channel> <count> <grep>` - lists topics and their metadata (setter and timestamp) with optional arguments:
  * `<channel>` - list topics in `channel` (defaults to current channel)
  * `<count>` - list `count` topics
  * `<grep>` - filter topics matching a [[grep matching pattern|sed#grep]] (defaults to not filtering)
* `=topicdiff <channel>` - outputs a word-diff between current and previous topic in `channel` (defaults to current channel) to show changes
* `=topicrestore <id>` - restores a previous topic by ID (from `=topics`) (defaults to previous topic ID)
* `=topicsed <channel> <sed>` - performs a [[sed]] replacement on topic with optional arguments:
  * `<channel>` - perform replacement in `channel` (defaults to current channel)
  * `<sed>` - [[sed replacement pattern|sed#pattern]] (without `<pre>` the current topic is replaced on)
