### Rendering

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

* ...

[[Back to Overview|Nifty-2.x-Roadmap]]
