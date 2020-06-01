##### Contents of the Section

  - [Introduction](#introduction)
  - [Architecture vs. State Management vs. Folder
    Structure](#architecture-vsstate-management-vsfolder-structure)
  - [My Architecture](#my-architecture)

## Introduction

When looking into how to use the principles of DDD to plan my example
application’s architecture, I have found the DDD series by Matt Rešetár,
a.k.a. Reso Coder
[\[27\]](https://resocoder.com/2020/03/09/flutter-firebase-ddd-course-1-domain-driven-design-principles/).
His series has been a significant influence on me and how I’ve planned
my architecture. In the next part, I will present my adaptation of his
architecture proposal for my domain.

But before getting into more detail about my architecture, I want to
emphasize on a common mistake made by the community when it comes to
architecture.

## Architecture vs. State Management vs. Folder Structure

A common mistake made by the community is the use of `architecture`,
`state management`, and `folder structure` interchangeably. Most Flutter
developers should be familiar with the *Flutter Architecture Samples*
repository
[\[28\]](https://github.com/brianegan/flutter_architecture_samples) by
Brian Egan and contributors. As the name suggests, this repository is
supposed to contain different architecture samples of a *Todo App*.
Unfortunately, this is not the case. It includes examples of how
different patterns, e.g., Redux, can be implemented. The same
misunderstanding comes with the folder structure of the project, where
it is mistaken for architecture. Folder structure helps to separate your
files but not automatically includes an architecture.

Architecture is the topic of a top-level decision when it comes to the
planning of the system. It specifies how the system will be implemented,
what type of modules it has, and how their relationship is
[\[29\]](https://herbertograca.com/2017/07/28/architectural-styles-vs-architectural-patterns-vs-design-patterns/).

Examples for architecture are:

  - layered
  - service-oriented
  - client-server
  - etc.

To summarise it, an architecture should *set the outer boundaries of
your application*.

## My Architecture

As you can see in *Figure 27*, the architecture is closely related to
Reso Coders architecture proposal.

| ![Application Architecture](https://i.imgur.com/JeebkGs.jpg) |
| :----------------------------------------------------------: |
|            *Figure 27: Application Architecture*             |

The main difference is my lack of a value object and the focus on the
entities.

The `presentation layer` represents the dumb UI, which is used to
interact with the user. Depending on the state management solution, some
sort of `ViewModel` is used in the layer, e.g., events and states in
flutter\_bloc.

The `application layer` contains the state management solution. It is
the only layer communicating with the presentation layer. It depends on
entities to represent the domain’s relevant data models and interfaces,
which are a typical contract to communicate with the infrastructure
layer.

The `domain layer` contains the core logic of the business. It is
intended to be a standalone layer. Due to the simplicity of this example
and the focus on the state management part in the application layer,
I’ve decided to leave out `ValueObjects`.

The `infrastructure layer` contains repositories. It is the layer that
communicates with APIs and other services, e.g., databases. The
repositories implement the provided interface of the domain layer to
specify how to manage API calls, and thereby fulfills its contract. The
dependency on the models is used to define data transfer objects
[\[30\]](https://martinfowler.com/bliki/LocalDTO.html) which are used to
transfer the raw data from the API/database into objects.

<p align="right">
<a href="https://github.com/eddiesTime/sme_app/wiki/250-The-State-Management-Evaluation-App">Next Section ></a>
</p>

<p align="center">
<a href="#contents-of-the-section">Back to Top</a>
</p>