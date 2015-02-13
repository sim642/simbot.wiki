Provides the ability to make replacements in past messages using `sed` syntax. Messages also include things said with `/me`.

Usage:
* `s/<re>/<repl>/<opt>` - does the replacement in your last message matching regex `<re>`
* `<pre>/s/<re>/<repl>/<opt>` - does the replacement in your last message matching regexes `<pre>` and `<re>`
* `<nick>, s/<re>/<repl>/<opt>` - does the replacement in `<nick>`'s last message matching regex `<re>`
* `<nick>, <pre>/s/<re>/<repl>/<opt>` - does the replacement in `<nick>`'s last message matching regexes `<pre>` and `<re>`

*NB! All regexes, replacements and options follow JavaScript syntax.*