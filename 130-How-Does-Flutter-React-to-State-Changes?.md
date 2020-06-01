##### Contents of the Section

  - [Introduction](#introduction)
  - [The Three Core Concepts of
    Flutter](#the-three-core-concepts-of-flutter)
  - [The Three Core Concepts in
    Action](#the-three-core-concepts-in-action)

## Introduction

In the previous part about widgets, I have covered the widget types
stateless widgets and stateful widgets, and how Flutter handles them
with the use of the widget tree and the element tree. That has been the
way Flutter has been working internally in 2018, when the Flutter team
has uploaded the YouTube video series *Widget 101*. Since then, Flutter
has evolved, and so has the way Flutter handles widgets internally. In
2019 during the Google Developer Days China, the Flutter team gave a
talk about how Flutter renders widgets and uploaded it to YouTube.

So to answer the question, “*How does Flutter react to state changes?*”,
I will use the content provided by the video *How Flutter renders
Widgets* from the talk by the Flutter team
[\[16\]](https://www.youtube.com/watch?v=996ZgFRENMs).

## The Three Core Concepts of Flutter

Since 2018 the way Flutter works internally has evolved. Additionally,
to the widget and element tree, Flutter now uses a tree of
**Render-Objects**. These trees are the three core concepts of Flutter.

They are deeply connected, and all have different responsibilities as
seen in *Figure 20*:

| ![The Three Trees](https://i.imgur.com/gzZ6cVw.png) |
| :-------------------------------------------------: |
| *Figure 20: The Three Concept of Trees in Flutter*  |

You will notice a clear separation of concerns
[\[17\]](http://nalexn.github.io/separation-of-concerns/), where each
tree has its job in Flutter.

The `Widget tree` contains widgets that, as mentioned earlier, hold the
configuration for a piece of the UI. Furthermore, a widget “describes
the configuration for an Element”
[\[10\]](https://api.flutter.dev/flutter/widgets/Widget-class.html).

The `Element tree` contains elements that represent an actual piece of
the UI. In Flutter, widgets are the blueprint for an element. Elements
are “an instantiation of a widget at a particular location in the tree”
[\[18\]](https://api.flutter.dev/flutter/widgets/Element-class.html).
They are what the user can see on the UI. Furthermore, the element is
the manager of the UI. It manages the UI by holding a reference to its
widget in the widget tree and render-object in the render-object tree.
Whenever the UI has to be rebuilt, the element handles the communication
with Flutter.

The `Render-Object tree` contains render-objects that handle sizes,
layout, and painting
[\[19\]](https://api.flutter.dev/flutter/widgets/RenderObjectElement-class.html)
of the element on the UI.

I have covered how the widget and element tree react to changes in the
part about [Stateful Widgets](https://github.com/eddiesTime/sme_app/wiki/110-Flutter-under-the-Hood#stateful-widget). Now, let’s take the
example widget `Foo` from *Figure 21* and extend our knowledge to
include the render-object tree.

## The Three Core Concepts in Action

|   ![Foo Example](https://i.imgur.com/LfP2EBW.png)    |
| :--------------------------------------------------: |
| *Figure 21: The Three Trees with Example Widget Foo* |

The first action Flutter takes when the `Foo` widget gets called stays
the same. It creates an element, to be more precise a
`RenderObjectElement`
[\[19\]](https://api.flutter.dev/flutter/widgets/RenderObjectElement-class.html),
in this case, the `FooElement` which the framework mounts to the element
tree. When an element is mounted to the element tree, it asks the widget
to create a render-object, in this case, `RenderFoo`. After `RenderFoo`
has been created, the render-object gets mounted by the framework onto
the render-object tree.

I have covered how Flutter reacts when it builds a part of the UI. Let’s
take a look at how the three trees respond to changes with the next
example:

In this example, I have a `RichText` widget that has been mounted to the
widget tree by the Flutter, and the corresponding element and
render-object as seen in *Figure 22*.

| ![RichText Example](https://i.imgur.com/iG7r4El.png) |
| :--------------------------------------------------: |
|   *Figure 22: The Three Trees when State Changes*    |

The first action that takes place is that a new `RichText` widget gets
created, which is supposed to replace the old `RichText` widget.

| ![RichText Example](https://i.imgur.com/JaVvq9w.png) |
| :--------------------------------------------------: |
|    *Figure 23: New RichText Widget gets Created*     |

At this point, Flutter asks itself if it can reuse parts of the element
and render-object tree. Therefore it uses the widgets `canUpdate()`
method to check if it can reuse these parts.

``` dart
static bool canUpdate(Widget oldWidget, Widget newWidget) {
  return oldWidget.runtimeType == newWidget.runtimeType
      && oldWidget.key == newWidget.key;
}
```

*Code snippet 08: CanUpdate() Method
[\[20\]](https://api.flutter.dev/flutter/widgets/Widget/canUpdate.html)*

Since the old widgets and new widgets `runtimeType` are the same, the
framework can reuse the element and render-object and replaces the old
widget with the new one.

|   ![RichText Example](https://i.imgur.com/HyvRcIJ.png)    |
| :-------------------------------------------------------: |
| *Figure 24: New RichText Widget Replaces the Old Widget.* |

As you’ve learned in [Stateful Widget](https://github.com/eddiesTime/sme_app/wiki/110-Flutter-under-the-Hood#stateful-widget), the element
now marks itself as dirty because the widget it references has been
exchanged.

In response to the change, the element calls the widgets
`updateRenderObject()` method.

``` dart
@protected
void updateRenderObject(BuildContext context, covariant RenderObject renderObject) { }
```

*Code snippet 09: UpdateRenderObject() Method
[\[21\]](https://api.flutter.dev/flutter/widgets/RenderObjectWidget/updateRenderObject.html)*

The render-object gets updated, and the result can be seen in *Figure
25*:

| ![RichText Example](https://i.imgur.com/VmTyHT6.png) |
| :--------------------------------------------------: |
|       *Figure 25: Render-Object Gets Updated.*       |

This example covered the process of a single widget handled by Flutter
with the widget, element, and render-object tree. But don’t worry, it is
the same principle for child widgets.

That covers the part about “*How Flutter renders Widgets*”, and you
should hopefully understand how Flutter works *under the hood*. To
finish up the next and last part of this section will cover what *state
management* is and talk about the basic principle that is used in
Flutter to manage state.

<p align="right">
<a href="https://github.com/eddiesTime/sme_app/wiki/140-State-Management">Next Section: State Management ></a>
</p>

<p align="center">
<a href="https://github.com/eddiesTime/sme_app/wiki/130-How-Does-Flutter-React-to-State-Changes%3F">Back to Top</a>
</p>