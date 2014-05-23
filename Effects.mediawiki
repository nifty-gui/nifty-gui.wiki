= Standard Effect Parameters =

The following table describes all standard parameters that are available for all effects.

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width: 90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| startDelay
| ms
| 0
| Whenever an effect gets active it immediately is being applied (startDelay="0"). Sometimes you want to delay the effect a bit to synchronize it to other effects or simply to pause. In this case you can set the "startDelay" attribute to some integer value that represents time in ms to delay the effect start.
|- valign="top"
| length
| ms
| 1000
| How long the effect is being applied depends on its "length" attribute. The standard value is one second (length="1000"). You can even set this value to "infinite" (length="infinite") so that the effects never ends.
|- valign="top"
| oneShot
| boolean
| false
| If you want an effect to only run once when it gets activated you should set "oneShot=true".
|- valign="top"
| timeType
| values:
"infinite",
"linear",
"exp"
| linear
| Time in Nifty is only by default "linear". For special effects you can also use "exp" time which calculates <math>time^{value}</math>. For instance when you set the "factor" attribute to 2 this would mean <math>time^2</math>.<br><br>You can achieve infinite effects setting timeType="infinite" too. This is the same as setting length="infinite" tho.  
|- valign="top"
| factor
| number
| 1
| When using timeType="exp" you can use the "factor" attribute so specify the factor, f.i. factor="1.5" would calculate <math>time^{1.5}</math>
|- valign="top"
| inherit
| boolean
| false
| Determines if the effect is only being applied to the element that contains the effect (inherit="false") or if the effect is applied to all child elements too (inherit="true"). For example a "move" effect with inherit="true" would also move all child elements. 
|- valign="top"
| post
| boolean
| false
| Effects are applied before an element is rendered (post="false"). This way the effect can modify some state, f.i. the current alpha and when the element gets rendered this modified state is applied. There are however effects that are better applied after the element is rendered. A perfect example would be a color overlay. This effects should be applied after the element is rendered (post="true")
|- valign="top"
| overlay
| boolean
| false
| The "overlay" Attributes is used to render an effect after all child elements are rendered. If you would use a "post" effect, the effect would be applied after the element has been rendered but before the child elements are rendered. So f.i. an "imageOverlay" effect would be overwritten by child elements. With "overlay=true" you can add special effects after the element and the children have been rendered.
|- valign="top"
| alternateEnable
| String
| null
| This is a very powerful attribute. You can attach a tag to an effect and tell nifty that this effect is only enabled when the tag you set matches the alternateKey you set for the whole screen. When you start a Screen within java there is an option to set this tag. Nifty will filter all effects that match this tag and will activate the effect only when the tags match.
|- valign="top"
| alternateDisable
| String
| null
| This works the same as "alternateEnable" but disables the effect when the tag set on the effect matches the global tag.
|- valign="top"
| onStartEffect
| callback
| null
| For special effects you can attach a callback to the effect that is executed when the effect is about to be started. The callback is resolved with the current ScreenController.
|- valign="top"
| onEndEffect
| callback
| null
| For special effects you can attach a callback to the effect that is executed when the effect has ended. The callback is resolved with the current ScreenController.
|- valign="top"
| neverStopRendering
| boolean
| false
| Keep rendering this effect even when it's actual effect time is over.
|}

= Effect Reference =

== alphaHide ==

Class: de.lessvoid.nifty.effects.impl.AlphaHide

'''Description'''

This effect changes the alpha to #00 as long as the effect is active and sets the alpha back to white (#ff) when the effect ends. You can use this effect to alpha hide elements which means that the elements are still being rendered but are not visible as long as the effect is active. 

'''Parameter'''

NONE


== autoScroll ==

Class: de.lessvoid.nifty.effects.impl.AutoScroll

'''Description'''

This effect moves the element it is attached to vertical. The movement is constant and begins from the given start value and continues to the given end value. This has been used for instance in the endscroller in the nifty examples project.

