Read this Page first to decide if Nifty really matches your requirements.

## Nifty Summary

Nifty GUI is a Java Library that supports the building of interactive user interfaces for games or similar applications. It utilizes lwjgl for OpenGL rendering. The configuration of the GUI is stored in xml files with little supporting Java code. In short Nifty helps you to layout stuff, display it in a cool way and interact with it :)

## Nifty Core

Nifty is a Tool! Nifty was never meant to be a standard GUI Toolkit like AWT, SWT or Swing that only give you a standard set of controls, dialogs and popups. This does not mean that you can't build complex interfaces with Nifty or that controls, dialogs and popups are missing. No. It just means that you are not restricted to a set of standard controls. You can build your own! :)

I think of Nifty as a Helper. A Tool that helps you to display elements in a fancy kinda way on the screen. Games for instance are very individual with a distinct theme or look'n'feel. Did you ever play a current console game? Some racing game with some fancy menus? Or take a look at the user interface, ingame GUI or the menu of UT3 and compare that to the GUI of like Gears of Wars. What do you notice?

They all have the same basic principles for input, for selecting and yes, even for animation BUT they all look quite different!

What I want to do with Nifty is just that: Create a framework that does all the hard work for you but gives you as much creative freedom as you need on the other hand.

For instance a Text Inputfield with all the selection, cut'n'paste support and so on is not easy to do. Adding effects to make things fly around on the screen or fade in and out or in general make things look nifty :) is not easy to do too.

**Nifty is supposed to do the hard work for you!**

How you apply Nifty. How you make it look is really up to you. Nifty can help you with building but the design choices are yours!

This is the basic idea!

## Basic Mechanism

The bare bones of Nifty are the Xml-Elements `<image>`, `<panel>` and `<text>`. At the moment Nifty really consists of those elements. Everything else like input controls (Textfield-Controls, Buttons, Popups etc) are really just a combination of those basic elements.

And you can create your own controls from simply combining `<image>`, `<panel>` and `<text>` elements too.