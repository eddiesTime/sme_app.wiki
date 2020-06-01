##### Contents of the Section

  - [Introduction](#introduction)
  - [Definitions](#definitions)
  - [It’s All Widgets](#its-all-widgets)
  - [Types of Widgets](#types-of-widgets)
      - [Stateless Widget](#stateless-widget)
      - [Stateful Widget](#stateful-widget)
      - [Inherited Widget](#inherited-widget)

## Introduction

This section covers what Flutter is, what widgets are, and how they work
together.

So, *what is Flutter?*

## Definitions

| 📕  | Flutter | Flutter is Google’s UI toolkit for building beautiful, natively compiled applications for mobile, web, and desktop from a single codebase [\[5\]](https://flutter.dev/) |
| :------------: | :-----: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |

The official Flutter documentation states that Flutter is declarative.

> Flutter builds its user interface to reflect the current state of your
> app
> [\[6\]](https://flutter.dev/docs/development/data-and-backend/state-mgmt/declarative)

Therefore I assume that Flutter follows the declarative programming
paradigm. Declarative programming focuses on specifying the result of an
operation rather than the computational processes it has to do to
achieve the desired outcome \[7\].

Let’s take a look at the theory of declarative programming in practice.

``` dart
void main() => Center(child: Text('Hello World'));
```

*Code snippet 01: Declarative Programming Example*

*Code snippet 01* shows an example of Flutters declarative nature. As
you can see, a `main()` method is declared, which returns a `Center`
widget, which holds a `Text` widget. These declarations are all you need
to tell Flutter to build a text in the center of the screen. No
specification of what it needs to do to get the text to the screen had
to be written.

I have mentioned widgets a couple of times in the previous paragraph. So
let’s take a look at what widgets are in the next part.

## It’s All Widgets

To explain what widgets are and their role in Flutter, I will reference
the official Flutter documentation
[\[8\]](https://flutter.dev/docs/resources/technical-overview).

In Flutter, *everything’s a widget*.

Widgets are the basic building blocks of an application’s *user
interface* (UI). Custom widgets can be composed of smaller widgets, and
the overall *composition* of all widgets represents the UI. Flutter uses
a so-called *widget tree* to handle the relationship of widgets. The
concept of the widget tree helps Flutter to layout the UI. *Figure 01*
is a visualization of how Flutter builds the user interface:

|                                         ![Equation](https://i.imgur.com/DoY8u5y.png)                                         |
| :--------------------------------------------------------------------------------------------------------------------------: |
| *Figure 01: How Flutter Builds its UI* [\[6\]](https://flutter.dev/docs/development/data-and-backend/state-mgmt/declarative) |

Since widgets are the building blocks of the UI, I assume that they
equal the right side of the equation.

They are blueprints for parts of the UI that hold a configuration for a
specific state [\[9\]](https://www.youtube.com/watch?v=wE7khGHVkYY).

Let’s take a look at how Flutter defines widgets:

| 📕  | Widget | A widget is an immutable description of part of a user interface [\[10\]](https://api.flutter.dev/flutter/widgets/Widget-class.html) |
| :------------: | :----: | :----------------------------------------------------------------------------------------------------------------------------------- |

Typically an UI is mutable to reflect changes via, for example, user
interaction. *But how can Flutter reflect changes in the user interface,
when a widget is by definition immutable?* The answer is simple: Flutter
uses different types of widgets with different behavior.

Let’s take a look at the different types of widgets.

## Types of Widgets

Internally, Flutter uses three different types of widgets: *(1)
Stateless Widgets, (2) Stateful Widgets, and (3) Inherited Widgets.*

### Stateless Widget

To explain what a stateless widget is and how it works, I will summarise
the YouTube video “*How to Create Stateless Widgets - Flutter Widgets
101 Ep. 1*” [\[9\]](https://www.youtube.com/watch?v=wE7khGHVkYY). It is
the first video of a great series by the Flutter team explaining the
different types of widgets used by Flutter.

A stateless widget is specified by two concepts: *(1) it has no mutable
state it needs to keep track of and (2) it is composed of children*.

Let’s take a look at the concepts in an example:

``` dart
class MyStatelessWidget extends StatelessWidget {
  const MyStatelessWidget(this._title);
  final String _title;

  @override
  Widget build(BuildContext context) {
    return Text(_title);
  }
}
```

*Code snippet 02: MyStatelessWidget Example*

The data `_title` that is held by the widget reflects the first concept.
It is declared as `final` which means that the attribute can not be
changed after it has been initialized.

The `build()` method reflects the second concept. This method has to
return at least one widget, which in this example is a text widget.

If you want Flutter to use this widget, you have to either declare it as
the root of the `Widget Tree` or as part of a composition. The following
code snippet shows the latter:

``` dart
...
    return Center(child: MyStatelessWidget('Hello World'));
...
```

*Code snippet 03: MyStatelessWidget as Part of a Composition*

When Flutter executes *code snippet 03*, it mounts the `Center` widget
to the widget tree. Then it call its `createElement()` method
[\[11\]](https://api.flutter.dev/flutter/widgets/StatelessWidget/createElement.html).

``` dart
...
  @override
  StatelessElement createElement() => StatelessElement(this);
...
```

*Code snippet 04: CreateElement() Method
[\[11\]](https://api.flutter.dev/flutter/widgets/StatelessWidget/createElement.html)*

In reaction to the `createElement()` method Flutter mounts the
`StatelessElement` onto the `Element Tree`. I will explain what the
element tree is later in the section: [*How does Flutter react to state
changes?*](https://github.com/eddiesTime/sme_app/wiki/130-How-Does-Flutter-React-to-State-Changes%3F). For now,
please bear with me.

After the `StatelessElement` has been mounted, it asks its referenced
`Stateless Widget`, in this case, the `Center` widget, to execute its
`build()` method to build its children. The children, in this case, are
only one child - `MyStatelessWidget`.

So to summarise these steps:

1.  Flutter creates the `Stateless Widget` and mounts it to the widget
    tree.
2.  The widget calls its `createElement()` method.
3.  Flutter mounts the created element onto the element tree.
4.  The created element asks its referenced widget to build its children
    via its `build()` method.

Let’s take a look at how this visualizes for the example in *code
snippet 03*:

First, the stateless widget `Center` gets build and therefore mounted to
the widget tree (*Figure 02*).

| ![Stateless Widget Example](https://i.imgur.com/TtDS96i.jpg) |
| :----------------------------------------------------------: |
|      *Figure 02: Stateless Widget Center Gets Mounted*       |

Then the `createElement()` method of `Center` is called and a
`StatelessElement` is created, and mounted to the element tree (*Figure
03*).

| ![Stateless Widget Example](https://i.imgur.com/PjUWwuq.jpg) |
| :----------------------------------------------------------: |
|          *Figure 03: StatelessElement Gets Mounted*          |

Then `StatelessElement` asks `Center` to build its children. In this
case, `MyStatelessWidget`, which then gets created and mounted to the
widget tree, and every step gets repeated.

| ![Stateless Widget Example](https://i.imgur.com/H1zNKQ2.jpg) |
| :----------------------------------------------------------: |
| *Figure 04: Stateless Widget MyStatelessWidget gets Mounted* |

*Figure 05* Shows the Final Widget and Element Tree for the Example.

| ![Stateless Widget Example](https://i.imgur.com/EkS1VuT.jpg) |
| :----------------------------------------------------------: |
|           *Figure 05: Final Widget & Element Tree*           |

*With Figure 05* this part about the widget type `Stateless Widget` is
finished. *But what if we want to tell Flutter to display a different
text than “*Hello World*”?* This question will be answered in the next
part which introduces the next widget type - `Stateful Widget`.

### Stateful Widget

To explain what a `Stateful Widget` is and how it works, I will
summarise the YouTube video *How Stateful Widgets Are Used Best -
Flutter Widgets 101 Ep. 2*
[\[12\]](https://www.youtube.com/watch?v=AqCMFXEmf3w&t=0s). It is the
second video of a great series by the Flutter team explaining the
different types of widgets used by Flutter.

A `Stateful Widget` by itself is, as all widgets are, *immutable*. It
holds `immutable configurations` and a `createState()` method.

The `createState()` method creates a `State Object`, which contains
mutable configurations and a `build()` method to build the children of
the `Stateful Widget`. The state object is held by the
`StatefulElement`. It is responsible for mutating its state and
notifying Flutter to update the UI to reflect changes whenever the state
of the state object changes. The element holding the state object marks
itself as `dirty` which triggers Flutter to update the UI rebuilding its
children.

The `StatefulElement` marks itself as dirty in two cases: *(1) its
method `setState()` has been called, or (2) the widget, it has been
referencing, has been replaced*.

Let’s take a look at the following example used to explain stateful
widgets in the video:

``` dart
class ItemCounter extends StatefulWidget {
    final String name;

    ItemCounter({this.name});

    @override
    _ItemCounterState createState() => _ItemCounterState();
}

class _ItemCounterState extends State<ItemCounter> {
    int count = 0;

    @override
    Widget build(BuildContext context) {
        return GestureDetector(
            onTap: () {
                setState(() {
                    count++;
                });
            },
            child: Text('${widget.name}: $count'),
        );
    }
}
```

*Code snippet 05: Stateful Widget ItemCounter*

The `ItemCounter` is a stateful widget which contains the immutable
state `name` and a `createState()` method. `_ItemCounterState` is the
state object created by `ItemCounter` which contains the mutable state
`count` and a `build()` method.

Now let’s walk through what happens when Flutter creates `ItemCounter`:

``` dart
    return ItemCounter(name: 'Tom');
```

*Code snippet 06: ItemCounter with String “Tom” Is Set as Parameter Name
Gets Build*

The first thing Flutter does after it builds the widget `ItemCounter` is
to mount it onto the widget tree.

| ![Statelful Widget Example](https://i.imgur.com/eqGJ23O.png) |
| :----------------------------------------------------------: |
|   *Figure 06: ItemCounter Gets Mounted to the Widget Tree*   |

Then the widgets `createElement()` method is being called, which creates
a `StatefulElement` that Flutter mounts onto the element tree.

| ![Statelful Widget Example](https://i.imgur.com/sohHp40.png) |
| :----------------------------------------------------------: |
| *Figure 07: StatefulElement Gets Mounted onto Element Tree*  |

Then the created element asks the `Stateful Widget` to create a `State
Object` it.

| ![Statelful Widget Example](https://i.imgur.com/VGSe2EJ.png) |
| :----------------------------------------------------------: |
|    *Figure 08: State Object created for Stateful Element*    |

Finally, the element uses the state object to build the children of the
widget.

| ![Statelful Widget Example](https://i.imgur.com/Rs3S2lw.png) |
| :----------------------------------------------------------: |
|        *Figure 08: Finished Widget and Element Tree*         |

As you have noticed, the steps to add a widget to the widget & element
tree are the same as for a `Stateless Widget`. Only the state object is
an additional step.

Now let’s take a look at how the widget and element tree react to the
screen being tapped, which calls the `setState()` method as seen in
*code snippet 05*.

When the `setState()` method is called, the callback inside the method
increases the value of `count` from 0 to 1.

| ![Statelful Widget Example](https://i.imgur.com/2QpvHsW.png) |
| :----------------------------------------------------------: |
|              *Figure 09: Count Value Increased*              |

The call of the `setState()` method triggers the `Stateful Widget` to
mark itself as dirty. When an element is marked as dirty, it signals
Flutter to rebuild the widget it is referencing. Since the widget itself
(`ItemCounter`) has not changed, Flutter can reuse this widget to
increase performance. Then Flutter continues the rebuild with the
widget’s children. A new text widget is being created with a count
value of 1.

| ![Statelful Widget Example](https://i.imgur.com/1ge3XR2.png) |
| :----------------------------------------------------------: |
|           *Figure 10: New Child Widget Gets Build*           |

Now since the newly created text widget and the old widget are not the
same, Flutter removes the old text widget and mounts the new text widget
in its place.

| ![Statelful Widget Example](https://i.imgur.com/v1NV0V1.png) |
| :----------------------------------------------------------: |
|           *Figure 11: Child Widget Gets Exchanged*           |

Since the new child widget is of the same `runtimeType` as the old child
widget (widget type text), the `Stateless Element` of the old widget can
be reused.

| ![Statelful Widget Example](https://i.imgur.com/LkfidRC.png) |
| :----------------------------------------------------------: |
|     *Figure 12: Widget & Element Tree Have Been Rebuild*     |

That sums up what happens with the widget and element tree when the
element is marked as dirty via the state object’s `setState()` method.
Now let us take a look at what happens with the trees when the
`ItemCounter` widget gets exchanged.

In this example, the old `ItemCounter` widget gets removed, and a new
`ItemCounter` widget with the `name` attribute *Dan* has been created to
take its place.

| ![Statelful Widget Example](https://i.imgur.com/RvZ5BMB.png) |
| :----------------------------------------------------------: |
|       *Figure 13: Old ItemCounter Widget gets Removed*       |

After the new `ItemCounter` has been mounted to the widget tree, Flutter
walks through the same steps as before. First, it checks the widget type
to decide if it can reuse parts of its element tree. Since it is also of
`runtimeType` `ItemCounter`, the `Stateful Element` can be reused.

|             ![Statelful Widget Example](https://i.imgur.com/RvZ5BMB.png)              |
| :-----------------------------------------------------------------------------------: |
| *Figure 14: New ItemCounter Widget Has Been Mounted and Stateful Element Gets Reused* |

***Note that the state object is also being reused\!***

Then the children are being rebuilt.

| ![Statelful Widget Example](https://i.imgur.com/LV0Kul8.png) |
| :----------------------------------------------------------: |
|   *Figure 15: New ItemCounter Widget’s Children Get Build*   |

The newly built child takes the old child’s place in the widget tree,
and since they are of the same widget type, the `Stateless Element` can
be reused.

|           ![Statelful Widget Example](https://i.imgur.com/y15vpxH.png)           |
| :------------------------------------------------------------------------------: |
| *Figure 16: Widget & Element Tree Have Been Updated with New ItemCounter Widget* |

This sums up how the widget and element tree react to the `ItemCounter`
widget getting exchanged.

In this part, I have covered what a `Stateful Widget` is and how it is
used to update the UI. The next part is about `Inherited Widgets`.

### Inherited Widget

The `Inherited Widget` is the third and last type of widgets I will
cover in this section.

To explain what an inherited widget is and how it works, I will
summarise the YouTube video *Inherited Widgets Explained - Flutter
Widgets 101 Ep. 3*
[\[13\]](https://www.youtube.com/watch?v=Zbm3hjPjQMk&list=PLOU2XLYxmsIJyiwUPCou_OVTpRIn_8UMd&index=4).
It is the third video of a great series by the Flutter team explaining
the different types of widgets used by Flutter.

When working with widgets in Flutter, it can get cumbersome pretty
quickly when a deeply nested child widget needs to access data from an
ancestor. The more widgets are in between the ancestor with the data and
the child that needs to access the data, the more cumbersome it gets as
seen in *Figure 17*.

|                ![Inherited Widget Example](https://i.imgur.com/wFAt9A7.png)                 |
| :-----------------------------------------------------------------------------------------: |
| *Figure 17: Widget Tree where Child that Needs Data from Ancestor and Data Are Highlighted* |

To provide the highlighted child widget with the data of an ancestor,
the data must be passed down through the widgets in between, even though
they may not need access to the data.

That is where `Inherited Widgets` can help. They are widgets that can be
accessed from any descendant in the widget tree, as highlighted in
*Figure 18*.

| ![Inherited Widget Example](https://i.imgur.com/GaoNGIW.png) |
| :----------------------------------------------------------: |
|        *Figure 18: Widget Tree with Inherited Widget*        |

To access the `Inherited Widget`, the `BuildContext` is used.

| 📕  | BuildContext | The build context handles the location of the widget in the tree \[14\] |
| :------------: | :----------: | :---------------------------------------------------------------------- |

An example of an inherited widget you should be familiar with is
`Theme`. Theme as all inherited widgets can be accessed with its static
method `of(context)` as seen in *code snippet 07*:

``` dart
...
    @override
    Widget build(BuildContext context){
    ...
        final ThemeData _theme = Theme.of(context);
    ...
}
```

*Code snippet 07: Example how Theme Can Be Accessed*

<p align="right">
<a href="https://github.com/eddiesTime/sme_app/wiki/120-What-Is-State%3F">Next Section: What Is State? ></a>
</p>

<p align="center">
<a href="https://github.com/eddiesTime/sme_app/wiki/110-Flutter-under-the-Hood">Back to Top</a>
</p>
