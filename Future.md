Below, I've listed all features I'd like to see in future versions.
[Feel free to suggest new ideas and features!][issues]

* [0.2.1] Automatic install of updates
* [0.2.1] Allow for uninstall :(
* [0.2.1] Allow for clearing of preferences from system
* [0.2.2] Add more plugins by default (to allow numerous possibilities for new)
users. Possible expansions include:
    - Extend dot/graphviz itself
        - _attribute checking?_
        - _xdot?_
        - html syntax highlighting + parsing
    - Extend flowchart language
        - allow for function/procedure calls
        - Auto-Indentation
        - Add bracket matching and autocompletion
    - lark (to give language designers a quick start)
    - Regex to FSA
    - JSON to Tree
    - pic
    - plain/plain-ext
    - Mermaid Engine
    - PlantUML Engine
    - math functions/plots (similar to geogebra) (animation via gifs?)
    - Lindenmayer Systems / L-Systems?
    - Brainfuck? (how to represent?)
    - Timeline representation
* [0.3.0] Extend with more complex ways of rendering
    - OGDF Engine
    - Text/HTML View
        - HTML
        - Markdown
    - 3D View?
    - PDF View?
* [0.3.1] Allow for animation in rendering of 3D/OGDF
* [0.4.0] Add "project browser"
* [1.0.0] Interactive view of DOT files
  * Similar to XDot
  * Onclick of node: edit features
  * Quick connections
  * Should make Editor only useful for advanced features
  * [Layers?](https://graphviz.gitlab.io/faq/#FaqOverlays)
* [1.0.0] Add mouse control section to 'Shortcuts' in the Preferences
  * Rename 'Shortcuts' to 'Controls'
* [1.1.0] Add all different node and edge types in interactive mode
* [1.2.0] Add Python scripting engine for live-showing of graph updates
  * This will allow container algorithms to be checked visually
  * Defaultly via 'open'?
  * Toggling of modes
  * How? Run python script and use all captured output as input for graphviz.
  * Can be done with a custom engine!
* [1.3.0] Multiple Languages (i18n)
* [1.3.0] Style/Theme/Plugin Finder
    * Possibly via merging styles/themes in the plugin system itself
    * Online Plugin Library?

[issues]: https://github.com/RandyParedis/GraphDonkey/issues
