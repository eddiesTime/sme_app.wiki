##### Contents of the Section

  - [Introduction](#introduction)
  - [Quality Attribute Criteria](#quality-attribute-criteria)
  - [Personal Chosen Criteria](#personal-chosen-criteria)

## Introduction

The criteria that were chosen to evaluate the different state management
solutions are a mixture of quality attributes and personally chosen
criteria, which I will explain in the upcoming part.

## Quality Attribute Criteria

The quality attributes are taken from “*Characterizing Architecturally
Significant Requirements*” by Chen et
al. [\[82\]](http://ieeexplore.ieee.org/document/6365165/):

  - Maintainability
  - Extendability
  - Modularity
  - Reusability
  - Testability

### Maintainability

`Maintainability` is defined as “the ease with which a software system
or component can be modified to correct faults, improve performance or
other attributes, or adapt to a changed environment”
[\[83\]](https://ieeexplore.ieee.org/document/159342).

To put it in simpler terms: The state management solution implementation
is evaluated based on changes to improve the application and their
effect on other components.

### Extendibility

`Extendibility` is defined as “the ease with which a system or component
can be modified to increase its storage or functional capacity”
[\[83\]](https://ieeexplore.ieee.org/document/159342).

For the evaluation, the focus is on the functional capacity part. How
easy is it to add more features with the state management solution?

### Modularity

`Modularity` is defined as “the degree to which a system or computer
program is composed of discrete components such that a change to one
component has minimal impact on other components”
[\[83\]](https://ieeexplore.ieee.org/document/159342).

This criterion will be similarly rated as maintainability since they
modularity impacts the other quality attribute criteria.

### Reusability

`Reusability` is defined as “the degree to which a software module or
other work product can be used in more than one computer program or
software system” [\[83\]](https://ieeexplore.ieee.org/document/159342).

For the evaluation, reusability will be evaluated by the reusability of
the state management solution in non-Flutter applications.

### Testability

`Testability` is defined as “the degree to which a system or component
facilitates the establishment of test criteria and the performance of
tests to determine whether those criteria have been met”
[\[83\]](https://ieeexplore.ieee.org/document/159342).

This criterion will be evaluated based on the simplicity of writing unit
tests.

## Personal Chosen Criteria

The personally chosen criteria are:

  - Synergy
  - Time to learn
  - Ressources
  - Amount of Boilerplate
  - Side-effect handling
  - Debugging

### Synergy

In the context of the evaluation, `Synergy` is defined as how well the
state management solution fits into the architecture. Furthermore, how
well it interacts with the other packages used to develop the
application.

### Time-To-Learn

In the context of the evaluation, `Time-To-Learn` is defined as the time
it takes the developer to learn the concepts of the state management
solution and implement them successfully in an example application. This
criterion is based on the time it took to learn enough about the state
management solution to implement it myself.

### Sources

`Sources` in the context of the evaluation is defined as the number of
sources you will find when you search the Internet for examples and
tutorials for the state management solution. Furthermore, if the SMS has
documentation and how well the documentation is written.

### Boilerplate

`Boilerplate` in the context of the evaluation is defined as how much
boilerplate is being used by the SMS.

### Side-Effect-Handling

`Side-Effect-Handling` in the context of the evaluation is defined as
how well the SMS handles side-effects. To be more precise, does the SMS
provide a guideline on how to handle side-effects, how easily it can be
implemented, and how well it works.

### Debugging

`Debugging` in the context of the evaluation is defined as how easy bugs
can be debugged with the SMS. To be more precise, how difficult is it to
track the bug inside the implementation of the SMS.

<p align="right">
<a href="https://github.com/eddiesTime/sme_app/wiki/420-Evaluation-Results">Next Section ></a>
</p>

<p align="center">
<a href="#contents-of-the-section">Back to Top</a>
</p>