'''Parameter'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width: 90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| start
| int
| 0
| The start value to scroll from.
|- valign="top"
| end
| int
| 0
| The end value to scroll to.
|}


== blendMode ==

Class: de.lessvoid.nifty.effects.impl.BlendMode

'''Description'''

This effect changes the current blend mode. It supports blend and multiply.

'''Parameter'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width: 90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| blendMode
| "blend" or "multiply"
| null
| The blend mode.
|}


== border ==

Class: de.lessvoid.nifty.effects.impl.Border

'''Description'''

This effect effect draws a rectangle border around the given element. You can configure the color and the width.

'''Parameter'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width: 90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| color
| Color
| "#ffff"
| The border color to draw the border in. Multiple Values are possible (Nifty 1.3): one value: [applied to left, right, top and bottom], two values: [top and bottom], [left and right], three values: [top], [left and right], [bottom], four values:  [top], [right], [bottom], [left]
|- valign="top"
| border
| SizeValue
| none - you need to set this
| The borderwidth to draw the border in. This is a SizeValue which means you can use either pixel values: "20px" or percentages: "2%". Percent values are calculated in relation to the elements width. Multiple Values are also possible (Nifty 1.3): one value: [applied to all], two values: [top and bottom], [left and right], three values: [top], [left and right], [bottom], four values:  [top], [right], [bottom], [left]
|}

'''Example (Nifty 1.3)'''

{| style="width:100%"
| <pre><panel id="panel" height="25%" width="35%" align="center" valign="center" backgroundColor="#f60f">
  <effect>
    <onActive name="border" border="1px,5px,10px,20px" color="#ffff,#f00f,#0f0f,#00ff" timeType="infinite"/>
  </effect>
</panel></pre>
| [[/images/effect-border-example.png]]
|}

== changeFont ==

Class: de.lessvoid.nifty.effects.impl.ChangeFont

'''Description'''

Changes the current Font. When used as a pre-Effect for a text element you can override the font that is used for rendering of the text element.

'''Parameter'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width: 90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| font
| String
| null
| new font to use
|}

== changeImage ==

Class: de.lessvoid.nifty.effects.impl.ChangeImage

'''Description'''

Changes the current Image to active for the duration of the effect and then back to inactive at the end.

'''Parameter'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width: 90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| active
| String
| null
| The image (or backgroundImage) to use while the effect is active
|- 
| inactive
| String
| null
| The image (or backgroundImage) to use once the effect completes
|- 
| imageMode
| String
| null
| The imageMode to use for the two images
|}

== clip ==

Class: de.lessvoid.nifty.effects.impl.Clip

'''Description'''

When this effect is added to an element a clip rectangle is being enabled of the element size. Everything outside of element.width, element.height is not drawn anymore.

'''Parameter'''

None


== colorBar ==

Class: de.lessvoid.nifty.effects.impl.ColorBar

'''Description'''

This just renders a rectangle of the given color before the element (when used as a pre-effect) or above the element (when used as a post-effect). This effect can be used in onHover effects too. When used in onHover the color is multiplied by the normalized falloff value. This value is 1.0 whe the mouse hovers exactly in the middle of the element and is 0.0 outside of the element. When used as a regular none onHover effect the given color is used as is.

The width parameter can be used to make the colorBar extend over the element width. If you have for instance an element that is 50px width and you set the width parameter to 100px you get a colorBar that is centered above the element and is 100px width. This means it overlaps 25px on each side.

If the width parameter is not set the colorBar is drawn exactly the size of the element.

'''Parameter'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width: 90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| color
| Color
| #ffffffff
| color to draw color bar in
|- valign="top"
| width
| SizeValue
| null
| width to draw the colorBar
|}


== colorPulsate ==

Class: de.lessvoid.nifty.effects.impl.ColorPulsate

'''Description'''

This effect changes the current render color smootly from the given startColor to the endColor. Using this as a pre-effect can smoothly animate the color of anything that is rendered after the effect is applied. You can control the time, the interpolation and the colors.

