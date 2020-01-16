Welcome to the `GraphDonkey` wiki!

Here you will be able to find all the information you probably need when using
`GraphDonkey`. If it's not in here, you may always leave a question, discussion,
bugreport or other issue [right here][issues].

Take a deep breath and allow `GraphDonkey` to do the donkey work for you!

### Frequently Asked Questions
* _How do I install `GraphDonkey`?_<br/>
It depends on what you want to do, but [this page](Installation.md) will help you
achieve your goals!
* _Do I need `Python`/`Qt` to run `GraphDonkey`?_<br/>
No. Not if you're using `Linux` (or possibly `Mac`). It will become available for
other operating systems shortly. Of course, you can always clone the repository
(with its submodules) and work from there.
* _I really don't like `Graphviz`. Can I still use `GraphDonkey`?_<br/>
Of course! While it was originally built to only support `Graphviz`, it is no
longer the case since `GraphDonkey Jack-in-a-Box v0.2.0`. `Graphviz` is still
bundled by default with the app, but using the flexible plugin system, anything
that turns text into (binary) image data can be used instead. Take a look through
[the user base][issues] to see if the plugin you desire is offered somewhere, or
[read up on how to create your own plugins][plugin].
* _I came across a bug. What do I do?_<br/>
Take a look at [this page](Bugs.md), or leave it with the [community][issues].
* _I have a custom language. Can I use it in `GraphDonkey`?_<br/>
Yes. Absolutely! If it's really custom, you might need to 
[create your own plugin][plugin], otherwise, I suggest you'd look
[right here][issues] to see if your plugin exists already.
* _Do you have plans for the future?_<br/>
Loads. `GraphDonkey` will keep on evolving as long as there is interest by me or
the community. Take a look at [this page](Future.md) to see what I've planned for
the future.

[issues]: https://github.com/RandyParedis/GraphDonkey/issues
[plugin]: Plugins.md
