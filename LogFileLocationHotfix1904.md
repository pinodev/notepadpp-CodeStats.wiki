`SAVE_LOG_IN_TEMP_INSTEAD_OF_PLUGIN_DIR`

I have implemented a fix for the problem reported at:

p0358/notepadpp-CodeStats
_"Errors popping as I type in files that have extensions that are not supported (eg. .cmd, .au3)"_
https://github.com/p0358/notepadpp-CodeStats/issues/8

Details about the fix:

Changesets: (version 2 uses a backward compatible #define-based toggle)
- https://github.com/pinodev/notepadpp-CodeStats/commit/f3234e (v1)
- https://github.com/pinodev/notepadpp-CodeStats/commit/349c48 (v2 - part 1: prepare hotfix with toggle)
- https://github.com/pinodev/notepadpp-CodeStats/commit/ca86c7 (v2 - part 2: enable hotfix using #define)

and the Binary DLLs:
- https://github.com/pinodev/notepadpp-CodeStats/releases/tag/v1.0.1.190425.f3234e (v1)
- https://github.com/pinodev/notepadpp-CodeStats/releases/tag/v1.0.1.1904.ca86c7 (v2)
- also at https://ci.appveyor.com/project/pinodev/notepadpp-codestats/builds/24170834

(tested with Notepad++ 7.6.6)

Kind regards,

P.

--

Cross-reference for [HOTFIX/Relase v1.0.1.1904.ca86c7](https://github.com/pinodev/notepadpp-CodeStats/wiki/LogFileLocationHotfix1904) -- Do not save the log file in the AppData plugin's directory, use the TEMP directory instead. (WIKI PAGE)