### Table of Contents
- [Standard Controls](#standard-controls)
- [Standard Panel Styles](#standard-panel-styles)
- [General Usage](#general-usage)
- [EventBus Notifications](#eventbus-notifications)
- [Example Project](#example-project)

### Standard Controls

| Name             | Example                                         |
| ---------------- | ----------------------------------------------- |
| [[Button]]       | [[/images/Standard-controls-button.png]]        |
| [[Chat Control]] | [[/images/Standard-controls-chat.png]]          |
| [[CheckBox]]     | [[/images/Standard-controls-checkbox.png]]      |
| [[Console]]      | [[/images/Standard-controls-console.png]]       |
| [[Drag'n'Drop]]  | [[/images/Standard-controls-drag-and-drop.png]] |
| [[DropDown]]     | [[/images/Standard-controls-dropdown.png]]      |
| [[ImageSelect]]  | [[/images/Standard-controls-imageselect.png]]   |
| [[Label]]        | [[/images/Standard-controls-label.png]]         |
| [[ListBox]]      | [[/images/Standard-controls-listbox.png]]       |
| [[Menu]]         | [[/images/Standard-controls-menu.png]]          |
| [[Radiobutton]]  | [[/images/Standard-controls-radiobutton.png]]   |
| [[Scrollbar]]    | [[/images/Standard-controls-scrollbar.png]]     |
| [[ScrollPanel]]  | [[/images/Standard-controls-scrollpanel.png]]   |
| [[Slider]]       | [[/images/Standard-controls-slider.png]]        |
| [[Tabs]]         | [[/images/Standard-controls-tabs.png]]          |
| [[TextField]]    | [[/images/Standard-controls-textfield.png]]     |
| [[TreeBox]]      |                                                 |
| [[Window]]       | [[/images/Standard-controls-window.png]]        |

### Standard Panel Styles

Besides these real controls the default style file (nifty-style-black-<version>.jar) provides some additional styles for you to use. These are summarized in the following table.

| Name                              | Example                                   | Description                                                                                                                                               |
| --------------------------------- | ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| style="nifty-panel"               | [[/images/Nifty-panel.png]]               | A Style you can add to any panel to add a nifty background image to the panel."<panel style="nifty-panel" childLayout="center" width="30%" height="20%">" |
| style="nifty-panel-no-shadow"     | [[/images/Nifty-panel-no-shadow.png]]     | The same as the nifty-panel Style but without the shadow. <panel style="nifty-panel-no-shadow" childLayout="center" width="30%" height="20%">             |
| style="nifty-panel-red"           | [[/images/Nifty-panel-red.png]]           | The nifty-examples project uses this Style for popup dialogs. <panel style="nifty-panel-red" childLayout="center" width="30%" height="20%">               |
| style="nifty-panel-red-no-shadow" | [[/images/Nifty-panel-red-no-shadow.png]] | The same as the nifty-panel-red Style but without the shadow. <panel style="nifty-panel-red-no-shadow" childLayout="center" width="30%" height="20%">     |
| style="nifty-panel-simple"        | [[/images/Nifty-panel-simple.png]]        | A simple grey panel background. <panel style="nifty-panel-simple" childLayout="center" width="30%" height="20%">                                          |
| style="nifty-panel-bright"        | [[/images/Nifty-panel-bright.png]]        | A simple panel background that uses a light grey background gradient. <panel style="nifty-panel-bright" childLayout="center" width="30%" height="20%">    |

### General Usage

Each standard control implements a unique interface that extends the [NiftyControl](https://github.com/void256/nifty-gui/blob/1.4/nifty-core/src/main/java/de/lessvoid/nifty/controls/NiftyControl.java) interface. This unique interface can be accessed with the following method from the [Screen](https://github.com/void256/nifty-gui/blob/1.4/nifty-core/src/main/java/de/lessvoid/nifty/screen/Screen.java) class:

```java
public class Screen {
  ...
  public <T extends NiftyControl> T findNiftyControl(final String elementName, final Class <T> requestedControlClass);
  ...
} 
```

and on the Element class:

```java
public class Element {
  ...
  public <T extends NiftyControl> T getNiftyControl(final Class <T> requestedControlClass);
  ...
} 
```

### EventBus Notifications

The EventBus mechanism favors loose coupling between Nifty (as the creator of events) and your application (as the receiver of the events) using a publish/subscribe mechanism. Nifty publishes events to some “global” EventBus.  Your application subscribes to the events on the EventBus that it is interested in.

What sounds not very different from the standard Listener pattern at first is in fact a great improvement. There is only a dependency on the EventBus and not between the actual objects that communicate. This helps to decouple the objects from one another. Nifty does not need to know who will receive the event in the end. It just creates the event and publishes it on the EventBus and everybody interested in it will be notified.  

Nifty uses the [EventBus Project](http://eventbus.org/) for this. The project is available as open source under the Apache License, Version 2.0. It’s only 80 KB in size, so it should not hurt the download/memory footprint of Nifty that much.

You subscribe to the EventBus using the id of the element as the topic. To make this process even easier, you can use a special annotation for this. Here is an example:

```java
/**
 * This event handler is directly listening to the ListBoxSelectionChangedEvent that is generated when
 * the ListBox selection is changed. This method is subscribed to the ListBox with the id="listBox".
 */
@NiftyEventSubscriber(id="listBox")
public void onListBoxSelectionChanged(final String id, final ListBoxSelectionChangedEvent<JustAnExampleModelClass> event) {
  // In here we can use the given event to access the new selection.
  // event.getSelection(); ...
} 
```

It's even possible to use a regular expression to specify the Nifty ids you want to receive events for:

```java
/**
 * This is an example how we could use a regular expression to select the elements we're interested in.
 * In this example all of our CheckBox IDs end with "CheckBox".
 *
 * This method will be called for all elements with matching IDs.
 */
@NiftyEventSubscriber(pattern=".*CheckBox")
public void onAllCheckBoxChanged(final String id, final CheckBoxStateChangedEvent event) {
  // Do something in here (called for all CheckBoxes)...
} 
```

Using the [@NiftyEventSubscriber](https://github.com/void256/nifty-gui/blob/1.4/nifty-core/src/main/java/de/lessvoid/nifty/NiftyEventSubscriber.java) annotation is directly and automatically supported in all [ScreenController](https://github.com/void256/nifty-gui/blob/1.4/nifty-core/src/main/java/de/lessvoid/nifty/screen/ScreenController.java) and [Controller](https://github.com/void256/nifty-gui/blob/1.4/nifty-core/src/main/java/de/lessvoid/nifty/controls/Controller.java) implementation. This means all you need to do to add an Eventlistener in such classes is to annotate a method with the NiftyEventSubscriber annotations and that's all. Nifty will automatically subscribe/unsubscribe all matching methods for you.  

On the other hand it is possible to use the [@NiftyEventSubscriber](https://github.com/void256/nifty-gui/blob/1.4/nifty-core/src/main/java/de/lessvoid/nifty/NiftyEventSubscriber.java) annotations on any method in any object. There is just one additional step involved. You'll need to call the static ```process``` method in [NiftyEventAnnotationProcessor.java](https://github.com/void256/nifty-gui/blob/1.4/nifty-core/src/main/java/de/lessvoid/nifty/NiftyEventAnnotationProcessor.java) with your Object as the parameter. Nifty will scan the given Object for all [@NiftyEventSubscriber](https://github.com/void256/nifty-gui/blob/1.4/nifty-core/src/main/java/de/lessvoid/nifty/NiftyEventSubscriber.java) annotations and subscribe them with the EventBus. If you don't need the event handler anymore you should call the static ```unprocess``` method in [NiftyEventAnnotationProcessor.java](https://github.com/void256/nifty-gui/blob/1.4/nifty-core/src/main/java/de/lessvoid/nifty/NiftyEventAnnotationProcessor.java) to unsubscribe all methods again.

There is yet another method to subscribe/unsubscribe for Nifty events that is not using annotations. The ```subscribe``` method in [Nifty.java](https://github.com/void256/nifty-gui/blob/1.4/nifty-core/src/main/java/de/lessvoid/nifty/Nifty.java) can be used to directly subscribe a "org.bushe.swing.event.EventTopicSubscriber" implementation for a given [Screen](https://github.com/void256/nifty-gui/blob/1.4/nifty-core/src/main/java/de/lessvoid/nifty/screen/Screen.java), element id and specific [NiftyEvent](https://github.com/void256/nifty-gui/blob/1.4/nifty-core/src/main/java/de/lessvoid/nifty/NiftyEvent.java) implementation. There is an ```unsubscribe``` method available there as well to unsubscribe the EventTopicSubscriber.  

### Example Project

A complete example project that demonstrates the standard controls and the EventBus mechanism is available here:

[ControlsDemo.java](https://github.com/void256/nifty-gui/blob/1.4/nifty-examples/src/main/java/de/lessvoid/nifty/examples/defaultcontrols/ControlsDemo.java)