Hint: Using the same color as start- and endColor with different alpha values can smootly fade in and out elements! :)

'''Parameter'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width: 90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| startColor
| Color
| #00000000
| startColor to animate from
|- valign="top"
| endColor
| Color
| #ffffffff
| endColor to animate to
|- valign='top'
| pulsateType
| String ("sin" or "rectangle")
| sin
|- valign='top'
| period
| ms
| 1000
| time period to start over
|- valign='top'
| cycle (only for pulsateType="sin" supported, for "rectangle" cycle is always true)
| boolean ("true" or "false")
| true
| cycle the sinus pulsator and start over (when true) or if the value will go straigt to 1.0 after half of the period
|}


== fade ==

Class: de.lessvoid.nifty.effects.impl.Fade

'''Description'''

Interpolate the given alpha values from the start to the end value. Perfectly suited for fading elements in.

'''Parameter'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width: 90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| start
| Alpha
| null
| Alpha value to start from (for instance #00)
|- valign="top"
| end
| Alpha
| null
| Alpha value to end (for instance #ff)
|}


== focus ==

Class: de.lessvoid.nifty.effects.impl.Focus

'''Description'''

The Focus effect sets the keyboard focus to the element when the effect is activated. You could for instance add the "focus" effect as "onHover" to an element to automatically set the keyboard focus to this element whenever the mouse hovers over the element (<onHover name="focus"/>).

There is also a targetElement parameter available. With this you can set the focus of some other element whenever this elements focus effect gets activated.

'''Parameter'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width: 90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| targetElement
| String
| null
| Target Element to set focus when the effect gets activated. If not set (default) this means the current element gets the focus.
|}


== hide ==

Class: de.lessvoid.nifty.effects.impl.Hide

'''Description'''

The Hide effect hides the element the effect is attached to or the targetElement if one is given.

'''Parameter'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width: 90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| targetElement
| String
| null
| Target Element to hide when the effect gets activated. If not set (default) this means the current element will be hidden.
|}


'''Example'''

This Example creates two small rectangles. The black one has the hide effect attached to the onHover effect and the white one has the show effect attached as onHover effect. Both effects are used with targetElement="logo". With this setup the logo is hidden when the mouse hovers the black rectangle and is shown when hovering the white rectangle.

{| style="width:100%"
| <pre><panel height="50%" width="50%" childLayout="vertical" align="center" valign="center" backgroundColor="#800f">
  <panel height="10%" width="10%" align="center" valign="top" backgroundColor="#000f" visibleToMouse="true">
    <effect><onHover name="hide" targetElement="logo" /></effect>
  </panel>
  <panel height="10%" width="10%" align="center" valign="top" backgroundColor="#ffff" visibleToMouse="true">
    <effect><onHover name="show" targetElement="logo" /></effect>
  </panel>
  <image id="logo" filename="intro-logo.png" align="center" valign="bottom" />
</panel>
</pre>
| [[/images/effect-showhide.gif]]
|}


== hint (Nifty 1.3) ==

Class: de.lessvoid.nifty.effects.impl.Hint

'''Description'''

The hint effect will display a hint over the element it is attached too that will follow the mouse and will be removed when the mouse leaves the element again. Technically the hint effect will dynamically add a layer to the current screen that will be shown when the hint is active. This layer will contain a control that represents the actual hint display. This way you can customize the look of the hint providing your own control.


