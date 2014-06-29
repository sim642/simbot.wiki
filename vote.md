Allows to have public yes-no votes in channels. A vote is only active in the channel which it was started in and only one vote can be active in a channel at one time. Every user can only vote once, but can change their vote as long as the vote is still ongoing. Votes automatically end after 5 minutes of inactivity on the vote.
* `=votestart <question>` - starts a vote in the current channel with specified question (required)
* `=voteend` - end the vote, can only be done by the starter of the vote
* `=vote` - checks current status on the vote
* `simbot, ++` - adds a yes vote to the current vote
* `simbot, --` - adds a no vote to the current vote
