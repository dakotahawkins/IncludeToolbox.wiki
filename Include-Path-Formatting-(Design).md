# What kind of behavior do we want?

## Quotes and angle brackets

- New option, _default_: `Auto` (angle brackets for system includes, quotes for everything else)
  - Handle non-system libraries that recommend angle brackets (e.g. Boost)
    - Provide related option: list of regexes to match against _resolved full include path_ to designate additional "system" includes for this purpose

## Include content (path) formatting

I think we should remove the `Absolute` format mode. In my opinion, there's no way anybody actually wants this

### Desired behaviors:

- Leave everything unchanged
- Format includes
  - Choose which to format and how?
    - May want different kinds of includes formatted differently
      - Kinds of includes
        - System
          - C (`<blah.h>`)
          - C++ (`<blah>`)
        - Corresponding header file (if current file is a cpp file)
        - File-local / file-relative
        - External (resolved with non-system additional include directories)
      - Note: It is probably preferable to exclude system headers from formatting other than quotes/angle brackets
  - Formatting strategies
    - Base-case strategies (will never fail)
      - **Strip path**
        - Remove everything but the file name
        - Try to resolve and warn if unable?
      - **Leave unchanged**
    - Strategies that require a fall-back strategy (may fail or may not apply)
      - **Relative to additional include directories**
        - Shortest path available
        - Shortest path available, try not to use upsteps
      - **Relative to known location**
        - Recurse up parent directories looking for first directory containing user-specified file
          - I use a `build.root` file, I think I found this suggested when I implemented our use of MSBuild's [GetDirectoryNameOfFileAbove](https://docs.microsoft.com/en-us/visualstudio/msbuild/property-functions#msbuild-getdirectorynameoffileabove) property function
            - Example usage: `<AdditionalIncludeDirectories>$([MSBuild]::GetDirectoryNameOfFileAbove($(MSBuildProjectDirectory), build.root));%(AdditionalIncludeDirectories)</AdditionalIncludeDirectories>`
          - Alternatively, could look for files _or_ directories so the default could be `.git` which would work out-of-the-box for more people
        - Try to resolve and warn if unable?
      - **Relative to including file**
        - Options
          - `Always`: Should be able to make any resolved include (on the same drive? maybe we can assume this) relative to the including file, even if that involves adding a crazy number of upsteps.
          - `IfInSameDirectory`: Applies if the include file is in the including file's directory
          - `IfInSameDirectoryOrSubDirectory`: Same as above but also applies to including file's directory's subdirectories
        - Note: It may be preferable to replace `IfInSameDirectory` / `IfInSameDirectoryOrSubDirectory` with an `IfInSameProject` that uses some VS API to check. I think this is the actual dominant use-case. There would be some special cases to handle to do this:
          - Current file does not belong to a project
            - Fall back on same/subdirectory checking, with a warning
          - Current file belongs to > 1 project
            - This might be expensive to check for if the only way to do it is to go through all the files in all open projects
            - I think we could assume that the file "naturally" belongs to one of the projects and was added to the others out of laziness (i.e. to compile some of another project's cpp files instead of putting them in a new static/dynamic library)
              - If this is the case, we should be able to check files in either project, assuming it's only going to include things from the project that "naturally" owns it.

### What do the options look like?

I like the idea of setting (potentially) different strategies for the 5 "kinds of includes"

- C system includes
- C++ system includes
- Corresponding header file
- File-local/file-relative
- External (resolved with non-system additional include directories)

If your first preference is one of the strategies that may fail or may not apply, we need a way to specify the fall-back strategy or strategies. The preference-chain should always end in one of the "base-case" strategies. I'm not sure what the simplest way to allow this would be.

Note: Even if we decide not to allow selection of strategies for system includes, I think each category should have its own macro for use in the precedence regexes. In fact, maybe the precedence regexes shouldn't be regexes, but a list of items that you can set to one of the categories _or optionally_ a regex string. In this case, maybe the best way to do this is to have the default "kinds" of includes, and let the user add to the list. If custom kinds have names, they would be available for the precedence options.