'''Parameter'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width:90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| hintDelay
| ms
| 0
| The delay time before the hint will be shown. This is the amount of time that the mouse needs to be standing still. The default value of 0 will immediately show the hint. 
|- valign="top"
| hintText
| String
| "hint: add a 'hintText' attribute to the hint effect :)"
| The actual hint text to show.
|- valign="top"
| hintControl
| String
| nifty-default-hint
| The hint effect will display this control. When you omit this parameter a default control ("nifty-default-hint") will be used that only consists of a panel containing a text element. Please note: This control will always be added to a layer with absolute position layout and the hintText will be applied by setting a parameter "hintText" for the control. So you should have a text element somewhere in your control with the parameter text="$hintText".
|- valign="top"
| hintStyle
| String
| null
| You can specify another style to be applied to the hintControl. If you omit this parameter then the control is used as is probably using its default style-
|- valign="top"
| offsetX
| "center", "left", "right", "pixel value"
| "0"
| When you're using a custom hint style that is not attached to the mouse cursor then you can specify the x offset relative to the element x position. You can specify one of the values "center", "left", "right" to auto align the hint or you can specify a pixel value like "20". This value is always calculated relative to the element position.
|- valign="top"
| offsetY
| "center", "top", "bottom", "pixel value"
| "0"
| When you're using a custom hint style that is not attached to the mouse cursor then you can specify the y offset relative to the element y position. You can specify one of the values "center", "top", "bottom" to auto align the hint or you can specify a pixel value like "20". This value is always calculated relative to the element position.
|}


'''Please note: When using the default values for hintControl and hintStyle then you'll need to add the nifty-default-controls as well as the nifty-style-black to your project.'''


'''Example'''

This example will show the default hint when you keep the mouse still for 1 second and displays "Hello World" as the hintText.

{| style="width:100%"
| <pre><element id="someelement" ...>
  <effect>
    <onHover name="hint" hintText="Hello World" hintDelay="1000" />
  </effect>
</element></pre>
| 
|}

== imageOverlay ==

Class: de.lessvoid.nifty.effects.impl.ImageOverlay

'''Description'''

TODO

'''Parameter'''

TODO


== imageOverlayPulsate ==

Class: de.lessvoid.nifty.effects.impl.ImageOverlayPulsate

'''Description'''

TODO

'''Parameter'''

TODO


== imageSize ==

Class: de.lessvoid.nifty.effects.impl.ImageSize

'''Description'''

This effect animates the size of the image it is attached to. The animation progresses linear from the given "startSize" parameter to the given "endSize". Both values are floats with 1.0 representing the original size. As the name of the effect implies it is only appropriate to image elements.

'''Parameter'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width:90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| startSize
| float
| 1.0
| Size to start the resize animation. 1.0 is the original size, 2.0 is the double size and 0.5 is half the size. You can use 0.75321345 if you feel the need to too ;)
|- valign="top"
| endSize
| float
| 2.0
| Size to end resize animation.
|}


'''Example'''

{| style="width:100%"
| <pre><image filename="intro-logo.png" align="center" valign="center">
  <effect>
    <onStartScreen name="imageSize" startSize="0.5" endSize="1.0" />                                      
  </effect>
</image>
</pre>
| [[/images/effect-imagesize.gif]]
|}


'''Parameter (Hover-Mode)'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width:90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| maxSize
| SizeValue
| null
| Maximum Value the Hover Effect changes the default size of the element. The maximum Value is applied when the mouse cursor is directly in the middle of the element.
|}


'''Example (Hover-Mode)'''

{| style="width:100%"
| <pre><image filename="intro-logo.png" align="center" valign="center" visibleToMouse="true">
  <effect>
    <onHover name="imageSize" maxSize="-50%">
      <hover hoverFalloffType="linear" hoverWidth="100%" hoverHeight="100%" hoverFalloffConstraint="vertical" />
    </onHover>
  </effect>
</image></pre>
|[[/images/effect-imagesize-hover.gif]]
|}

== imageSizePulsate ==

Class: de.lessvoid.nifty.effects.impl.ImageSizePulsate

'''Description'''

TODO

'''Parameter'''

TODO


== move ==

Class: de.lessvoid.nifty.effects.impl.Move

'''Description'''

TODO

'''Parameter'''

TODO


== nop ==

Class: de.lessvoid.nifty.effects.impl.Nop

'''Description'''

TODO

'''Parameter'''

TODO


== particle ==

Class: de.lessvoid.nifty.effects.impl.Particle

'''Description'''

TODO

'''Parameter'''

TODO


== playSound ==

