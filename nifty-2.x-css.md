# Nifty 2.x CSS

The steps necessary to introduce a CSS Style property to a Java class requires the following steps:

* There has to be a setter or a getter method available for the property conforming to the JavaBeans spec, e.g. a simple method like getStuff() and setStuff(). Nifty requires a getter only (for a read-only property) or a setter only (for a write-only property) or both, a getter and a setter for a regular property that can be read an writtenm.
* Apply the [@NiftyStyleProperty](https://github.com/void256/nifty-gui/blob/2.0/nifty/src/main/java/de/lessvoid/nifty/api/annotation/NiftyStyleProperty.java) annotation to the getter, the setter or both. If you have both, a getter and a setter it's sufficent to annotate only one of them. 
* Provide the name of the property using the @NiftyStyleProperty(name = "css-style-name") syntax. This will be the name that is available in the CSS-file later.
* (optional) If your property is not a simple String property but an enum, a float or even a complex object, the @NiftyStyleProperty allows to specify an implementation of the [NiftyStyleStringConverter.java](https://github.com/void256/nifty-gui/blob/2.0/nifty/src/main/java/de/lessvoid/nifty/api/annotation/NiftyStyleStringConverter.java) interface. Using this interface you have a way to provide a conversion to and from the String stored in the CSS-File. (Here is an example implementation to convert NiftyColor: [NiftyStyleStringConverterNiftyColor.java](https://github.com/void256/nifty-gui/blob/2.0/nifty/src/main/java/de/lessvoid/nifty/api/annotation/NiftyStyleStringConverter.java))

Here is an additional note about read-only and write-only properties and why you eventually want to use them.

**read-only**

If you only provide a getter and not a setter method and you annotate it with the @NiftyStyleProperty then you have a read-only property. The main purpose for this would be to select nodes with that attribute in an selector. You can't change this property in a ruleset.

The "id" property of a NiftyNode is the perfect example for this since it allows you to select NiftyNodes by id using the # selector: `#my-id`.

Additionally because we support Selectors Level 3 you can select nodes by any property, something like:

* `NiftyNode[foo]` -- to select a NiftyNode with a "foo" attribute
* `NiftyNode[foo="bar"]` -- to select a NiftyNode with a "foo" attribute that has the value "bar"

can be used even if you plan to never change the attribute in a CSS ruleset. In that case using a read-only property is a perfect way to support that.

**write-only**

If you only provide a setter method and you annotate it with the @NiftyStyleProperty then you have a write-only property. You will not be able to use that property in an attribute selector (as shown above) but you can always set a new value to the property in a ruleset.

Example:

```
public class SomeClass {
   @NiftyStyleProperty(name = "foo")
   public void setFoo(String value) { ... }
}
```

and use it like so in a CSS file

```
* {
  foo: bar;
}
```