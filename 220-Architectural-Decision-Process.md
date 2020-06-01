##### Contents of the Section

  - [Introduction](#introduction)
  - [Clean Architecture](#clean-architecture)
  - [Domain-Driven-Design](#domain-driven-design)

## Introduction

This section will include the architectural decision process I took to find an architecture that fits my needs. It will cover Clean Architecture and Domain-Driven Design.

## Clean Architecture

The first architecture I looked at is *Clean Architecture* by Uncle Bob
\[23\].

In Uncle Bob’s clean architecture, he shows the benefits of clean
architecture where the focus is on use cases, the central business goals
of the application.

He applied the principle of decoupling (orthogonality) with two
concepts: *(1) the dependency rule, and (2) the principle of dependency
inversion.*

The first concept states that source code dependencies are only allowed
from outer layers to inner layers. The concept of dependency inversion
introduces the use of interfaces on each layer to enable cross-layer
communication with the principle of contracts \[22\].

Uncle Bob’s clean architecture can be seen in *Figure 26*:

| 📕  | Contract | A contract in programming is a definition of methods and attributes that everyone who wants to use mentioned methods and attributes has to follow. A contract does not more or less than what is written in it. |
| :------------: | :------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |

In software development, an example of a contract is an *interface*.

| ![Clean Architecture](https://i.imgur.com/moPHCbt.png) |
| :----------------------------------------------------: |
|      *Figure 26: Clean Architecture by Uncle Bob*      |

With this onion architecture, he highlights the importance of the
*separation of concerns*
[\[17\]](http://nalexn.github.io/separation-of-concerns/).

The business logic represents the core of the onion, and the outer layer
represents details. Following the separation of the business logic in
your system allows you to be flexible when it comes to adding details.
Uncle Bob describes IO-Devices, databases, etc. as details which are not
relevant for the business rules. Furthermore, frameworks are tools that
can help you with the development of your application and are,
therefore, details.

Uncle Bob points out a problem in the creational context of a software
application. The problem is that when it comes to developing an app, the
tools we use, like Ruby, take away the focus of the most crucial thing
in software development, the business rules. Furthermore, they take away
how we architect our software.

If we take a look at state management in Flutter, we can assume that
state management solutions, e.g., Redux, are only details added on top
of the core business logic.

This problem is also addressed by *Domain-Driven-Design* (DDD). “The
developers are too wrapped up with technology and trying to solve
problems using technology rather than careful thought and design. This
leads developers to constantly chase after new ‘shiny objects,’ which
are the latest fads in technology” \[24\].

I’ve decided to take a look into DDD when recognizing the same problem
when it comes to state management in Flutter.

## Domain-Driven-Design

DDD is the second approach I took to plan my software example. It led me
to the Flutter Europe 2020 conference talk about *Strategic
Domain-Driven-Design* by Majid
Hajian [\[25\]](https://www.youtube.com/watch?v=lGv6KV5u75k&t=2260s). He
proposes an architecture based on the principles of DDD. In his talk, he
emphasizes the advantages of Domain-Driven-Design and how it can be used
to build scalable and maintainable software. During his architecture
presentation, he pointed out that at the layer where BLoC (Business
Logic Component) was used as a state management solution, any other SMS
can be used instead and how easily refactoring the aftermath will be.

This ease of changeability is what I was looking for.

<p align="right">
<a href="https://github.com/eddiesTime/sme_app/wiki/230-Domain-Driven-Design">Next Section: Domain-Driven-Design ></a>
</p>

<p align="center">
<a href="https://github.com/eddiesTime/sme_app/wiki/220-Architectural-Decision-Process">Back to Top</a>
</p>