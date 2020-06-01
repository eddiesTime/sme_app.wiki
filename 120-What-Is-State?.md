##### Contents of the Section

  - [Introduction](#introduction)
  - [Definitions](#definitions)
  - [Ephemeral State](#ephemeral-state)
  - [Application State](#application-state)
  - [Decision Help](#decision-help)

## Introduction

This section will cover what state in Flutter is. All the information in
this section is taken from the official Flutter documentation.

To start this section, let’s take a look at the official definition of
state in Flutter.

## Definitions

| 📕  | State | Whatever data you need in order to rebuild your UI at any moment in time [\[15\]](https://flutter.dev/docs/development/data-and-backend/state-mgmt/ephemeral-vs-app) |
| :------------: | :---: | :------------------------------------------------------------------------------ |

To emphasize its relevance in Flutter, I want to remind you about how
Flutter builds its UI with *Figure 01*:

|                                         ![Equation](https://i.imgur.com/DoY8u5y.png)                                         |
| :--------------------------------------------------------------------------------------------------------------------------: |
| *Figure 01: How Flutter Builds its UI* [\[6\]](https://flutter.dev/docs/development/data-and-backend/state-mgmt/declarative) |

Now let’s dive deeper into state in Flutter. State in Flutter is divided
into ephemeral state and application state.

## Ephemeral State

Ephemeral state is specified as mutable data which is only relevant to
the widget holding this configuration. It is also called local state and
can be implemented using a state object of a stateful widget as seen in
[*It’s All Widgets*](https://github.com/eddiesTime/sme_app/wiki/110-Flutter-under-the-Hood#its-all-widgets).

## Application State

Application state, in contrast to ephemeral state, is data that is
shared by multiple widgets, e.g., user data.

## Decision Help

When working with state in Flutter, there is no clear-cut rule about
which type of state you should use. The documentation contains a
decision help when it comes to deciding which type of state you should
use, as shown in *Figure 19*:

| ![Decision Help](https://i.imgur.com/5ifKgCM.png) |
| :-----------------------------------------------: |
|            *Figure 19: Decision Help*             |

Don’t worry too much about what kind of state to use, since it most
definitely will change over time and you can change it afterward.

That part covers the part about state in Flutter. The next part will
include how Flutter reacts to state changes internally.

<p align="right">
<a href="https://github.com/eddiesTime/sme_app/wiki/130-How-Does-Flutter-React-to-State-Changes%3F">Next Section: How Does Flutter React to State Changes? ></a>
</p>

<p align="center">
<a href="https://github.com/eddiesTime/sme_app/wiki/120-What-Is-State%3F">Back to Top</a>
</p>