Class: de.lessvoid.nifty.effects.impl.PlaySound

'''Description'''

TODO

'''Parameter'''

TODO


== pulsate ==

Class: de.lessvoid.nifty.effects.impl.Pulsate

'''Description'''

TODO

'''Parameter'''

TODO


== remote ==

Class: de.lessvoid.nifty.effects.impl.Remote

'''Description'''

The '''remote''' effect is not an effect in itself. It is used to trigger an effect already attached to a different element.

'''Parameter'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width: 90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| targetElement
| Element
| null
| The Element on which to trigger the effect. In reality, using the id of the element should suffice as Nifty will resolved the name to its Element value.
|- valign="top"
| effectEventId
| EffectEventId
| null
| effectEventId represent one of the defined EffectEventId enum. Those are: onStartScreen, onEndScreen,
onFocus, onGetFocus, onLostFocus, onClick, onHover, onStartHover, onEndHover, onActive, onCustom, onHide, onShow, onEnabled, onDisabled
|}

'''Example'''

The following example shows how to pulsate the color of a panel (somePanel) as the mouse cursor would start moving over the second panel (anotherPanel) thus triggering the "onStartHover" and, likewise, would trigger the "onEndHover" as soon as the mouse cursor would move out of the panel.

{| style="width:100%"
| <pre><panel id="somePanel" childLayout="center" width="100%" height="20px" padding="2px" backgroundColor="#333f">
  <effect>
    <onStartHover name="colorPulsate" startColor="#000000ff" endColor="#ffffff80" pulsateType="sin" period="2500" cycle="false" />
    <onEndHover name="colorPulsate" startColor="#ffffff80" endColor="#000000ff" pulsateType="sin" period="2500" cycle="false" />
  </effect>
</panel>

       [then farther in the screen definition]

<panel id="anotherPanel" backgroundColor="#0000" align="center" valign="center" childLayout="center" >
  <effect>
    <onStartHover name="remote" targetElement="somePanel" effectEventId="onStartHover" />
    <onEndHover name="remote" targetElement="somePanel" effectEventId="onEndHover" />
  </effect>
</panel>
</pre>
|}

== renderElement ==

Class: de.lessvoid.nifty.effects.impl.RenderElement

'''Description'''

TODO

'''Parameter'''

TODO


== restoreState ==

Class: de.lessvoid.nifty.effects.impl.RestoreState

'''Description'''

TODO

'''Parameter'''

TODO


== saveState ==

Class: de.lessvoid.nifty.effects.impl.SaveState

'''Description'''

TODO

'''Parameter'''

TODO


== shake ==

Class: de.lessvoid.nifty.effects.impl.Shake

'''Description'''

The '''shake''' effect will shake a given element, or the whole screen, following the criterias specified in the parameters.

'''Parameters'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width: 90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| distance
| float
| 10.0
| The ''distance'' parameter defines the maximum distance in pixels that the element might shake on all sides from its original position on the screen.
|- valign="top"
| global
| boolean
| true
| The ''global'' parameter tells Nifty if all the elements on the screen should be shaken. If ''global'' is true, each element is shaken independently from each other on all sides.
|}

'''Example'''

The following example shows a panel that would '''shake''' when that panel would be clicked on by up to 5 pixels on each direction repetitively for a randomized (short) time.

{| style="width:100%"
| <pre><panel id="panel" height="25%" width="25%" align="center" valign="center" backgroundColor="#f60f" childLayout="center" visibleToMouse="true">
    <effect>
        <onClick name="shake" distance="5.0" global="false"/>
    </effect>
    <text id="text" font="Fonts/segoe_UI_semibold_18.fnt" color="#000f" text="Hello World!" align="center" valign="center" />
</panel>
</pre>
|}

'''NOTE'''

As of this writing, '''shake''' seems to have a defect with most events. For now it is confirmed to be working as intended using '''onClick''' and '''onEndHover'''. All events were not tested. It is also known that '''shake''' will provoke a ''Stack Overflow'' when used with the '''remote''' effect. Use judiciously until issues have been fixed.

