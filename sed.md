Provides the ability to make replacements in past messages using `sed` syntax. Messages also include things said with `/me`. Depending on configuration there are two ways to invoke it:
* `=sed <pattern>` - executes given pattern
* `<pattern>` - executes given pattern

### Pattern
Patterns are in the format `<nick>, /<pre>/<preopt><n>s/<re>/<repl>/<reopt>` where every part is optional:
* `<nick>, ` - handle lines said by `nick` instead of yourself
* `/<pre>/<preopt>` - only handle lines matching `pre` using options `preopt`
  * Follows Javascript syntax
  * Leading `/` may be omitted
* `<n>` - instead of finding a line to perform replacement in do it in `n`th previous line
* `s/<re>/<repl>/<reopt>` - replace `re` using options `reopt` with `repl`
  * Follows Javascript syntax
  * Any special character can be used as the delimiter instead of `/`