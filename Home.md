Welcome to the `GraphDonkey` wiki!

Here you will be able to find all the information you probably need when using
`GraphDonkey`. If it's not in here, you may always leave a question, discussion,
bugreport or other issue [right here][issues].

Take a deep breath and allow `GraphDonkey` to do the donkey work for you!

---

### Frequently Asked Questions
#### General FAQ
* **_How did `GraphDonkey` come to be?_**<br/>
For my master dissertation, I required a lot of Finite State Automata to
graphically substantiate my thought process and sourcecode. I knew of `Graphviz`
and `PlantUML`, but I found the whole necessity of having multiple applications
open at the same time a hassle. So I did what any computer scientist would do:
I started building an app from scratch.

* **_What was `GraphDonkey` written in?_**<br/>
`GraphDonkey` is a `Python` application, version `3.6` (and up). It makes use of
the `Qt` binding called `PyQt5` in order to create the actual graphical user
interface.

* **_Do you have plans for the future?_**<br/>
Loads. `GraphDonkey` will keep on evolving as long as there is interest by me or
the community. Take a look at [this page](./Future) to see what I've planned for
the future.

#### Installation and Execution
* **_How do I install `GraphDonkey`?_**<br/>
It depends on what you want to do, but [this page](./Installation) will help you
achieve your goals!

* **_Do I need `Python`/`Qt` to run `GraphDonkey`?_**<br/>
This depends on your installation requirements (see also previous FAQ). If you
installed this from source (i.e. using the repository), you do; otherwise this
is not necessary. Just install from executable (confirmed to work on Linux and
Windows) and Bob's your uncle!

* **_I want to edit a file that requires root access. Can I do that?_**<br/>
Technically, you can, but **you shouldn't**. Files and folders that require
root/administrator access are generally configuration and setup files. These files
generally do not describe a graphic that `GraphDonkey` can render. On top of that,
to prevent (untrusted) plugins to mess up your system, it is **highly
discouraged** to run `GraphDonkey` as administrator.

#### Plugins and Languages
* **_I really don't like `Graphviz`. Can I still use `GraphDonkey`?_**<br/>
Of course! While it was originally built to only support `Graphviz`, it is no
longer the case since `GraphDonkey Jack-in-a-Box v0.2.0`. `Graphviz` is still
bundled by default with the app, but using the flexible plugin system, anything
that turns text into (binary) image data can be used instead. Take a look through
[the user base][issues] to see if the plugin you desire is offered somewhere, or
[read up on how to create your own plugins][plugin].

* **_I get a plugin error upon installation. What do I do?_**<br/>
Contact the creator of the plugin. Nine times out of ten, the plugin requires
additional sources to be installed (which should be denoted in the plugin's
documentation). Plugins from `GraphDonkey` should not have access to the system
setup,or require root access (mainly because this is unsafe).<br>
The creator of the plugin should be able to explain what you have to do for the
plugin to work on your system.<br/>
_**Note:** As always, do not use plugins from untrusted sources._

* **_Is it possible to change the set snippets for a plugin?_**<br/>
Yes and no. Plugin creators are only encouraged to add snippets that can be useful
for any user of that language. That being said, you may desire having other values
for these snippets, because they make more sense, fit you better or any other
reason. To do so, you can open the _Snippets_ window and override the values set
by the plugin creator, but you cannot remove them.<br/>
_If you know what it is you're doing, you could also edit the plugin file to
your liking, but this is generally discouraged._

* **_I have a custom language. Can I use it in `GraphDonkey`?_**<br/>
Yes. Absolutely! If it's really custom, you might need to 
[create your own plugin][plugin], otherwise, I suggest you'd look
[right here][issues] to see if your plugin exists already.

#### Bugs
* **_I came across a bug. What do I do?_**<br/>
Take a look at [this page](./Bugs), or leave it with the [community][issues].

* **_When I open my file in another editor, newlines weren't recorded._**<br/>
It may seem this way, but that's not the case. When you have a file open in
`GraphDonkey`, at the bottom on the main window, you can find a menu that has
one of the following values. If this value does not correspond to your operating
system, this is the issue you're experiencing.
    * `Posix (LF)`: Sets the line separator to classic Posix (Linux and Mac OSX)
    separators. This corresponds to the line feed (`\n`) character.
    * `Mac OS [Pre-OSX] (CR)`: Sets the line separators to the old Mac OS way of
    ending lines, namely the carriage return (`\r`) character. Note that OSX uses
    the default Posix line endings!
    * `Windows (CRLF)`: Sets the line separator to a carriage return (`\r`),
     followed by a line feed (`\n`), which is used by Windows systems.

[issues]: https://github.com/RandyParedis/GraphDonkey/issues
[plugin]: ./Plugins
