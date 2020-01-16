# Constants
Even though `GraphDonkey` is widely customizable, there are a predefined set of
constants that exist throught the system. These cannot be changed and are used on
numerous occasions. If you are [making a plugin](Plugins.md), you might want to use
some of them to link with the overall system settings.

These constants are located in the `main.extra.Contants` module, which is ideally
imported as follows to prevent collisions.
```
from main.extra import Constants
```

It contains the following values:

Constant | Meaning
:---:|:---
`APP_NAME` | The name of the app, e.g. `GraphDonkey`.
`APP_VERSION` | The current version of the app, following the [SemVer](http://semver.org/) versioning system
`APP_VERSION_NAME` | The name of the app version.
`APP_ICON` | A `QIcon` reference to the `GraphDonkey` icon.
`LINE_ENDING` | The `QTextEdit` line/block separator `\u2029`.
`ENDINGS` | A list of valid line endings, w.r.t. the order in which they're listed in the preferences.
| | Respectivily, we have `Posix`, `Classic MacOS` and `Windows`.
`INDENT_OPEN` | The list of characters that need to open a new indent in the editor.
| | _The elements correspond to the `INDENT_CLOSE` list._
`INDENT_CLOSE` | The list of characters that need to close an indent in the editor.
| | _The elements correspond to the `INDENT_OPEN` list._
`FILE_TYPES` | A list of fallback filenames used in the plugin export system.

Additionally, there are a few functions there that handle with easy creation and lookup
for filetype dictionaries like the `FILE_TYPES` dict.
