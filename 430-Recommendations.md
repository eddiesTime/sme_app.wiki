##### Contents of the Section

  - [Introduction](#introduction)
  - [Variation in Priorities](#variation-of-priorities)
  - [Recommendations](#recommendations)

## Introduction

I want to use this section to give you a personal recommendation on
which state management solutions, in my opinion, are suited to be *the
right tool for the job.* This principle is something that you most
likely have heard multiple times on different occasions. In this guide,
the right tool for the job applies to the variation in priorities when
it comes to applications, from examples to large-scale applications and
their coverage.

I am going to start the section by pointing out the change of priorities
and finish it with my recommendation, for example, small-scale,
medium-scale, and large-scale applications.

## Variation in Priorities

As I have shown in [chapter 3](https://github.com/eddiesTime/sme_app/wiki/300-Results), state management solutions
have different advantages and disadvantages based on the core principles
of mutable and immutable state. Because of the distinct nature of these
solutions, they vary in some criteria and therefore received different
scores, as shown in [chapter 4](https://github.com/eddiesTime/sme_app/wiki/400-Evaluation).

The top score in the evaluation does not imply that it is automatically
the *silver bullet* for your application state management concerns.
Furthermore, it changes from situation to situation.

Depending on whether you want to build an example, a small-scale
application, a medium-sized application, or a large-scale application,
you have different requirements and a shifted prioritization on criteria
the application has to match.

For example, when it comes to showcasing examples, you want to build
your example as quickly as possible and focus on the problem it solves
at hand rather than using a SMS that makes it easy to handle
side-effects or allow maintainability in the long run.

On the other hand, when it comes to large-scale application development,
your focus shifts from a quick execution of your logic to the focus on
the bigger picture, e.g., that the application is easy to maintain, easy
to extend, and robust. You focus on quality attributes.

## Recommendations

### Example

When you want to create a small example to showcase how a problem can be
fixed or how something works, you usually priorities quick execution and
simplicity over maintainability and other quality criteria. I mean, what
is an example worth if not everyone can understand it without having to
know what a Redux store works. Therefore my recommendation for state
management solutions when it comes to creating examples has to be
something every Flutter developer knows.

My recommendation for examples is: **Stateful Widget**

### Small-scale Application

When your goal is to build a small-scale application, you priorities a
state management solution that is easy to learn and minimizes the amount
of boilerplate. Thus, your focus can be on the problem at hand.
Furthermore, it should provide the opportunity to scale-up the
application at a later point, which means that it also has to provide
some level of extendibility.

My recommendations for small-scale applications are:
**ChangeNotifierProvider & MobX**

### Medium-scale Application

When your goal is to build a medium-scale application, you will find
yourself in a dilemma where you have to decide between state management
solutions that are easy to learn and SMS that bring long-term
advantages. Therefore you will not be surprised to see a mix between my
small-scale and large-scale recommendations.

My recommendations for medium-scale applications are: **Bloc, MobX,
States Rebuilder, Redux**

### Large-scale Application

When your goal is to build a large-scale application, your priorities
shift from criteria like easy to learn and a minimal amount of
boilerplate to long-term impacts like maintainability and other quality
attributes as well as synergy with the application architecture and ease
of debugging.

My recommendations for large-scale applications are **Bloc, Redux (and
States Rebuilder)**

To explain my optional recommendation of States Rebuilder: The drawback
with this state management solution is that because of its nature of
state management and dependency injection in one package, you have to
choose your other packages around States Rebuilder rather than the other
way around. Nonetheless, when you want to build a large-scale Flutter
application and are not fixed on specifics, it is a valid SMS.

You have reached the end of this chapter. The next chapter
[*Conclusion*](https://github.com/eddiesTime/sme_app/wiki/500-Conclusion) is going to contain my personal evaluation
of this guide and what I intend to do in the future.

<p align="right">
<a href="https://github.com/eddiesTime/sme_app/wiki/500-Conclusion">Next Chapter ></a>
</p>

<p align="center">
<a href="#contents-of-the-section">Back to Top</a>
</p>