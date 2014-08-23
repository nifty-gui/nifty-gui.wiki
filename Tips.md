##Change Image from Java

When you have an image in your Nifty-XML File:

```
<image id="imageId" filename="test.png" />
```
You can access the element with the id attribute from java and then use it's specific Renderer instance (f.i. the ImageRenderer) and change the Image with the setImage method:

```

// first load the new image
NiftyImage newImage = nifty.getRenderEngine().createImage("new-image.png", false); // false means don't linear filter the image, true would apply linear filtering

// find the element with it's id
Element element = screen.findElementByName("imageId");

// change the image with the ImageRenderer
element.getRenderer(ImageRenderer.class).setImage(newImage);
```
Additional Information: [Blog Post about changing Images](http://nifty-gui.lessvoid.com/archives/112)


##Use existing ScreenController instances

The connection between a Nifty Screen in XML and a ScreenController is the `controller` attribute of the `screen` xml Tag.

Example:

```
<screen id="start" controller="some.package.ScreenController">
```
To find a ScreenController instance Nifty uses two different ways:

1. Nifty creates a new instance of the given ScreenController class (`some.package.ScreenController`) and registers this instance with the Screen

2. You can give Nifty a ScreenController instance (an instance of a class `some.package.ScreenController` that you've instantiated!) that matches the class given in the controller attribute. Nifty will first look for an existing instance and creates a new class only when it can't find one.

To register ScreenController instances with Nifty there are additional parameters on the `fromXml()` method of the Nifty class. This way you can even add multiple different instances for use in multiple Nifty screens.
```
  /**
   * load xml.
   * @param filename file to load
   * @param controllers controllers to use
   */
  public void fromXml(final String filename, final String startScreen, final ScreenController ... controllers) {
```

Note: You still need the controller attribute in the xml so that Nifty can connect the screen with your ScreenController instance.

Note: In case you use anonymous inner classes like in this example here:
```
class MyStuff {
  ...
  nifty.fromXml("menu.xml", "start", new ScreenController() {
    public void bind(Nifty nifty, Screen screen) {
      ...
    }
  });
  ...
}
```
the classname then turns out to be `MyStuff$1`.