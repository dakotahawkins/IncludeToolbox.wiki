# What kind of behavior do we want?

## Quotes and angle brackets

* New option, _default_: `Auto` (angle brackets for system includes, quotes for everything else)
  * Handle non-system libraries that recommend angle brackets (e.g. Boost)
    * Provide related option: list of regexes to match against _resolved full include path_ to designate additional "system" includes
* Keep existing `Unchanged` option
* Remove options that always use quotes or always use angle brackets
  * In my opinion, there's no way anybody actually wants this