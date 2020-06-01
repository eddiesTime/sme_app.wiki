##### Contents of the Section

  - [Introduction](#introduction)
  - [Definition](#definition)
  - [Principle of Lifting State Up](#principle-of-lifting-state-up)

## Introduction

This part will cover state management and introduce the fundamental
principle that is used to manage state in Flutter.

## Definition

State management in Flutter is the management of application state
changes and making it accessible. This state is used by multiple widgets
and has to be consistent throughout the application so that no error as
a result of deferred state can occur. Furthermore, since Flutter has a
unidirectional data flow from the root of the widget tree down to its
children, how does the ancestor widget holding the application state can
be notified about state changes inside a child widget?

*So how do you access application state from inside our widgets?*

The application state can be accessed by handing it down the widget
tree. But the problem is, *how do you pass data the other way around to
an ancestor?* Furthermore, *how do different widgets from different
subtrees get access to the same data?* That is where the principle of
`Lifting-State-Up` comes into play.

## Principle of Lifting State Up

The principle of lifting-state-up describes that you have to find the
lowest common ancestor of two widgets that need access to the state and
pass the state down from this ancestor.

Furthermore, this principle is being used in any state management
solution you will find.

That finishes [Chapter 1 - Prerequisites](https://github.com/eddiesTime/sme_app/wiki/100-prerequisites). The next
chapter will cover my [methodology](https://github.com/eddiesTime/sme_app/wiki/200-methodology)

<p align="right">
<a href="https://github.com/eddiesTime/sme_app/wiki/200-Methodology">Next Chapter: Methodology ></a>
</p>

<p align="center">
<a href="https://github.com/eddiesTime/sme_app/wiki/140-State-Management">Back to Top</a>
</p>