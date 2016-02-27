# Nifty 2.x Roadmap

This is not an actual roadmap but simply a list of things that need to be considered. And of course this is all work in progress and we'll fill in details as we go or as they surface.

We've borrowed the legend from the LWJGL roadmap and adjusted it a bit:

* :white_check_mark: Already implemented, you can use this today (Smaller changes are still possible)
* :construction: Work-in-progress or partially implemented.
* :question: Still under discussion. May change or is controversial and may not be implemented at all.

## API matters

API decisions are **important!** Which doesn't mean that we'll make always the right decisions :wink: but the Java-API that Nifty provides is important. When being unsure we should leave things out. It's better when we have a small concise API instead of a bigger unclear one. This is especially true for the public API. No more methods that only Nifty is supposed to call internally. **NONE!**

This sounds naturally of course but it's really tough at times. And it possibly will complicate things (for us, building it). It should not be difficult to use for the API user. Checking the [Nifty 2.x Java Doc](http://nifty-gui.github.io/nifty-gui/nifty/apidocs/index.html) regulary and making sure it is easy to understand should be one of our primary goals.

## Node tree

* ~~Build the new NiftyNode tree without big hero classes like 1.x Element~~ :white_check_mark:

    ~~Instead of the big monster classes we used before, like Element the new tree should consist of many smaller more dedicated ones. This way we have one NiftyNode kinda class that does one thing and not multiple.~~

## Layout

* ~~Build a better layout~~ :white_check_mark:

    ~~@mkaring already did this. This might also need some more work eventually.~~

* Textrendering and Layout

    We can currently render text using the NiftyCanvas but there are not yet any layouting options available. Some way to layout text would be required.

## Controls

* Control Nodes / Grouping :construction:

    Currently a Nifty scene consist of a lot of NiftyNodes. We'll need some form of abstraction to group many of them and handle them as one "high level" NiftyNode. Like a button, a label, a textfield and so. These nodes are supposed to be able to provide their own tree of NiftyNodes that will - at some point - be merged into the complete scene.

* Port existing Controls from Nifty 1.x

    Nifty 1.x has quite a few controls. Many of them have a seperation of control logic and display logic. Thus this should make it (more or less) easy to port them to Nifty 2.x when we have a Control Node mechanism in place.

## Eventhandling

* Handle mouse and keyboard events :construction:

    There is already some work for that done in the "old-2.0" branch which need to be cleaned up, revisited and brought into the current 2.0 branch.

## Rendering

* ~~Add antialiased line rendering supporting very wide lines~~ :white_check_mark:
* ~~Basic filled path support~~ :white_check_mark:

    ~~We currently have no fully complete working fillpath implementation.~~ We have that now and it's antialiased as well! :smile: 

* Improve filled path support, especially allow holes in filled shapes taking the winding order of paths into account

* Add better miter support (especially limiting the angle)

    TODO @void256 add link to paper that we can use

* Add dashed line support using different line dash patterns

    TODO @void256 add link to paper that we can use

* Improve circle rendering performance and use a smarter adaptive tesselation of circle segments

    This might help, especially the code sample at the bottom of the article: http://slabode.exofire.net/circle_draw.shtml



# World domination

TODO Fill in details

# Feature discussions

* [#349](https://github.com/nifty-gui/nifty-gui/issues/349)
* [#350](https://github.com/nifty-gui/nifty-gui/issues/350)
* [#334](https://github.com/nifty-gui/nifty-gui/issues/334)
* [#398](https://github.com/nifty-gui/nifty-gui/issues/398)
* [#413](https://github.com/nifty-gui/nifty-gui/issues/413)
