##### Contents of the Section

  - [Introduction](#introduction)
  - [Quality Attribute Criteria
    Results](#quality-attribute-criteria-results)
  - [Personal Chosen Criteria
    Results](#personal-chosen-criteria-results)
  - [Overall Results](#overall-results)

## Introduction

This section contains the results of the evaluation of the SMS. First,
the results for the quality attribute criteria will be presented. Then
the personal chosen criteria results. And finally, finished with the
overall results will be displayed.

## Quality Attribute Criteria Results

### Maintainability

| Criteria        | Stateful Widget | ChangeNotifierProvider | Bloc | MobX | States Rebuilder | Redux |
| --------------- | :-------------: | :--------------------: | :--: | :--: | :--------------: | :---: |
| Maintainability | 1               | 2                      | 2    | 2    | 2                | 2     |

*Table 01: Maintainability Scores*

  - Stateful Widget: State and methods to manipulate the state have to
    be passed down the tree through widgets without the need to access
    it. Therefore the maintainability suffers the larger the application
    grows.

### Extendability

| Criteria      | Stateful Widget | ChangeNotifierProvider | Bloc | MobX | States Rebuilder | Redux |
| ------------- | :-------------: | :--------------------: | :--: | :--: | :--------------: | :---: |
| Extendability | 1               | 2                      | 2    | 2    | 2                | 2     |

*Table 02: Extendability Scores*

  - Stateful Widget: The extendability of the application with this SMS
    is provided. In maintainability, the need to pass down the state
    through all widgets in between makes it worse, which is the same
    case here.

### Modularity

| Criteria   | Stateful Widget | ChangeNotifierProvider | Bloc | MobX | States Rebuilder | Redux |
| ---------- | :-------------: | :--------------------: | :--: | :--: | :--------------: | :---: |
| Modularity | 1               | 2                      | 2    | 2    | 2                | 2     |

*Table 03: Modularity Scores*

  - Stateful Widget: State and methods to manipulate the state have to
    be passed down the tree through widgets without the need to access
    it. Therefore the maintainability suffers the larger the application
    grows.

### Reusability

| Criteria    | Stateful Widget | ChangeNotifierProvider | Bloc | MobX | States Rebuilder | Redux |
| ----------- | :-------------: | :--------------------: | :--: | :--: | :--------------: | :---: |
| Reusability | 1               | 1                      | 2    | 2    | 1                | 2     |

*Table 04: Reusability Scores*

  - Stateful Widget: Flutter specific.
  - ChangeNotifierProvider: Flutter specific.
  - States Rebuilder: Flutter specific.

### Testability

| Criteria    | Stateful Widget | ChangeNotifierProvider | Bloc | MobX | States Rebuilder | Redux |
| ----------- | :-------------: | :--------------------: | :--: | :--: | :--------------: | :---: |
| Testability | 2               | 2                      | 3    | 2    | 2                | 3     |

*Table 05: Testability Scores*

  - Bloc: Has the package `bloc_test`
    [\[84\]](https://pub.dev/packages/bloc_test), which makes it easier
    to write tests for Blocs.
  - Redux: Since most of the components in Redux are pure functions,
    they are easy to test without mocking.

## Personal Chosen Criteria Results

### Synergy

| Criteria | Stateful Widget | ChangeNotifierProvider | Bloc | MobX | States Rebuilder | Redux |
| -------- | :-------------: | :--------------------: | :--: | :--: | :--------------: | :---: |
| Synergy  | 1               | 2                      | 2    | 2    | 1                | 2     |

*Table 06: Synergy Scores*

  - Stateful Widget: Breaks the principle of decoupling by having logic
    in the U.I.
  - States Rebuilder: States Rebuilder is an all-in-one package where a
    solution for state management via Observer pattern and dependency
    injection via `Injector` is provided. In the architecture, the
    package combination of `getIt` and `injector` has been chosen to
    handle D.I., and State Rebuilder’s dependency injection does not
    play well with the architecture’s D.I. solution.

### Time-To-Learn

| Criteria      | Stateful Widget | ChangeNotifierProvider | Bloc | MobX | States Rebuilder | Redux |
| ------------- | :-------------: | :--------------------: | :--: | :--: | :--------------: | :---: |
| Time-To-Learn | 3               | 3                      | 1    | 3    | 2                | 1     |

*Table 07: Time-To-Learn Scores*

  - Stateful Widget: One of Flutter’s three types of widgets, which
    everyone using Flutter had to learn.
  - ChangeNotifierProvider: Endorsed by the Flutter Team and is easy to
    learn because of its popularity and tutorials
  - Bloc: Even though Bloc’s concept is well documented, it took me one
    day to understand the concepts and implement them in my first
    application.
  - MobX: Easy to learn since MobX encapsulates most logic and handles
    the U.I. updates and notifications about state manipulations
    internally. The developer only has to implement the three mentioned
    packages in the MobX example and add decorators to the business
    logic.
  - Redux: Without previous knowledge about Redux and it not being a
    popular solution for state management in Flutter, it took me between
    2 and 3 days to implement it in the example application.
    Furthermore, I stopped the implementation of the example without
    fully following the concepts of Redux. As you may have noticed in
    the middleware to handle asynchronous calls, the reducers are
    dispatching more than one action. At that time, I knew that Redux is
    powerful, and to understand how to implement the notification to
    display a `ProgressLoadingIndicator`, it would take me even more
    time.

### Sources

| Criteria | Stateful Widget | ChangeNotifierProvider | Bloc | MobX | States Rebuilder | Redux |
| -------- | :-------------: | :--------------------: | :--: | :--: | :--------------: | :---: |
| Sources  | 3               | 3                      | 3    | 2    | 2                | 2     |

*Table 08: Sources Scores*

  - Stateful Widget: Everyone comparing state management solutions
    includes an explanation about state management with a stateful
    widget. Furthermore, it is one of Flutter’s three widget types and
    the simplest state management solution.
  - ChangeNotifierProvider: Provider is a very popular package in
    Flutter, and there are many examples of how to use its
    ChangeNotifierProvider in an application.
  - Bloc: Bloclibrary [\[33\]](https://bloclibrary.dev/#/) is one of the
    best documentation I have seen so far. It contains multiple examples
    of how to implement the bloc pattern in different scenarios and much
    more. Furthermore, there are tons of examples and tutorials on how
    to implement the bloc pattern.

### Boilerplate

| Criteria    | Stateful Widget | ChangeNotifierProvider | Bloc | MobX | States Rebuilder | Redux |
| ----------- | :-------------: | :--------------------: | :--: | :--: | :--------------: | :---: |
| Boilerplate | 2               | 2                      | 1    | 2    | 3                | 1     |

*Table 09: Boilerplate Scores*

  - Bloc: To add a feature at least one event, one state and the bloc
    itself has to be added.
  - States Rebuilder: ReactiveModel provides a lot of access to getters
    that are common when it comes to state management, e.g., idle state
    handling.
  - Redux: The strict combination of concepts includes at least one
    action, one reducer, and one state to add a feature.

### Side-Effect-Handling

| Criteria             | Stateful Widget | ChangeNotifierProvider | Bloc | MobX | States Rebuilder | Redux |
| -------------------- | :-------------: | :--------------------: | :--: | :--: | :--------------: | :---: |
| Side-Effect-Handling | 1               | 1                      | 3    | 2    | 3                | 2     |

*Table 10: Side-Effect-Handling Scores*

  - Stateful Widget: No recommendation about how to handle side-effects.
  - ChangeNotifierProvider: No recommendation about how to handle
    side-effects.
  - Bloc: Emphasises a specific widget (BlocListener) to handle
    side-effects.
  - MobX: I have to make an exception to add a comment for MobX for this
    criteria. Even though MobX uses reactions to handle side-effects, I
    was not able to add the completion of the RefreshIndicator or the
    notification of the ThemeStore that the weather has changed as
    reactions and make it work.
  - States Rebuilder: Emphasises a specific Observer Widget to handle
    side-effects.

### Debugging

| Criteria  | Stateful Widget | ChangeNotifierProvider | Bloc | MobX | States Rebuilder | Redux |
| --------- | :-------------: | :--------------------: | :--: | :--: | :--------------: | :---: |
| Debugging | 2               | 2                      | 3    | 1    | 2                | 2     |

*Table 11: Debugging Scores*

  - Bloc: The immutability allows for tracking state changes via history
    and enables redo/undo functionalities that come in handy when
    debugging. The tracking history is supported by a specific class in
    the bloc package.
  - MobX: Since MobX is handling a lot of logic internally, it is
    difficult to track down a bug.

## Overall Results

| Criteria             | Stateful Widget | ChangeNotifierProvider | Bloc | MobX | States Rebuilder | Redux |
| -------------------- | :-------------: | :--------------------: | :--: | :--: | :--------------: | :---: |
| Maintainability      | 1               | 2                      | 2    | 2    | 2                | 2     |
| Extendability        | 1               | 2                      | 2    | 2    | 2                | 2     |
| Modularity           | 1               | 2                      | 2    | 2    | 2                | 2     |
| Reusability          | 1               | 1                      | 2    | 2    | 1                | 2     |
| Testability          | 2               | 2                      | 3    | 2    | 2                | 3     |
| Synergy              | 1               | 2                      | 2    | 2    | 1                | 2     |
| Time-To-Learn        | 3               | 3                      | 1    | 3    | 2                | 1     |
| Sources              | 3               | 3                      | 3    | 2    | 2                | 2     |
| Boilerplate          | 2               | 2                      | 1    | 2    | 3                | 1     |
| Side-Effect-Handling | 1               | 1                      | 3    | 2    | 3                | 2     |
| Debugging            | 2               | 2                      | 3    | 1    | 2                | 2     |
| Total                | 18              | 22                     | 24   | 22   | 22               | 21    |

*Table 12: Overall Scores*

<p align="right">
<a href="https://github.com/eddiesTime/sme_app/wiki/430-Recommendations">Next Section ></a>
</p>

<p align="center">
<a href="#contents-of-the-section">Back to Top</a>
</p>