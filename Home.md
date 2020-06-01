# Introduction

Contents of the Chapter

  - [Foreword](#foreword)
  - [What Is the Purpose of this
    Guide?](#what-is-the-purpose-of-this-guide)
  - [Who Is this Guide For?](#who-is-this-guide-for)
  - [Topics that Will Be Covered](#topics-that-will-be-covered)
  - [Creation Context](#creation-context)
  - [How Was this Guide Written?](#how-was-this-guide-written)
  - [What Sources Were Used to Create this
    Guide?](#what-sources-were-used-to-create-this-guide)

## Foreword

I want to use this foreword to give credits to Sebastian Faust
[\[1\]](https://github.com/Fasust) and DevonFw
[\[2\]](https://devonfw.com/index.html) for their excellent Flutter
guide [\[3\]](https://github.com/devonfw-forge/devonfw4flutter). The
guide is well written, and its structure has been a massive inspiration
for my guide.

## What Is the Purpose of this Guide?

The goal of this guide is to set an entry point for state management in
Flutter.

I want to help Flutter developers and Flutter development teams that
have to decide which state management solution (SMS) to choose for their
app to determine which SMS is most likely *the right tool for the job*.

It should provide a reference about which state management solution is
likely the right one to choose to build an example, small-scale,
middle-scale, or large-scale application.

Or at least show the advantages and disadvantages of each solution so
that you can make an educated decision yourself.

## Who Is this Guide For?

This guide is for Flutter developers and Flutter development teams that
are planning their next Flutter project.

It is for people who are overwhelmed by the amount of state management
solutions provided by the community. For people who are searching for
information about which SMS is in line with their requirements and why
they should think about choosing it.

## Topics that Will Be Covered

The topics that will be covered are:

  - some [prerequisites](#prerequisites) that you will need to
    understand how Flutter works under the hood to realize state changes
    in the UI.
  - the [methodology](#methodology) behind the guide
  - the [results](#results) of the methodology, represented by the
    implementation of each SMS
  - an [evaluation](#evaluation) of the implemented SMS based on
    specified criteria
  - a [recommendation](#recommendations) on which SMS is suited for
    example, small-scale, middle-scale, and large-scale applications
  - a [conclusion](#conclusion) of my personal retrospective view on the
    guide and its future as well as my future work

## Creation Context

For the Bachelor’s degree in the Bachelor of Science Program, “Business
Informatics” at Technical University Cologne
[\[4\]](https://www.th-koeln.de/en/homepage_26.php) the students have to
deliver a project which includes some of the practices taught in the
study program. Furthermore, they have to write documentation along with
the project. This guide is my version of the documentation.

## How Was this Guide Written?

This guide is written for developers. Therefore, I want to keep it
informal - *from developer to developers*. Throughout the guide, I will
use the pronoun “you” to keep it that way.

To get a full understanding of the guide, I advise to read it from
chapter 1 to chapter 5. If you are only interested in the
recommendations, jump straight to chapter 4, section 3 -
[Recommendations](#recommendations).

Most of the code examples, explicitly the code snippets in chapter 3 -
[Results](#results), are taken from *SME-APP*, which is the example
application that has been build for this guide. The full source code for
the app is found [here](https://github.com/eddiesTime/sme_app).

To highlight definitions, you will find the following approach
throughout the guide:

| :closed\_book: | Term | Definition |
| :------------: | :--: | :--------- |

## What Sources Were Used to Create this Guide?

For the creation of this guide, a collection of books, blog posts,
journal articles, official documentation, and YouTube videos has been
used. In chapter 6 - [References](#references), a list of all sources
used in this guide can be found.
