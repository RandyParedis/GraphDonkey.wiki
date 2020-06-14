`GraphDonkey` is a text visualization tool, which makes use of certain engines
to display the DSL as was required. To make `GraphDonkey` as generic as
possible, these engines are not hardcoded, but may in fact be swapped,
depending on user preference. [This also allows the creation of engines for
your own DSL!][create]

This page will list all buitin plugins and the location of their documentation
(if available). If you're interested in creating your own plugin, or in 
reading up on how the plugin system works, take a look at [this page][create].

## Builtin Plugins
Currently, the following plugins are automatically bundled with `GraphDonkey`:

 * [Graphviz](./Graphviz): To generate graphs, following the graphviz format.
 * [Flowchart / Pseudocode](./Flowcharts) (beta): To display a flowchart from
 a given pseudocode-specification. Works with the _Graphviz_ plugin.
 * Drawing: To draw shapes on a canvas. This plugin contains:
   * A _Cairo_ renderer (for vector-graphics).
   * An easy-to understand, low-level _Drawing_ DSL.
   * [Lindenmayer](./Lindenmayer), a specification to create L-Systems in
   `GraphDonkey`.


[create]: ./CreatePlugins
