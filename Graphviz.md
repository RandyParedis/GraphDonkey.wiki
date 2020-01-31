The original idea behind `GraphDonkey` was a way to simplify the usage of
[_Graphviz_](https://www.graphviz.org/) and to allow for a set of shorthands that
increase the user experience. Starting from version `0.2.0`, this idea was 
extended to also allow for any graphical representation of textual denotations.

Nevertheless, _Graphviz_ itself is one of the main core ideas and fallback systems
within `GraphDonkey`, which is why it became accessible as a bundled plugin.

The plugin includes:
*   Syntax Highlighting and (LALR) Parsing for Graphviz-Files
*   A rendering engine for Graphviz (which can be used by other plugins. This
engine allows:
    + Rendering in `dot`, `neato`, `twopi`, `circo`, `fdp`, `sfdp`, `patchwork`
    and `osage`
    + Exporting to numerous filetypes
    + Rendering AST structures to be shown
*   Customizable options

For the language and usage itself, please take a look at [their documentation
page](https://www.graphviz.org/documentation/). Everything you need can be found
there.

## How to Install?
Like any plugin, `Graphviz` comes with a set of requirements that need to be
installed for it to work. These are, as always, only the `Python PIP` bindings 
that can be installed from the source itself. For security reasons, it is
discouraged within `GraphDonkey` to install executables and packages that do
not come from `PIP` ([see this page for more info](./Installation)).

When installing this plugin, it is perfectly possible you get an error message
saying "_It seems Graphviz package is not installed on your system, but is 
required when using this plugin._" When this occurs, it means `GraphDonkey` cannot
find the executables needed for _Graphviz_ to be ran. The executables can be
obtained in the following ways:

### Windows
* Download a stable version from [the official download page][dl].
* Add the `bin` directory of this version to the `PATH` variable:
    * Open _Control Panel_ > _System_ > _Advanced_
    * Click on _Environment Variables..._
    * Select `Path` and click _Edit..._
    * Add a new record with the absolute path to the `bin` folder
* Restart every application to reload this variable.

### Linux
##### Ubuntu 16.04 LTS
* Get a stable version of _Graphviz_
    * Either visit [the official download page][dl],
    * or run:
```
    sudo apt-get install graphviz
```

##### Ubuntu 18.04 LTS
* Get a stable version of _Graphviz_
    * Either visit [the official download page][dl],
    * or run:
```
    sudo add-apt-repository universe
    sudo apt update
    sudo apt install graphviz
```

_**Don't find your installation target here, or did you spot a mistake?
[Let us know!][is]**_
    
[dl]: https://www.graphviz.org/download/
[is]: https://github.com/RandyParedis/GraphDonkey/issues
