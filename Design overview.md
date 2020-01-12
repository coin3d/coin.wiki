You are here: [Home](Home) → [Documentation](Documentation) → [Mac information page](Mac%20information%20page) → [Sc21](Sc21) → Design overview

# Design overview

This document is based on the notes for the TechTalk we held at the
SIGGRAPH conference in Los Angeles. You can download the slides
[here](TechTalk.pdf) if you like.

State of the Union

Sc21 is a Mac OS X framework, written in Objective-C++, for the
integration of Coin with Cocoa. (If you are new to Cocoa and
Objective-C++, [here](Cocoa%20in%202%20Minutes) is a short description.)

The following image shows how Sc21 fits into the system:

![](stateoftheunion.png)

Model - View - Controller

Objective-C's dynamic nature makes it possible to split programs into
components that pass messages to each other at runtime, but are not
dependent on each other in any other way. A widely used approach is the
Model-View-Controller design; Sc21 also uses this design pattern.

The minimum number of elements required in an Sc21 application are

1.  the model/scene to render: [SCSceneGraph](Base%20classes)
2.  the view in which to render: an object conforming to the [SCDrawable](Base%20classes) protocol
3.  the controller doing the actual rendering: [SCController](Base%20classes)

In addition, most useful applications require some user interaction:
Event processing is done by an event handler (or actually, an
event handler chain; see [eventhandling](Eventhandling)).
