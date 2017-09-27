# What kind of behavior do we want?

## Quotes and angle brackets

* New option, _default_: `Auto` (angle brackets for system includes, quotes for everything else)
  * Handle non-system libraries that recommend angle brackets (e.g. Boost)
    * Provide related option: list of regexes to match against _resolved full include path_ to designate additional "system" includes for this purpose
* Keep existing `Unchanged` option
* Remove options that always use quotes or always use angle brackets
  * In my opinion, there's no way anybody actually wants this

## Include content (path) formatting

I think we should remove the `Absolute` format mode. In my opinion, there's no way anybody actually wants this

### Desired behaviors:

* Leave everything unchanged
* Format includes
  * Choose which to format and how?
    * May want different kinds of includes formatted differently
      * Kinds of includes
        * System
          * C (`<blah.h>`)
          * C++ (`<blah>`)
        * File-local / file-relative
        * External (resolved with non-system additional include directories)
  * Formatting strategies
    * Base-case strategies (will never fail)
      * **Strip path**
        * Use for system includes. Remove everything but the file name
      * **Leave unchanged**
    * Strategies that require a fall-back strategy (may fail or may not apply)
      * **Relative to additional include directories**
        * Shortest path available
          * Maybe we should get rid of this. Would anyone prefer it to the no-upsteps version?
        * Shortest path available, try not to use upsteps
      * **Relative to known location**
        * Recurse up parent directories looking for first directory containing user-specified file
          * I use a `build.root` file, I think I found this suggested when I implemented our use of MSBuild's [GetDirectoryNameOfFileAbove](https://docs.microsoft.com/en-us/visualstudio/msbuild/property-functions#msbuild-getdirectorynameoffileabove) property function
            * Example usage: `<AdditionalIncludeDirectories>$([MSBuild]::GetDirectoryNameOfFileAbove($(MSBuildProjectDirectory), build.root));%(AdditionalIncludeDirectories)</AdditionalIncludeDirectories>`
          * Alternatively, could look for files _or_ directories so the default could be `.git` which would work out-of-the-box for more people
      * **Relative to including file**
        * Options
          * `Always`: Should be able to make any resolved include (on the same drive? maybe we can assume this) relative to the including file, even if that involves adding a crazy number of upsteps.
          * `IfInSameDirectory`: Applies if the include file is in the including file's directory
          * `IfInSameDirectoryOrSubDirectory`: Same as above but also applies to including file's directory's subdirectories

### What do the options look like?

I like the idea of setting (potentially) different strategies for the 4 "kinds of includes"

* C system includes
* C++ system includes
* File-local/file-relative
* External (resolved with non-system additional include directories)

If your first preference is one of the strategies that may fail or may not apply, we need a way to specify the fall-back strategy or strategies. The preference-chain should always end in one of the "base-case" strategies. I'm not sure what the simplest way to allow this would be.