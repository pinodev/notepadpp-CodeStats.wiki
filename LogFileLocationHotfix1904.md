Keywords
-----------
`SAVE_LOG_IN_TEMP_INSTEAD_OF_PLUGIN_DIR`

Synopsis
-----------
Do not save the log file in the Notepad++'s AppData directory, use the TEMP directory instead.

Description
-----------

I have implemented a fix for the problem reported at:

p0358/notepadpp-CodeStats
_"Errors popping as I type in files that have extensions that are not supported (eg. .cmd, .au3)"_
https://github.com/p0358/notepadpp-CodeStats/issues/8

Changesets:
- ***[Part 1: prepare hotfix with toggle](https://github.com/pinodev/notepadpp-CodeStats/commit/349c48) # << [Pull Request](https://github.com/p0358/notepadpp-CodeStats/pull/9)***
- [Part 2: enable hotfix using #define](https://github.com/pinodev/notepadpp-CodeStats/commit/ca86c7)

and the Binary DLLs:
- https://github.com/pinodev/notepadpp-CodeStats/releases/tag/v1.0.1.1904.ca86c7
- also at https://ci.appveyor.com/project/pinodev/notepadpp-codestats/builds/24170834

(tested with Notepad++ 7.6.6)

Kind regards,

P.
