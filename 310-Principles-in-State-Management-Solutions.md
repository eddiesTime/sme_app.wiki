##### Contents of the Section

  - [Introduction](#introduction)
  - [Principle of Mutable State](#principle-of-mutable-state)
  - [Principle of Immutable State](#principle-of-immutable-state)

## Introduction

As you have noticed by now, state management is a hot topic in the
Flutter community. Therefore it is not surprising that a lot of people
try to provide valid information about state management. In his article
*State Management Explained*, Reso Coder did a great job in explaining
the core principles of state management approaches. In the following
part, I am going to summarise his article:

State management solutions can be divided into one out of two
principles: *(1) mutable state and (2) immutable state*.

## Principle of Mutable State

Mutability is specified by its characteristic that object values can
change over time
[\[41\]](https://developer.mozilla.org/en-US/docs/Glossary/Mutable).

Mutable state management solutions are categorized by their lack of
separation of concerns and the loose of beneficial immutable state
management concepts for state history to achieve an easy undo/redo.

The lack of separation of concerns can be seen in the following *code
snippet* of the MobX example:

``` dart
...
class SettingsStore extends _SettingsStore with _$SettingsStore {
  SettingsStore({@required SettingsEntity settingsEntity})
      : super(settingsEntity);
}

abstract class _SettingsStore with Store {
  _SettingsStore(this.settingsEntity);

  @observable
  SettingsEntity settingsEntity;

  @computed
  bool get value {
    return settingsEntity == SettingsEntity.celsius();
  }

  @action
  void toggleTemperatureUnit() {
    settingsEntity == SettingsEntity.celsius()
        ? settingsEntity = SettingsEntity.fahrenheit()
        : settingsEntity = SettingsEntity.celsius();
  }
}
...
```

*Code snippet 10: SettingsStore in MobX Example.*

The code snippet illustrates the collection of state data and state
mutating methods in a single file. This use of a single file can get
bloated pretty quickly; the more complex the subdomain is.

To approach this problem with a solution, you can split the file into
multiple files and annotate them as *parts*. But a problem with this
approach is the non-present best practice, which could leave you and
others with confusion.

Mutable state management also requires to find a solution to handle
**initial** or **empty** **state**, which is, in most cases, a decision
between null-checks in the UI or creating a `state enum` to handle the
states. The latter approach comes closer to the clean separation in
immutable solutions like BLoC.

The last disadvantage is the difficult challenge of managing the state’s
history. If you have a store with more data than `SettingsEntity`, you
will find correlating methods to mutate each data property. Since you
then have different data that can change over time without the change of
other data properties, it gets much more difficult to track these
changes.

On the other hand, mutable state management solutions shine with their
lack of boilerplate code and are easy to learn and implement.

## Principle of Immutable State

Immutability is defined by its characteristic that object values cannot
be changed after its initializing \[42\].

Immutable state management solutions, in contrary, tackle each of the
disadvantages of mutable solutions

The following code snippets show how the immutable state management
solution BLoC addresses each disadvantage.

``` dart
...
abstract class SettingsEvent with _$SettingsEvent {
  const factory SettingsEvent.toggleTemperatureUnit(bool value) = ToggleTemperatureUnit;
}
...
```

*Code snippet 11: SettingsEvent in flutter\_bloc example.*

``` dart
@freezed
abstract class SettingsState with _$SettingsState {
  const factory SettingsState({@required TemperatureUnit temperatureUnit}) = _SettingsState;
  factory SettingsState.celcius() => const SettingsState(temperatureUnit:TemperatureUnit.celsius);
  factory SettingsState.fahrenheit() => const SettingsState(temperatureUnit:TemperatureUnit.fahrenheit);
}
...
```

*Code snippet 12: SettingsState in flutter\_bloc example.*

``` dart
...
class SettingsBloc extends Bloc<SettingsEvent, SettingsState> {
  @override
  SettingsState get initialState => SettingsState.celcius();

  @override
  Stream<SettingsState> mapEventToState(
    SettingsEvent event,
  ) async* {
    if (event is ToggleTemperatureUnit) {
      yield event.value ? SettingsState.celcius() : SettingsState.fahrenheit();
    }
  }
}
...
```

*Code snippet 13: SettingsBloc in Flutter\_bloc Example.*

The separation of concerns is achieved with the three concepts of BLoC:
*(1) events, (2) states, and (3) Bloc*.

Each concept has its concern. Events are triggered when the user
interacts with the UI and signals the BLoC that the UI needs to update.
States are representations of the UI. BLoCs are the glue in the middle
between events and states where the business logic of a BLoC lives. The
concern of the BLoC is to map each event to its counterpart state. As
you can see in *code snippet 13* of the BLoC class, the disadvantage of
the `initial state` is addressed by providing an initial state out of
the box.

The last disadvantage can be addressed by another class of the bloc
package - *Transition*
[\[43\]](https://pub.dev/documentation/bloc/latest/bloc/bloc-library.html).
This class consists of the `currentState`, the `event` which was added,
and the `next state`. A transition occurs whenever an event is added and
after it has been handled by `mapEventToState`. But before the state
gets updated. Another advantage is that with the clear separation of
concerns, the **testability** of these components is easier.

Even though immutable state solutions address the disadvantages of
mutable state solutions, they come with a drawback - boilerplate. For
example, the simplest functionality implemented in BLoC requires quite a
lot of overhead.

<p align="right">
<a href="https://github.com/eddiesTime/sme_app/wiki/320-Implemented-Examples">Next Section ></a>
</p>

<p align="center">
<a href="#contents-of-the-section">Back to Top</a>
</p>