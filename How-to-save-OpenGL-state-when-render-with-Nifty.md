Note: This section applies to Nifty 1.x rendering...

## OpenGL immediate mode

This is when you use regular, old, immediate mode OpenGL rendering. You have to save all states that Nifty changes internally. At the moment it's not very well documented so it's probably best to save all the states like in the sample below.

Additionally you want to make sure you are in 2d-Ortho mode when calling Nifty (FIXME: add more example code that shows how to do that right here).

```java
// update nifty
nifty.update();

// save your OpenGL state
// (assuming you are in glMatrixMode(GL_MODELVIEW) all the time)
glPushMatrix();
glPushAttrib(GL_ALL_ATTRIB_BITS);

// render Nifty (this will change OpenGL state)
nifty.render(false);

// restore your OpenGL state
glPopAttrib();
glPopMatrix();
```

We are away that this is not the best way to do that and Nifty 2.x will probably be smarter about that (hopefully :wink:)

## OpenGL core profile

TODO: Add example code to explain how to save state when using one of the Core profile renderers.