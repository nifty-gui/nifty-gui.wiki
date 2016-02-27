## Rendering

### NiftyCanvas

* ~~Add antialiased line rendering supporting very wide lines~~ :white_check_mark:
* ~~Basic filled path support~~ :white_check_mark:

    ~~We currently have no fully complete working fillpath implementation.~~
    
    We have that now and it's antialiased as well! :smile: 

* Improve filled path support, especially allow holes in filled shapes taking the winding order of paths into account

* Add better miter support for lines (especially limiting the angle)

    TODO @void256 add link to paper that we can use

* Add dashed line support using different line dash patterns

    TODO @void256 add link to paper that we can use

* Improve circle rendering performance and use a smarter adaptive tesselation of circle segments

    This might help, especially the code sample at the bottom of the article: http://slabode.exofire.net/circle_draw.shtml

* add points to linear gradient creation so that it can be applied only to a part of the scene :construction:

    This should work like in HTML5 canvas createLinearGradient() method where you need to specify a start and end point.

* ...

### General

* Finish support for only re-rendering changes

    We already have some support build in for that. However, right now we still render everything each frame which might not be necessary, especially when Nifty is the only thing rendering (no game rendering behind Nifty for instance). In that case we really should support to only ever render parts of the scene that have changed.

* ...

[[Back to Overview|Nifty-2.x-Roadmap]]
