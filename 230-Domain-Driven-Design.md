##### Contents of the section

  - [Introduction](#introduction)
  - [Why DDD?](#why-ddd)
  - [Domain-Driven-Design Principles](#domain-driven-design-principles)
      - [Domain](#domain)
      - [Layered Architecture](#layered-architecture)
      - [Ubiquitous Language](#ubiquitous-language)
      - [Entities](#entities)
      - [Factories](#factories)

## Introduction

Domain-Driven-Design (DDD) is a software development approach introduced
by Eric Evans in his book “*Domain-Driven-Design: Tackling Complexity in
the Heart of Software*” \[26\]. DDD is based on the idea that to solve a
problem defining the core domain is of utmost importance. The users of
the software are the people who are familiar with the domain, and the
software is developed to solve a problem they face.

## Why DDD?

Evans answers the question as follows:

> Every software program relates to some activity or interest of its
> user. The heart of software is its ability to solve domain-related
> problems for its user. All other features, vital though they may be,
> support this basic purpose. When the domain is complex, this is a
> difficult task, calling for the concentrated effort of talented and
> skilled people. Developers have to steep themselves in the domain to
> build up knowledge of the business.

He recommends that the best way to do this is to make the software a
reflection of the domain, which creates a ubiquitous language that the
domain experts and developers can use.

## Domain-Driven-Design Principles

In this part, I will reduce the DDD principles to the ones used in the
app.

### Domain

A `domain` is an abstract area that defines a problem that needs to be
solved. It can be composed of smaller subdomains.

### Layered Architecture

DDD recommends using a *four-layered architecture* where the domain
logic is focused on one layer, the domain layer, and not dependent on
another. The other layers are the `infrastructure layer`, the
`application layer`, and the `presentation layer`.

### Ubiquitous Language

DDD refers to the `Ubiquitous language` as a must. The idea is that the
developer and the user need to speak the same language, and the
developers use it when coming up with class names, modules, variables,
etc. This way, the code reads as if a user is speaking.

### Entities

`Entities` are domain objects that are uniquely defined by a unique
identifier, and not by their attributes. They are commonly described as
identities and the building blocks of the domain modeling. To put it in
simpler words: Entities emphasize who they are rather than what they
are.

### Factories

They are used to create complex objects and ensure that the client has
no knowledge of the internal details and functionality of that object
manipulation. As advised by Evans, factories provide encapsulation. They
also ensure the standardization of object instantiation and ensure the
objects do not care about the creation themselves. This helps at keeping
the domain clean and ensures boundaries are kept.

<p align="right">
<a href="https://github.com/eddiesTime/sme_app/wiki/240-Architecture">Next Section ></a>
</p>

<p align="center">
<a href="#contents-of-the-section">Back to Top</a>
</p>