== show ==

Class: de.lessvoid.nifty.effects.impl.Show

'''Description'''

The Show effect shows the element the effect is attached to or the targetElement if one is given.

'''Parameter'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width: 90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| targetElement
| String
| null
| Target Element to show when the effect gets activated. If not set (default) this means the current element will be shown.
|}


'''Example'''

This Example creates two small rectangles. The black one has the hide effect attached to the onHover effect and the white one has the show effect attached as onHover effect. Both effects are used with targetElement="logo". With this setup the logo is hidden when the mouse hovers the black rectangle and is shown when hovering the white rectangle.

{| style="width:100%"
| <pre><panel height="50%" width="50%" childLayout="vertical" align="center" valign="center" backgroundColor="#800f">
  <panel height="10%" width="10%" align="center" valign="top" backgroundColor="#000f" visibleToMouse="true">
    <effect><onHover name="hide" targetElement="logo" /></effect>
  </panel>
  <panel height="10%" width="10%" align="center" valign="top" backgroundColor="#ffff" visibleToMouse="true">
    <effect><onHover name="show" targetElement="logo" /></effect>
  </panel>
  <image id="logo" filename="intro-logo.png" align="center" valign="bottom" />
</panel>
</pre>
| [[/images/effect-showhide.gif]]
|}


== simpleHint (Nifty 1.3) ==

'''Please note: This effect was called "hint" in Nifty versions prior to 1.3 but has been renamed to "simpleHint" in 1.3!'''

Class: de.lessvoid.nifty.effects.impl.SimpleHint

'''Description'''

The SimpleHint effect expects a Text-Element as its "targetElement" and changes the text of this "targetElement" to the given "hintText" parameter.

'''Parameter'''

{| border="1" cellpadding="5" cellspacing="0" style="border-collapse: collapse; border: 1px solid black; background-color: #eee; width:90%"
|- valign="top" style="background-color: #ddd; font-weight:bold"
| Name
| Datatype
| Default
| Description
|- valign="top"
| targetElement (required)
| Element-Id
| null
| This parameter must contain the Nifty Element id of an <text> element. The "targetElement" text value will be changed when this effect is active.
|- valign="top"
| hintText (required)
| String
| null
| The text value to display on the "targetElement" when this effect is active.
|}


'''Example'''

This example will create an image with the id "hello" and attach the "simpleHint" effect to onHover. When you hover this element with your mouse then the hint effect will be activated, changing the text of the targetElement (a element with the id "hintElement") to the text given in the "hintText" parameter.

{| style="width:100%"
| <pre><image id="hello" filename="intro-logo.png" align="center" valign="center" visibleToMouse="true">
  <effect>
    <onHover name="simpleHint" targetElement="hintElement" hintText="You're hovering the image with id 'hello'" />
  </effect>
</image>
...
<!-- somewhere else on the screen -->
<text id="hintElement" style="base-font" text="This text will be replaced with the hintText" align="center" valign="center"/></pre>
|
|}


== textColor ==

Class: de.lessvoid.nifty.effects.impl.TextColor

'''Description'''

Sets the text color to a specified value

'''Parameter'''

color - the color to set the text to.

== textColorAnimated ==

Class: de.lessvoid.nifty.effects.impl.TextColorAnimated

'''Description'''

Animates the text from one colour to another.

'''Parameter'''

startColor - the Color to start the text from
endColor - the Color to end the text at

== textSize ==

Class: de.lessvoid.nifty.effects.impl.TextSize

'''Description'''

TODO

'''Parameter'''

TODO

== textSizePulsate ==

Class: de.lessvoid.nifty.effects.impl.TextSizePulsate

'''Description'''

TODO

'''Parameter'''

TODO


== updateScrollpanelPositionToDisplayElement ==

Class: de.lessvoid.nifty.effects.impl.UpdateScrollpanelPositionToDisplayElement

'''Description'''

TODO

'''Parameter'''

TODO