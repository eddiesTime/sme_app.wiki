##### Contents of the Section

  - [Introduction](#introduction)
  - [Stateful Widget](#stateful-widget)
  - [Inherited Widget](#inherited-widget)
  - [ChangeNotifierProvider](#changenotifierprovider)
  - [Vanilla BLoC](#vanilla-bloc)
  - [BLoC with Flutter\_bloc](#bloc-with-flutter_bloc)
  - [Redux](#redux)
  - [MobX](#mobx)
  - [States Rebuilder](#states-rebuilder)

## Introduction

In this section, I will present the state management solutions I have
implemented in my architecture. To make it easier for you to follow, I
have split each example into five parts:

  - Introduction
      - A short introduction to the example, including which type of
        state management principle is implemented
  - Concepts
      - The concepts upon the SMS is built
  - Implementation
      - The implementation of the solution in the architecture separated
        in application layer and presentation layer
  - Advantages
      - A list of some advantages
  - Disadvantages
      - A list of some disadvantages

## Stateful Widget

### Introduction

In this example, I am going to show you how to use the `Stateful Widget`
option to manage your application state. Stateful widget is one of
Flutter’s three widget types. The implementation of this example is
inspired by *Flutter Architecture Samples*
[\[28\]](https://github.com/brianegan/flutter_architecture_samples).

This solution mutates the application data and then tells Flutter to
update the UI. Therefore it follows the mutatable state principle.

### Concept

In chapter 1 - [Prerequisites](https://github.com/eddiesTime/sme_app/wiki/100-Prerequisites), I have explained how
stateful widgets work in detail. Therefore, I am keeping the explanation
short in this chapter and advice you to revisit chapter one if you need
more information.

Whenever you change data and want the UI to rebuild, you have to call
the `setState()` method of the corresponding state object, which signals
Flutter to rebuild the UI.

### Implementation

Do you remember *the principle of lifting state up*? It is the
fundamental principle to manage app state with stateful widgets in
Flutter. The common lowest ancestor in this example is the `WeatherApp`
itself because you have to update the theme set in `MaterialApp` to
display weather changes.

You can see how this looks like in the widget tree in *Figure 30*.

| ![Stateful Example Widget Tree](https://i.imgur.com/E0CQYoz.jpg) |
| :--------------------------------------------------------------: |
|   *Figure 30: Simplified Stateful Widget Example Widget Tree*    |

To keep the code as lean as possible in the UI, I have created the
`AppState` class, which handles the state changes. This class finds its
place in the application layer.

#### Application Layer

``` dart
...
class AppState {
  final IWeatherFacade _weatherFacade;
  WeatherEntity weatherEntity;
  ThemeEntity themeEntity;
  SettingsEntity settingsEntity;

  AppState(
    this._weatherFacade, {
    @required this.weatherEntity,
    @required this.themeEntity,
    @required this.settingsEntity,
  });

  void indicateLoading() {
    weatherEntity = WeatherEntity.loading();
  }

  Future<void> fetchWeather({@required String location}) async {
    try {
        final WeatherResponse _wr = await _weatherFacade.getWeatherForLocation(location: location);
        weatherEntity = weatherEntity.copyWith(
            weatherResponse: some(_wr),
            city: location,
            lastUpdated: some(DateTime.now()),
            isLoading: false,
        );
      updateThemeToMatchWeatherCondition(weatherResponse: _wr);
    } catch (e) {
      weatherEntity = WeatherEntity.loadingFailure();
    }
  }

  void updateThemeToMatchWeatherCondition({@required WeatherResponse weatherResponse}) {
    final Weather _weather = weatherResponse.weatherCollection.first;
    final WeatherCondition weatherCondition =
        _weatherFacade.getWeatherConditionForWeather(weather: _weather);
    themeEntity = themeEntity.updateThemeToMatchWeatherCondition(condition: weatherCondition);
  }

  void toggleTemperatureUnit() {
    settingsEntity = settingsEntity.temperatureUnit == TemperatureUnit.celsius
        ? SettingsEntity.fahrenheit()
        : SettingsEntity.celsius();
  }
}
```

*Code snippet 14: AppState Class in Application Layer*

To connect our state management solution to the UI in a lean way, I am
using the `AppStateContainer`. It is a `ViewModel`, which contains a
reference to our `AppState` class and methods that change our data and
call the state’s `setState()` method. These functions trigger the
stateful widget to rebuild its children and are passed down the widget
tree as a reference.

#### Presentation Layer

``` dart
...
class AppStateContainer extends StatefulWidget {
  @override
  _AppStateContainerState createState() => _AppStateContainerState();
}

class _AppStateContainerState extends State<AppStateContainer> {
  AppState appState = getIt<AppState>();

  @override
  Widget build(BuildContext context) {
    return VanillaApp(
      appState: appState,
      toggleTemperatureUnit: toggleTemperatureUnit,
      fetchWeatherForLocation: fetchWeatherForLocation,
      refreshWeatherData: refreshWeatherData,
    );
  }

  Future<void> refreshWeatherData({@required String location}) async {
    await appState.fetchWeather(location: location);
    setState(() {});
  }

  Future<void> fetchWeatherForLocation({@required String location}) async {
    appState.indicateLoading();
    setState(() {});
    await appState.fetchWeather(location: location);
    setState(() {});
  }

  void toggleTemperatureUnit() {
    setState(() {
      appState.toggleTemperatureUnit();
    });
  }
}
```

*Code snippet 15: AppStateContainer*

So if you need to access the state and a method to change the state, you
have to pass both down the widget tree. The following *code snippet*
shows the content of the weather page:

``` dart
...
class Weather extends StatelessWidget {
  final AppState _appState;
  final Future<void> Function({@required String location}) _onRefresh;

  const Weather(this._appState, this._onRefresh);

  @override
  Widget build(BuildContext context) {
    return Center(child: _buildUI());
  }

  Widget _buildUI() {
    if (_appState.weatherEntity.weatherResponse.isSome()) {
      return _buildWeather();
    }
    if (_appState.weatherEntity.hasError) {
      return _buildError();
    }
    if (_appState.weatherEntity.isLoading) {
      return _buildLoading();
    }
    return _buildIdle();
  }

  Widget _buildWeather() {
    return GradientContainer(
      color: _appState.themeEntity.materialColor,
      child: RefreshIndicator(
        onRefresh: () => _onRefresh(location: _appState.weatherEntity.city),
    ...
```

*Code snippet 16: Weather Widget in Presentation Layer*

As you can see in *code snippet 16*, the app state and the `refresh()`
method have been passed down the widget tree into the `Weather` widget.
In the method `_buildUI()`, the app state is accessed to determine which
content to build. Further down the code snippet, when the
`RefreshIndicator` widget has been implemented, you will find the
`refresh()` method getting assigned.

### Advantages

  - very easy to understand and implement
  - tightly coupled to the widget
      - suitable for the ephemeral state

### Disadvantages

  - has to be passed down each widget in the widget tree from ancestor
    to child
  - difficult to maintain due to the previous point
  - tightly coupled to the widget
      - mixes logic with UI and therefore breaks clean code principles
        [\[44\]](https://blog.codemagic.io/flutter-tutorial-pros-and-cons-of-state-management-approaches/)
  - the full tree is getting rebuilt when data changes

## Inherited Widget

### Introduction

In this example, I am going to show you how I used the `Inherited
Widget` option to manage the application state. Inherited widget is one
of Flutter’s three widget types.

This state management solution is an improvement to the stateful widget
option. It removes the need to pass down the app state and state
mutation methods by its nature of easy accessibility inside the widget
tree.

The implementation of this example is inspired by *Flutter Architecture
Samples*
[\[28\]](https://github.com/brianegan/flutter_architecture_samples), the
official documentation for inherited widgets
[\[45\]](https://api.flutter.dev/flutter/widgets/InheritedWidget-class.html)
and the YouTube video about inherited widgets in the Widgets 101 series
[\[13\]](https://www.youtube.com/watch?v=Zbm3hjPjQMk&list=PLOU2XLYxmsIJyiwUPCou_OVTpRIn_8UMd&index=4).

As well as the stateful widget, this one follows the mutable state
principle.

### Concepts

In chapter 1 - [Prerequisites](https://github.com/eddiesTime/sme_app/wiki/100-Prerequisites), I have explained how
inherited widgets work in detail. Therefore, I am keeping the
explanation short in this chapter and advice you to revisit chapter one
if you need more information.

The inherited widget sits above the lowest common ancestor and can be
accessed in any descendant because of its nature.

### Implementation

The inherited widget example is at first a bit complex and overwhelming,
but don’t worry. We will walk through it together.

| ![Inherited Widget Example Widget Tree](https://i.imgur.com/LVUHn7C.jpg) |
| :----------------------------------------------------------------------: |
|       *Figure 31: Simplified Inherited Widget Example Widget Tree*       |

#### Application Layer

``` dart
...
/// Is a container class that holds the state of different `app states` used in multiple part of the app.
@lazySingleton
class AppState {
  /// Holds a reference to `WeatherRepositoryFacade` in the infrastructure layer where the
  /// interface `IWeatherFacade` is implemented.
  final IWeatherFacade _weatherFacade;
  WeatherEntity weatherEntity;
  ThemeEntity themeEntity;
  SettingsEntity settingsEntity;

  AppState(
    this._weatherFacade, {
    @required this.weatherEntity,
    @required this.themeEntity,
    @required this.settingsEntity,
  });

  /// Sets the app state of weather data to [WeatherEntity.loading()]
  void indicateLoading() {
    weatherEntity = WeatherEntity.loading();
  }

  /// Returns an app state with loaded weather data that indicates
  /// that the weather has been loaded successfully.
  ///
  /// Otherwise it returns an app state that indicates a loading failure.
  Future<void> getWeatherForLocation({@required String location}) async {
    try {
      final WeatherResponse _wr =
          await _weatherFacade.getWeatherForLocation(location: location);
      weatherEntity = weatherEntity.copyWith(
        weatherResponse: some(_wr),
        city: location,
        lastUpdated: some(DateTime.now()),
        isLoading: false,
      );
      updateThemeToMatchWeatherCondition(weatherResponse: _wr);
    } catch (e) {
      weatherEntity = WeatherEntity.loadingFailure();
    }
  }

  /// Triggers the process to update the theme related to the `WeatherCondition`
  /// which is provided by the `WeatherEntity`.
  void updateThemeToMatchWeatherCondition(
      {@required WeatherResponse weatherResponse}) {
    final Weather _weather = weatherResponse.weatherCollection.first;
    final WeatherCondition weatherCondition =
        _weatherFacade.getWeatherConditionForWeather(weather: _weather);
    themeEntity = themeEntity.updateThemeToMatchWeatherCondition(
        condition: weatherCondition);
  }

  /// Toggles the temperature unit between `celsius` and `fahrenheit`.
  void toggleTemperatureUnit() {
    settingsEntity = settingsEntity.temperatureUnit == TemperatureUnit.celsius
        ? SettingsEntity.fahrenheit()
        : SettingsEntity.celsius();
  }
}
```

*Code snippet 17: AppState Class*

The code snippet above shows the implementation of the `AppState` class.

#### Presentation Layer

``` dart
...
/// This widget is a wrapper for an `Inherited Widget` in this case [InheritedAppStateContainer].
///
/// It holds a reference to [AppState]
/// and methods to manipulate the data in [appState].
class AppStateContainer extends StatefulWidget {
  final AppState appState;
  final Widget child;

  const AppStateContainer({
    @required this.child,
    this.appState,
  });

  /// Returns `AppStateContainer` object as [data].
  static AppStateContainerState of(BuildContext context) {
    return context
        .dependOnInheritedWidgetOfExactType<InheritedAppStateContainer>()
        .data;
  }

  @override
  State<StatefulWidget> createState() => AppStateContainerState();
}

class AppStateContainerState extends State<AppStateContainer> {
  AppState appState;

  @override
  void initState() {
    if (widget.appState != null) {
      appState = widget.appState;
    } else {
      appState = getIt<AppState>();
    }
    super.initState();
  }

  /// Wrap `AppStateContainer` with `InheritedWidgetAppStateContainer`.
  @override
  Widget build(BuildContext context) {
    return InheritedAppStateContainer(
      data: this,
      child: widget.child,
    );
  }

  /// Refreshes the weather data by making a new API call for the given [location]
  /// by calling [appState.getWeatherForLocation(location: location)].
  ///
  /// When a response from the API is received the method signals
  /// the widget to trigger an update of the UI.
  Future<void> refreshWeatherData({@required String location}) async {
    await appState.getWeatherForLocation(location: location);
    setState(() {});
  }

  /// Loads the weather data by calling [appState.getWeatherForLocation(location: location)].
  ///
  /// Signals the UI to display a loading indicator by calling
  /// [appState.indicateLoading()].
  Future<void> fetchWeatherForLocation({@required String location}) async {
    appState.indicateLoading();
    setState(() {});
    await appState.getWeatherForLocation(location: location);
    setState(() {});
  }

  /// Switches the temperature unit from celcius to fahrenheit by calling [appState.toggleTemperatureUnit()].
  void toggleTemperatureUnit() {
    setState(() {
      appState.toggleTemperatureUnit();
    });
  }
}
```

*Code snippet 18: AppStateContainer*

The code snippet above shows the *ViewModel* - `AppStateContainer`.

It has the same relevance as in the previous examples with some minor
changes. Whenever Flutter builds this widget, the widget wraps its child
with `InheritedAppStateContainer` - the inherited widget - and passes
itself down as data. So, whenever the `ViewModel` changes due to state
manipulation, Flutter rebuilds the inherited widget.

``` dart
...
/// The Inherited Widget used in this example.
class InheritedAppStateContainer extends InheritedWidget {
  const InheritedAppStateContainer(
      {Key key, @required Widget child, @required this.data})
      : super(key: key, child: child);

  final AppStateContainerState data;

  static InheritedAppStateContainer of(BuildContext context) {
    return context
        .dependOnInheritedWidgetOfExactType<InheritedAppStateContainer>();
  }

  @override
  bool updateShouldNotify(InheritedAppStateContainer oldWidget) => true;
}
```

*Code snippet 19: InheritedAppStateContainer*

The code snippet above shows the implementation of the
`InheritedAppStateContainer`. In this example, inherited widget provides
access to the `ViewModel` with its static method `of(context)`. The
method `updateShouldNotify()` notifies widgets, that inherit data from
this widget, to rebuild
[\[46\]](https://api.flutter.dev/flutter/widgets/InheritedWidget/updateShouldNotify.html).

The inherited widget provides access to its data with its static
`of(context)` method, as seen in *code snippet 20*.

``` dart
...
@override
  Widget build(BuildContext context) {
    AppStateContainerState _container = AppStateContainer.of(context);
    AppState _appState = _container.appState;

    return Center(child: _buildUI());
  }

...

  Widget _buildWeather() {
    return GradientContainer(
      color: _appState.themeEntity.materialColor,
      child: RefreshIndicator(
        onRefresh: () => _container.refreshWeatherData(
          location: _appState.weatherEntity.city,
        ),
...
```

*Code snippet 20: Weather Widget*

### Advantages

  - does not rely on third-party libraries
  - the amount of rebuild can be reduced by specifying conditions in the
    `updateShouldNotify()` method. For example, that only widgets
    related to the settings entity should be rebuild.
  - allows descendants to access data and methods without the need to
    pass it down

### Disadvantages

  - has been overly complicated during the first implementation
  - tightly coupled to the widget
      - mixes logic with UI and therefore breaks clean code principles
  - unnecessary complicated to implement
  - full tree rebuilds when data changes

## ChangeNotifierProvider

### Introduction

This state management solution has been endorsed by the Flutter team at
the Google I/O 2019
[\[47\]](https://www.youtube.com/watch?v=d_m5csmrf7I). Furthermore, they
show an example
[\[48\]](https://flutter.dev/docs/development/data-and-backend/state-mgmt/simple)
of how to use the *provider* [\[49\]](https://pub.dev/packages/provider)
package in combination with `ChangeNotifier`
[\[50\]](https://api.flutter.dev/flutter/foundation/ChangeNotifier-class.html).

The provider package by itself is no state management solution. Provider
is a tool for dependency injection. It is a wrapper around the
*inherited widget*.

Provider’s `ChangeNotifierProvider`
[\[51\]](https://pub.dev/documentation/provider/latest/provider/ChangeNotifierProvider-class.html)
class, in combination with `ChangeNotifier`, can be used to manage the
state of an application.

`ChangeNotifierProvider` follows the mutable state principle.

### Concepts

#### ChangeNotifier

`ChangeNotifier` can be extended or mixed in with a `model` class to
provide a change notification API. With the API, the method
`notifyListeners()` can be used, which notifies its listeners that the
state has been mutated and should be rebuilt.

#### ChangeNotifierProvider

`ChangeNotifierProvider` is a widget, from the provider package, which
injects a `ChangeNotifier` into the widget tree, and provides it to the
descendants. `ChangeNotifierProvider` rebuilds descendants that depend
on the `ChangeNotifier` whenever the method `notifyListeners()` inside
the `ChangeNotifier` is called.

#### Consumer [\[52\]](https://pub.dev/documentation/provider/latest/provider/Consumer-class.html)

`Consumer<T>` is a widget from the provider package. It is used to
access the instance of the corresponding `Provider<T>`, and passes the
value of the provider to its `build()` method.

`Consumer<T>` is a listener to the `ChangeNotifier` provided by the
`ChangeNotifierProvider`. Whenever `ChangeNotifierProvider` receives a
`notifyListeners()` call, the consumer’s build function runs and
rebuilds the descendant widget.

### Implementation

For the implementation, I have followed the blog post *Flutter
Architecture — My Provider Implementation Guide* by Dane Mackier
[\[53\]](https://medium.com/flutter-community/flutter-architecture-provider-implementation-guide-d33133a9a4e8),
as well as the example from the Flutter documentation
[\[48\]](https://flutter.dev/docs/development/data-and-backend/state-mgmt/simple).

Let’s take a look at the implementation. As always, first comes the
implementation inside the application layer and then the presentation
layer.

#### Application Layer

`WeatherNotifier` is used as a `ChangeNotifier` for the weather logic in
the application. It contains `WeatherEntity`, which is is the weather
data. Furthermore, it contains a reference to `ThemeNotifier` and the
interface `WeatherFacade`.

``` dart
...
/// Extends [ChangeNotifier] to be used by [ChangeNotifierProvider].
///
/// Handles weather data related logic.
@lazySingleton
class WeatherNotifier extends ChangeNotifier {
  WeatherNotifier(
      this._weatherEntity, this._themeNotifier, this._weatherFacade);
  final ThemeNotifier _themeNotifier;
  final IWeatherFacade _weatherFacade;
  WeatherEntity _weatherEntity;
  WeatherEntity get weatherEntity => _weatherEntity;

  /// Calls the [ThemeNotifier]'s method [mapWeatherCondition()] for a given [WeatherCondition].
  void weatherChanged() {
    final WeatherCondition condition = getWeatherCondition();
    _themeNotifier.mapWeatherCondition(condition: condition);
  }

  /// Returns a [WeatherCondition] with the help of the local [WeatherEntity].
  WeatherCondition getWeatherCondition() {
    final Weather _weather = _weatherEntity.weatherResponse
        .getOrElse(() => null)
        .weatherCollection
        .first;
    return _weatherFacade.getWeatherConditionForWeather(weather: _weather);
  }

  /// Updates our local [WeatherEntity] with a new [WeatherEntity] when the weather data for a given [location] has been refreshed successfully.
  ///
  /// Updates our local [WeatherEntity] with a [WeatherEntity.loadingFailure()] when an error occured while refreshing the weather data for a given [location].
  ///
  /// Calls [weatherChanged()] to delegate the updating of the theme.
  ///
  /// Notifies the listeners of [WeatherNotifier] after the local [WeatherEntity] has been updated.
  Future<void> refreshWeatherForLocation({String location}) async {
    try {
      final WeatherResponse _wr =
          await _weatherFacade.getWeatherForLocation(location: location);
      _weatherEntity = _weatherEntity.copyWith(
        weatherResponse: some(_wr),
        lastUpdated: some(DateTime.now()),
      );
      notifyListeners();
      weatherChanged();
    } catch (err) {
      _weatherEntity = WeatherEntity.loadingFailure();
      notifyListeners();
    }
  }

  /// Updates our local [WeatherEntity] with a new [WeatherEntity] when the weather data for a given [location] has been fetched successfully.
  ///
  /// Updates our local [WeatherEntity] with a [WeatherEntity.loadingFailure()] when an error occured while fetching the weather data for a given [location].
  ///
  /// Calls [weatherChanged()] to delegate the updating of the theme.
  ///
  /// Notifies the listeners of [WeatherNotifier] after the local [WeatherEntity] has been updated.
  Future<void> fetchWeatherForLocation({String location}) async {
    _weatherEntity = WeatherEntity.loading();
    notifyListeners();

    try {
      final WeatherResponse _wr =
          await _weatherFacade.getWeatherForLocation(location: location);
      _weatherEntity = WeatherEntity(
        weatherResponse: some(_wr),
        city: location,
        hasError: false,
        lastUpdated: some(DateTime.now()),
        isLoading: false,
      );
      notifyListeners();
      weatherChanged();
    } catch (err) {
      _weatherEntity = WeatherEntity.loadingFailure();
      notifyListeners();
    }
  }
}
```

*Code snippet 21: WeatherNofitifer inside Application Layer*

Whenever `WeatherEntity` changes, due to the methods
`fetchWeatherForLocation()` or `refreshWeatherForLocation()`, the method
`notifyListeners()` is called, which signals the
`ChangeNotifierProvider` to update the UI by telling its descendants to
run their builder callback.

#### Presentation Layer

To access `WeatherNotifier` inside the presentation layer, it needs to
be injected inside the lowest common ancestor with the help of
`ChangeNotifierProvider`.

``` dart
...
class ChangeNotifierProviderApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MultiProvider(
      providers: [
        ChangeNotifierProvider<WeatherNotifier>(
          create: (_) => getIt<WeatherNotifier>(),
        ),
        ChangeNotifierProvider<SettingsNotifier>(
          create: (_) => getIt<SettingsNotifier>(),
        ),
      ],

      /// Consumes the [ThemeNotifier] and rebuilds the MaterialApp whenever it receive a `change notification`.
      child: Consumer<ThemeNotifier>(
        builder: (context, data, child) => MaterialApp(
          title: 'Flutter Demo',
          theme: data.theme,
          home: WeatherPage(),
        ),
      ),
    );
  }
}
```

*Code snippet 22: ChangeNotifierProviderApp Widget in Presentation
Layer*

After `WeatherNotifier` has been injected into the widget tree inside
`ChangeNotifierProvider`, it can be accessed inside the `Weather`
widget.

``` dart
...
  WeatherNotifier _weatherNotifier;

...

  @override
  Widget build(BuildContext context) {
    // Gets the weather ChangeNotifier.
    _weatherNotifier = Provider.of<WeatherNotifier>(context, listen: false);
    return Center(child: _buildUI(context));
  }

  Widget _buildUI(BuildContext context) {
    /// Consumes the [WeatherNotifier] and rebuilds the weather content whenever it receives a `change notification`.
    return Consumer<WeatherNotifier>(
        builder: (context, weatherNotifier, child) {
      if (weatherNotifier.weatherEntity.isLoading) {
        return _buildLoading();
      }
      if (weatherNotifier.weatherEntity.hasError) {
        return _buildError();
      }
      if (weatherNotifier.weatherEntity.weatherResponse.isNone()) {
        return _buildIdle();
      }
      _refreshCompleter?.complete();
      _refreshCompleter = Completer<void>();
      return _buildWeather(context);
    });
  }
...
```

*Code snippet 23: Weather Widget in Presentation Layer*

It is essential to set the `listen` parameter inside
`Provider.of<WeatherNotifier>` to false. Otherwise, it tries to reassign
`WeatherNotifier` whenever `notifyListeners()` is being emitted.

### Advantages

  - easy to implement
  - almost no boilerplate
  - simple

### Disadvantages

  - difficult to keep track of state history
  - no state that represents the current status of the notifier
      - an enum has to be created and maintained
  - you need to keep track when not to listen for `notifyListeners()`

## Vanilla BLoC

### Introduction

The BLoC (**B**usiness **Lo**gic **C**omponent) pattern was first
introduced at the Google I/O 2018
[\[54\]](https://www.youtube.com/watch?v=RS36gBEp8OI). So to explain
this pattern, I am going to keep it close to the information provided in
the talk.

The BLoC pattern provides a reactive approach to handle state changes in
Flutter. It is based on `Streams`
[\[55\]](https://api.dart.dev/stable/2.8.2/dart-async/Stream-class.html),
which are a core concept of *asynchronous programming* in
Dart [\[56\]](https://dart.dev/tutorials/language/streams.) The BLoC
takes in events, runs the needed business logic if necessary, and
outputs the resulting data.

The BLoC pattern can be used as a *mutable or immutable* state
management solution. You can either add mutated data to the stream or a
new data object. In this example, the immutable approach has been
implemented.

### Concept

To understand the concept of BLoC, you will have to get familiar with
the concept of streams in Dart.

| ![Stream Concept](https://i.imgur.com/J4ohiiR.jpg) |
| :------------------------------------------------: |
|           *Figure 32: Concept of Stream*           |

Think about water running through a rain gutter, which you want to use
to flush down toy soldiers from the roof of your house. On your roof, at
one side of the pipe, you have your **sink**. The sink is the location
where your comrade puts in the little soldiers. At the other end of your
pipe, you want to **react** to toy soldiers being flushed down the
gutter. To be able to react to the toy soldiers being flushed down, you
use a strainer. But without clear communication, you don’t know when a
toy soldier is being flushed down the pipe. And you don’t want to stand
there all day and waste your time waiting. So you start to **listen**
for your comrade’s signal to prepare yourself.

This example includes all the core principles of streams in Dart.

  - `StreamSink`
    [\[57\]](https://api.dart.dev/stable/2.8.2/dart-async/StreamSink-class.html)
    which is for event input
  - `Stream`
    [\[55\]](https://api.dart.dev/stable/2.8.2/dart-async/Stream-class.html)
    which is used for the data output

To put these concepts together, you will need one more thing - the
`StreamController`
[\[58\]](https://api.dart.dev/stable/2.8.1/dart-async/StreamController-class.html)
- which handles the input, output, and more. The `StreamController` in
our example is the rain gutter itself.

By default, the `StreamController` only supports a *single-subscription
stream*. To allow multiple listeners to subscribe, you can use the
`StreamController.broadcast()` constructor.

| ![StreamController Concept](https://i.imgur.com/w6cYnYQ.jpg) |
| :----------------------------------------------------------: |
|            *Figure 33: StreamController Concept*             |

When the concepts of reactive programming are combined, the result is
the BLoC. *Figure 34* shows a Widget Tree and how a BLoC works:

|                            ![Bloc concept](https://i.imgur.com/Uter9X7.png)                             |
| :-----------------------------------------------------------------------------------------------------: |
| *Figure 34: Image taken from the Google I/O 2018 [\[54\]](https://www.youtube.com/watch?v=RS36gBEp8OI)* |

The light blue arrows indicate events that have been added by a widget
to the `StreamSink`. These **events** are handled inside the BLoC. The
output is then emitted via `Stream`. The widgets with the speaker-icon
are listening to a stream inside the BLoC. As you can see by the purple
arrow, the orange widget is receiving data through a stream and can
react to it.

### Implementation

For the implementation of the BLoC pattern. I have adapted two
tutorials: *(1) Reactive Programming - Streams - BLoC*
[\[59\]](https://www.didierboelens.com/2018/08/reactive-programming-streams-bloc/)
*and (2) Getting Started with the BLoC Pattern*
[\[60\]](https://www.raywenderlich.com/4074597-getting-started-with-the-bloc-pattern).

When working with stream controllers in Flutter, you can run into a
problem: *Broadcast streams* do not buffer events when there is no
listener
[\[61\]](https://stackoverflow.com/questions/51396769/flutter-bad-state-stream-has-already-been-listened-to).
Adding an initial value to the sink inside the BLoC’s constructor won’t
be possible anymore. And each BLoC implementation, in the example, is
adding an initial value inside its constructor.

As a workaround for the problem, I am recommending `BehaviourSubject`
[\[62\]](https://pub.dev/documentation/rxdart/latest/rx/BehaviorSubject-class.html)
provided by `rxdart` [\[63\]](https://pub.dev/packages/rxdart). A
`BehaviourSubject` is a special stream controller, which is by default a
**broadcast stream** and sends the latest item, added to the sink, to
new listeners. Therefore it also works without listeners, which in the
constructor case is from an advantage.

Let’s take a look at how the weather data logic is implemented with the
`WeatherBloc`.

To specify the types of events that can be added to the weather bloc
sink, an interface - *weather\_event.dart* - has been created. We
specified `WeatherEvent.fetchWeatherForLocation` and
`WeatherEvent.refreshWeatherForLocation` as events.

``` dart
part of 'weather_bloc.dart';

/// An interface to specify weather events.
@freezed
abstract class WeatherEvent with _$WeatherEvent {
  /// Specifies a weather event to refresh weather data for a given [location].
  const factory WeatherEvent.fetchWeatherForLocation({String location}) =
      FetchWeather;

  /// Specifies a weather event to refresh weather data for a given [location].
  const factory WeatherEvent.refreshWeatherForLocation({String location}) =
      RefreshWeather;
}
```

*Code snippet 24: WeatherEvent Class*

Inside the `WeatherBloc` class, the interface `Bloc` has been
implemented.

This interface specifies that the method `dispose()` has to be added for
each BLoC. This has to be done to prevent memory leaks in the future.

``` dart
/// An interface to implement a dispose contract for blocs to prevent memory leaks.
abstract class Bloc {
  void dispose();
}
```

*Code snippet 25: Bloc Interface*

The `WeatherBloc` can be separated into two part:

1.  StreamController, Streams, Sinks
2.  Logic related methods

In the first part, the *BehaviourSubject*
`_weatherEntityStateController` of type `WeatherEntity` is declared, as
well as getters for its ***sink*** `_inWeatherEntity` and ***stream***
`weatherEntity`. Additionally a ***StreamController***
`_weatherEventController` for `WeatherEvents` is declared. As soon as
the BLoC is created, it starts to ***listen*** to the stream inside
`_weatherEventController`.

The second part contains the method `mapEventToState()`, which is used
as a callback whenever a new weather event is emitted by the
`_weatherEventController.stream`. Depending on the event we either call
the method `fetchWeatherForLocation(location: event.location)` or
`refreshWeather(location: event.location)` with the location inside the
event as parameter.

The method `dispose()` has been overwritten, and closes the stream
controllers inside `WeatherBloc` whenever the BLoC is disposed of.

#### Application Layer

``` dart
...
class WeatherBloc implements Bloc {
  WeatherBloc(
    this._weatherFacade,
    this._themeBloc,
  ) {
    // Start to listen to the weather event stream to be able to react to events.
    _weatherEventController.stream.listen(_mapEventToState);
  }

  final IWeatherFacade _weatherFacade;
  final ThemeBloc _themeBloc;

  /// Uses the `BehaviourSubject` from `rxdart` to create an advanced [StreamController].
  final _weatherEntityStateController = BehaviorSubject<WeatherEntity>();

  /// A reference to the `stream sink` of the `BehaviourSubject`.
  StreamSink<WeatherEntity> get _inWeatherEntity =>
      _weatherEntityStateController.sink;

  /// A reference to the `stream` of the `BehaviourSubject`.
  Stream<WeatherEntity> get weatherEntity =>
      _weatherEntityStateController.stream;

  /// Creates an instance of a `weather event Streamcontroller`.
  final _weatherEventController = StreamController<WeatherEvent>();

  /// A reference to the `event StreamController's sink`.
  Sink<WeatherEvent> get weatherEventSink => _weatherEventController.sink;

  /// Map the asynchronous `event` to an asynchronous `reaction` to the event.
  Future<void> _mapEventToState(WeatherEvent event) async {
    if (event is FetchWeather) {
      await _fetchWeatherForLocation(location: event.location);
    }
    if (event is RefreshWeather) {
      await _refreshWeather(location: event.location);
    }
  }
...
 /// Closes all [StreamController] inside the weather bloc when it gets disposed.
  @override
  void dispose() {
    _weatherEventController.close();
    _weatherEntityStateController.close();
  }
}
```

*Code snippet 26: WeatherBloc Class*

In the UI, the `WeatherBloc` is implemented inside the `Weather` widget.
You get a reference to the BLoC by using `getIt`. For the representation
of the UI depending on the `WeatherBloc state`, a `StreamBuilder`
[\[64\]](https://api.flutter.dev/flutter/widgets/StreamBuilder-class.html)
is used.

`StreamBuilder` is a widget that takes in a stream, in this case,
`_weatherBloc.weatherEntity` and builds the UI whenever a value is
emitted by the stream. The new value is represented by an
`AsyncSnapshot`[\[65\]](https://api.flutter.dev/flutter/widgets/AsyncSnapshot-class.html).

An `AsyncSnapshot` is a representation of the current state of the
asynchronous data. Depending on the asynchronous data, the UI is built.

#### Presentation Layer

``` dart
...
  @override
  Widget build(BuildContext context) {
    return Center(child: _buildUI(context));
  }

  Widget _buildUI(BuildContext context) {
    // Gets the reference to the WeatherBloc instance.
    _weatherBloc = getIt<WeatherBloc>();
    // Rebuilds the weather content whenever a new WeatherEntity is received in the stream.
    return StreamBuilder<WeatherEntity>(
      stream: _weatherBloc.weatherEntity,
      builder: (context, snapshot) {
        if (!snapshot.hasData) {
          return _buildIdle();
        } else {
          if (snapshot.data.isLoading) {
            return _buildLoading();
          }
          if (snapshot.data.hasError) {
            return _buildError();
          }
          _refreshCompleter?.complete();
          _refreshCompleter = Completer<void>();
          return _buildWeather(snapshot.data);
        }
      },
    );
  }
...
```

*Code snippet 27: Weather Widget in Presentation Layer*

### Advantages

  - clear separation of concerns \_ no business logic inside the UI \_
    easier to test
  - can be accessed from anywhere in the tree
  - plays well with Flutter’s reactivity
  - reduces the number of builds compared to `setState()`

### Disadvantages

  - reactive programming is not straightforward
      - people have it difficult to understand reactive programming
  - a lot of boilerplate
  - the concepts take some time to get your head around

## Bloc with Flutter\_bloc

### Introduction

Bloc [\[66\]](https://pub.dev/packages/bloc) is a package developed by
Felix Angelov. It extends the core principles of BLoC and provides a
simple API, which reduces the amount of boilerplate code to work with
streams.

Additionally, the package flutter\_bloc
[\[32\]](https://pub.dev/packages/flutter_bloc) is used, which provides
a collection of widgets for Flutter to handle Blocs.

It has been developed with three core values in mind:
[\[67\]](https://bloclibrary.dev/#/whybloc)

1.  Simple
      - easy to understand and can be used by developers with varying
        skill levels
2.  Powerful
      - help make amazing, complex applications by composing them of
        smaller components
3.  Testable
      - easily test every aspect of an application so that we can
        iterate with confidence

Bloc follows the immutable state principle.

### Concepts

To understand how Bloc differentiates from the Vanilla BLoC example, you
have to take a look at the two principles in this example’s
implementation.

#### Concept of Bloc [\[68\]](https://bloclibrary.dev/#/coreconcepts)

| ![Concept of Bloc](https://i.imgur.com/cOtE6aE.jpg) |
| :-------------------------------------------------: |
|            *Figure 35: Concept of Bloc*             |

  - Events
      - Events are the input to a Bloc, provided via interaction with
        the user interface.
  - States
      - States are the output of a Bloc and represent a part of the
        application’s state. They are used inside the UI to build the
        representative UI state and redraw it when the state changes.
  - Streams
      - As previously explained in the Vanilla BLoC example, streams are
        a continuous flow of asynchronous data.
  - Blocs
      - Are the essential part of the pattern. They convert a stream of
        incoming events into a stream of outgoing states.

For more concepts like *Transitions* and *BlocDelegate* visit
bloclibrary.

#### Concepts of Flutter\_bloc [\[69\]](https://bloclibrary.dev/#/flutterbloccoreconcepts)

  - BlocBuilder
      - A widget, which requires a `Bloc` and a `builder()` function. It
        is very similar to a stream builder widget but with a *more
        straightforward API* and *less amount of boilerplate* needed.
        The builder function ***needs to return a widget in response to
        the state***. The builder function can be called multiple times.
  - BlocProvider
      - A widget that uses the provider
        [\[49\]](https://pub.dev/packages/provider) package by Rémi
        Rousselet for its dependency injection to inject a Bloc inside
        the widget tree and provide it to descendants.
  - BlocListener
      - A widget that is used to handle logic that **should only happen
        once** when the state changes. Such logic can be navigation. Its
        listener method is only called once for each state change in
        comparison to the BlocBuilder’s builder method, which is called
        multiple times.
  - BlocConsumer
      - A widget that combines a `BlocListener` and a `BlocBuilder` with
        less amount of boilerplate.

For more concepts like *MultiBlocProvider*, *MultiBlocListener*,
*RepositoryProvider* and *MultiRepositoryProvider* visit bloclibrary.

### Implementation

Let’s walk through the implementation of the `WeatherBloc` inside the
application layer and how it can be accessed in the presentation layer.

#### Application Layer

Inside the application layer, the `WeatherBloc` is specified with its
three essential concepts: *(1) events, (2) states, and (3) Bloc*.

`Weather Event` is an interface to specify two events:

1.  fetchWeatherForLocation
2.  refreshWeatherForLocation

<!-- end list -->

``` dart
...
abstract class WeatherEvent with _$WeatherEvent {
  /// Specifies a weather event to fetch weather data for a given [location].
  const factory WeatherEvent.fetchWeatherForLocation(String location) =
      FetchWeather;

  /// Specifies a weather event to refresh weather data for a given [location].
  const factory WeatherEvent.refreshWeatherForLocation(String location) =
      RefreshWeather;
}
```

*Code snippet 28: WeatherEvent Class*

`Weather State` is an interface to specify the states the Bloc can
output, which the UI uses to represent its state. It contains four
states:

1.  Initial
2.  Loading
3.  LoadingFailure
4.  Loaded (contains a `WeatherEntity`)

<!-- end list -->

``` dart
...
abstract class WeatherState with _$WeatherState {
  /// Specifies a weather state that indicates the initial state.
  const factory WeatherState.initial() = Initial;

  /// Specifies a weather state that indicates the loading state.
  const factory WeatherState.loading() = Loading;

  /// Specifies a weather state that indicates a loading failure state.
  const factory WeatherState.loadingFailure() = LoadingFailure;

  /// Specifies a weather state that indicates a successful loading state.
  const factory WeatherState.loaded(WeatherEntity weatherEntity) = Loaded;
}
```

*Code snippet 29: WeatherState Class*

Inside the `WeatherBloc` class resides the logic of the weather
functionality.

Each Bloc contains a getter for the `initial state` which, in this case,
returns `WeatherState.initial()`. Furthermore, each Bloc contains the
method `mapEventToState(WeatherEvent event)`, which is responsible to
output a stream of `WeatherState` for the corresponding `WeatherEvent`.

To keep the method `mapEventToState()` as lean as possible, you have to
delegate the logic, when a `FetchWeather` event is emitted, to the
method `_mapFetchWeatherToState()`. Inside this method, an asynchronous
call is made, and depending on the result, either
`WeatherState.loaded()` with a weather entity or
`WeatherState.loadingFailure()` is yielded. During the asynchronous
call, the weather state `WeatherState.loading()` is yielded to indicate
that an asynchronous call is taking place.

``` dart
...
class WeatherBloc extends Bloc<WeatherEvent, WeatherState> {
  final IWeatherFacade _weatherFacade;

  WeatherBloc(this._weatherFacade);

  @override
  WeatherState get initialState => const WeatherState.initial();

  @override
  Stream<WeatherState> mapEventToState(
    WeatherEvent event,
  ) async* {
    if (event is FetchWeather) {
      yield* _mapFetchWeatherToState(event);
    }
    if (event is RefreshWeather) {
      yield* _mapRefreshWeatherToState(event);
    }
  }

  /// Yields [WeatherState.loaded(weatherEntity)] with a newly created [WeatherEntity] when the weather data has been fetched successfully.
  ///
  /// Yields [WeatherState.loadingFailure()] when an error occured while fetchibg the weather data.
  Stream<WeatherState> _mapFetchWeatherToState(FetchWeather event) async* {
    yield const WeatherState.loading();
    try {
      final WeatherResponse _weatherResponse =
          await _weatherFacade.getWeatherForLocation(location: event.location);
      yield WeatherState.loaded(WeatherEntity(
          weatherResponse: some(_weatherResponse),
          city: event.location,
          lastUpdated: some(DateTime.now())));
    } catch (err) {
      yield const WeatherState.loadingFailure();
    }
  }
...
```

*Code snippet 30: WeatherBloc Class*

Now, let’s take a look at how the Bloc can be accessed in the UI.

#### Presentation Layer

The first step to access the Bloc is to use `BlocProvider` to inject an
instance of the Bloc to the widget tree. Since multiple Blocs need to be
injected at this level of the widget tree, a `MultiBlocProvider` is
used. The injection happens inside the `WeatherApp` widget, which in
this example, is named `FlutterBlocApp`.

``` dart
...
class FlutterBlocApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    // Rebuilds the MaterialApp whenever the ThemeState changes.
    return BlocBuilder<ThemeBloc, ThemeState>(
      builder: (context, themeState) {
        return MultiBlocProvider(
          providers: [
            BlocProvider<WeatherBloc>(
              create: (_) => getIt<WeatherBloc>(),
            ),
            BlocProvider<SettingsBloc>(
              create: (context) => getIt<SettingsBloc>(),
            )
          ],
          child: MaterialApp(
              title: 'Flutter Demo',
              theme: themeState.themeEntity.themeData,
              home: WeatherPage()),
        );
      },
    );
  }
}
```

*Code snippet 31: FlutterBlocApp Widget*

Inside the `Weather` widget, the Bloc is accessed using the widget
`BlocConsumer`. `BlocConsumer` is a simplified version of a
`BlocListener` with nested `BlocBuilder`.

In the listener callback, the side-effect of adapting the theme, when
the weather changes, is being handled. When the weather changes, which
is represented by the weather state `Loaded`, an event is added to the
`ThemeBloc`, which is accessed via `context.bloc<ThemeBloc>()`.

Inside the builder callback, the corresponding UI representation for the
states `LoadingFailure, Loading, Loaded` is specified.

``` dart
...
 @override
  Widget build(BuildContext context) {
    return Center(child: _buildUI(context));
  }

  Widget _buildUI(BuildContext context) {
    // Rebuilds the weather content whenever a new WeatherState is received.
    return BlocConsumer<WeatherBloc, WeatherState>(listener: (context, state) {
      if (state is Loaded) {
        final model.Weather _weather = state.weatherEntity.weatherResponse
            .getOrElse(() => null)
            .weatherCollection
            .first;
        // Adds the ThemeEvent weatherChanged to the event stream when the WeatherState is loaded.
        context.bloc<ThemeBloc>().add(
              ThemeEvent.weatherChanged(
                _weather.mapConditionToWeatherCondition(_weather.condition),
              ),
            );
        _refreshCompleter?.complete();
        _refreshCompleter = Completer();
      }
    }, builder: (context, state) {
      if (state is LoadingFailure) {
        return _buildError();
      }
      if (state is Loading) {
        return _buildLoading();
      }
      if (state is Loaded) {
        return _buildWeather(context, state);
      }
      return _buildIdle();
    });
  }
...
```

*Code snippet 32: Weather Widget in Presentation Layer*

### Advantages

  - unidirectional data flow
  - simple API
  - separation of concerns
  - reusable
  - implementation of the initial state
  - side-effects handled in listeners

### Disadvantages

  - still a lot of boilerplate
  - too much overhead for small examples
  - it takes time to understand

## Redux

### Introduction

For this example, I have used the Redux example by Brian Egan at Flutter
Samples
[\[28\]](https://github.com/brianegan/flutter_architecture_samples) as a
reference. The example uses the packages *redux*
[\[70\]](https://pub.dev/packages/redux) and *flutter\_redux*
[\[71\]](https://pub.dev/packages/flutter_redux).

Redux is based upon three principles
[\[72\]](https://redux.js.org/introduction/three-principles):

1.  Single source of truth
      - The global state of the application is stored in an object tree
        within a single store.
2.  State is read-only
      - the only way to change state is to emit an action, an object
        describing what happened.
3.  Changes are made with pure functions
      - To specify how the state is transformed by actions, you write
        pure reducers.

Redux follows the immutable state principle. The state object is
read-only and can only be changed by returning a new state object inside
a reducer.

### Concept

#### Concepts of Redux

The explanation of the following concepts is taken from the Redux
example from Flutter Architecture Samples by Brian Egan
[\[28\]](https://github.com/brianegan/flutter_architecture_samples):

##### State

The state is an immutable object that lives at the top of your widget
hierarchy within a `Store`. To create a new `State` an `Action` must be
dispatched.

##### Store

The store is passed down to all descendants via an `InheritedWidget`,
the `StoreProvider`.

##### Action

`Actions` will be picked up by a `Reducer`, which is a function that
builds and returns a new `State` based on the previous `State` and the
`Action` that was dispatched.

##### Reducer

`Reducers` are pure functions.

##### Middleware

`Middlewares` run in response to an `Action` that is dispatched and
executed before the `Reducer`. This allows you to intercept an `Action`
and fetch data in response.

##### Selector

To read data from the `State` use `selector` functions.

Let’s take a look at *Figure 36* to see Redux in action.

| ![Concept of Redux](https://i.imgur.com/YWH4pOa.jpg) |
| :--------------------------------------------------: |
|            *Figure 36: Concept of Redux*             |

The UI is a representation of the current `State`. It listens to events
from the user and dispatches an `Action` corresponding to the event.

The `Action` gets processed by a `Reducer`. Since a reducer is a pure
function, it can not handle asynchronous calls. This is where the
`Middleware` comes into play.

The `Middleware` intercepts an action and can be used to process an
asynchronous call. When the middleware is finished with the asynchronous
call, it dispatches a new `Action` which is being processed by a
reducer.

The `Reducer` returns a new state object with the data provided by the
action. With the new state object, the UI rebuilds to represent that
state.

#### Concepts of flutter\_redux

##### StoreProvider

The `StoreProvider` injects the store into the widget tree and provides
it to all descendants in need.

##### StoreConnector

`StoreConnector` is a descendant widget that gets the store from the
nearest `StoreProvider` ancestor and converts the store into a
`ViewModel`. Whenever the store emits a change event, the widget will be
rebuilt.

##### StoreBuilder

`StoreBuilder` passes down the store to a widget’s `builder()` function.

### Implementation

Let’s walk through the implementation of the Redux example.

This walkthrough will cover the implementation inside the presentation
layer as well as the implementation inside the application layer.

#### Application Layer

To keep the implementation part *lean*, only the weather relevant Redux
components are shown.

#### State

##### App State

``` dart
...
abstract class AppState with _$AppState {
  const factory AppState(
      {@required WeatherState weatherState,
      @required ThemeState themeState,
      @required SettingsState settingsState,
      @required bool isLoading}) = _AppState;

  /// Represents the initial state of the app.
  @factoryMethod
  factory AppState.initial({
    @required WeatherState weatherState,
    @required ThemeState themeState,
    @required SettingsState settingsState,
  }) =>
      AppState(
        weatherState: weatherState,
        themeState: themeState,
        settingsState: settingsState,
        isLoading: false,
      );
}
```

*Code snippet 33: AppState Class*

The app state consists of multiple smaller state objects to have a
separation in concern inside the store. For example, `WeatherState`.
This makes it easy to split the state visually into separate components.

##### Weather State

``` dart
...
abstract class WeatherState with _$WeatherState {
  const factory WeatherState({
    @required WeatherEntity weatherEntity,
    bool isRefreshing,
  }) = _WeatherState;

  /// Represents the initial state of the weather data.
  @factoryMethod
  factory WeatherState.initial({@required WeatherEntity weatherEntity}) =>
      WeatherState(weatherEntity: weatherEntity, isRefreshing: false);

  /// Represents the state of weather data when it is refreshing.
  factory WeatherState.isRefreshing({@required WeatherEntity weatherEntity}) =>
      WeatherState(weatherEntity: weatherEntity, isRefreshing: true);
}
```

*Code snippet 34: WeatherState Class*

`WeatherState` is an interface that represents the states that the
weather state can be: *(1) initial and (2) isRefreshing*. The
`WeatherEntity` contains data related to the weather, whereas
`isRefreshing` is a flag to mark if the weather data is being fetched or
refreshed.

#### Actions

``` dart
...
abstract class WeatherActions with _$WeatherActions {
  /// A `WeatherAction` that signals Redux to fetch weather.
  const factory WeatherActions.fetchWeatherAction({@required String location}) =
      FetchWeatherAction;

  /// A `WeatherAction` that signals Redux that the weather has been loaded.
  const factory WeatherActions.weatherLoadedAction(
      {@required WeatherResponse weatherResponse}) = WeatherLoadedAction;

  /// A `WeatherAction` that signals Redux that the weather could not be loaded.
  const factory WeatherActions.weatherNotLoadedAction() =
      WeatherNotLoadedAction;

  /// A `WeatherAction` that signals Redux that the weather data is refreshing.
  const factory WeatherActions.setIsRefreshingAction() = SetIsRefreshingAction;

  /// A `WeatherAction` that signals Redux to refresh the weather data.
  const factory WeatherActions.refreshWeatherAction() = RefreshWeatherAction;
}
```

*Code snippet 35: WeatherActions Class*

The interface `WeatherActions` specifies which types of actions can be
dispatched to start a process to update the weather state. Since the
state is read-only, it can only be changed by an action. Therefore, all
actions need to be specified here.

#### Middleware

``` dart
/// This middleware takes care of the asynchronous portion of
/// weather reducers.
List<Middleware<AppState>> createWeatherMiddleware(
  IWeatherFacade _weatherFacade,
) {
  final fetchWeather = _createFetchWeather(_weatherFacade);
  final refreshWeather = _createRefreshWeather(_weatherFacade);

  return [
    TypedMiddleware<AppState, FetchWeatherAction>(fetchWeather),
    TypedMiddleware<AppState, RefreshWeatherAction>(refreshWeather),
  ];
}

void Function(
  Store<AppState> store,
  FetchWeatherAction action,
  NextDispatcher next,
) _createFetchWeather(IWeatherFacade weatherFacade) {
  return (
    Store<AppState> store,
    FetchWeatherAction action,
    NextDispatcher next,
  ) {
    weatherFacade
        .getWeatherForLocation(location: action.location)
        .then((weatherResponse) {
      store.dispatch(WeatherLoadedAction(weatherResponse: weatherResponse));
    }).catchError(
      (_) => store.dispatch(
        const WeatherNotLoadedAction(),
      ),
    );
    next(action);
  };
}

void Function(
  Store<AppState> store,
  RefreshWeatherAction action,
  NextDispatcher next,
) _createRefreshWeather(IWeatherFacade weatherFacade) {
  return (
    Store<AppState> store,
    RefreshWeatherAction action,
    NextDispatcher next,
  ) {
    store.dispatch(
      const SetIsRefreshingAction(),
    );
    weatherFacade
        .getWeatherForLocation(location: citySelector(store.state))
        .then(
          (model.WeatherResponse weatherResponse) => store.dispatch(
            WeatherLoadedAction(weatherResponse: weatherResponse),
          ),
        )
        .catchError(
          (_) => store.dispatch(
            const WeatherNotLoadedAction(),
          ),
        );
    next(action);
  };
}
```

*Code snippet 36: Weather Middleware*

Since the functionalities to fetch the weather and refresh the weather
require an API call, they are asynchronous.

Due to the Redux concept, that reducers are pure functions, the action
to fetch/refresh the weather data needs to be intercepted by a
`Middleware`. The middleware intercepts the action and makes the
asynchronous call.

Depending on the result of the asynchronous call, a new `Action` is
being dispatched. The action then gets processed by its responding
reducer.

#### Reducers

##### AppReducer

``` dart
...
/// Returns the `AppState` which has all reducers combined into one.
AppState appReducer(AppState state, dynamic action) {
  return AppState(
    weatherState: weatherReducer(state.weatherState, action),
    settingsState: settingsReducer(state.settingsState, action),
    themeState: themeReducer(state.themeState, action),
    isLoading: loadingReducer(state.isLoading, action),
  );
}
```

*Code snippet 37: AppReducer Function*

`Reducers` return a new state, that represents the updated UI.

Since we can have multiple app states, the `AppState` is represented by
the result of a reducer. And since there are multiple reducers for
different actions, a collection of reducers, e.g., `weatherReducer`, is
assigned to `weatherState`.

##### WeatherReducer

``` dart
...
/// Is a collection of weather related reducers.
final Reducer<WeatherState> weatherReducer = combineReducers<WeatherState>([
  TypedReducer<WeatherState, WeatherLoadedAction>(_setWeather),
  TypedReducer<WeatherState, WeatherNotLoadedAction>(_setNoWeatherState),
  TypedReducer<WeatherState, RefreshWeatherAction>(_setIsRefreshingWeather),
]);

/// Returns a `WeatherState` which indicates that we are in a refreshing process.
WeatherState _setIsRefreshingWeather(WeatherState state, action) {
  return WeatherState.isRefreshing(weatherEntity: state.weatherEntity);
}

/// Returns a `WeatherState` after the action `WeatherLoadedAction` has been called and
/// the loaded weather data has been set.
WeatherState _setWeather(
    WeatherState weatherState, WeatherLoadedAction action) {
  return WeatherState(
    weatherEntity: WeatherEntity(
      weatherResponse: some(action.weatherResponse),
      city: action.weatherResponse.title,
      hasError: false,
      lastUpdated: some(DateTime.now()),
    ),
    isRefreshing: false,
  );
}

/// Returns a `WeatherState` to indicate that there has been an error
/// when trying to load weather data.
WeatherState _setNoWeatherState(
    WeatherState weatherState, WeatherNotLoadedAction action) {
  return WeatherState.initial(
    weatherEntity: WeatherEntity.loadingFailure(),
  );
}
```

*Code snippet 38: WeatherReducer Function*

The `weatherReducer` is a collection of reducers related to
`WeatherState`.

#### Selectors

``` dart
...
/// Returns the `WeatherResponse` of the current weather state or null
/// if none is present.
WeatherResponse weatherResponseSelector(AppState state) =>
    state.weatherState.weatherEntity.weatherResponse.getOrElse(() => null);

/// Returns the `DateTime` when the weather data was loaded last or null if it has not been yet.
DateTime lastUpdatedSelector(AppState state) =>
    state.weatherState.weatherEntity.lastUpdated.getOrElse(() => null);

/// Returns the name of the city weather data was loaded for last.
String citySelector(AppState state) => state.weatherState.weatherEntity.city;

/// Returns the `WeatherState` of the current state.
WeatherState weatherStateSelector(AppState state) => state.weatherState;
```

*Code snippet 38: Weather State related Selectors*

Sometimes it is necessary to access only single attributes from a state.
This is where `Selectors` come into play. Selectors are pure functions,
that return the specified attribute.

#### Presentation Layer

To implement Redux to a Flutter application, it needs to be initialized
at the beginning of the application - *the main*. This is the result of
its principle as a single source of truth.

``` dart
...
void main() {
  // Initialises the code generation for [get_it].
  configureInjection(Environment.prod);
  // Initialise the Redux store.
  final store = Store<AppState>(
    appReducer,
    initialState: getIt<AppState>(),
    middleware: createWeatherMiddleware(
      getIt<IWeatherFacade>(),
    ),
  );

  runApp(
    StoreProvider(
      store: store,
      child: ReduxApp(),
    ),
  );
}
```

*Code snippet 40: Redux Store Initialization*

Let’s take a look at the weather widget:

``` dart
...
@override
  Widget build(BuildContext context) {
    return Center(
      child: StoreConnector<AppState, bool>(
          converter: (store) => store.state.isLoading,
          builder: (context, isLoading) {
            if (isLoading) {
              return _buildLoading();
            }
            return _buildUI(context);
          }),
    );
  }

  Widget _buildUI(BuildContext context) {
    return StoreConnector<AppState, WeatherState>(
      builder: (BuildContext context, WeatherState weatherState) {
        if (weatherState.weatherEntity.hasError) {
          return _buildError();
        }
        if (weatherState.weatherEntity.weatherResponse.isNone()) {
          return _buildIdle();
        }
        if (weatherState.isRefreshing) {
          return _buildWeather(context, weatherState);
        }
        _refreshCompleter?.complete();
        _refreshCompleter = Completer<void>();
        return _buildWeather(context, weatherState);
      },
      converter: (Store<AppState> store) => weatherStateSelector(store.state),
    );
  }
...
```

*Code snippet 41: Weather Widget*

Due to Redux’s strict separation of concerns, the
`ProgressLoadingIndicator` had to be moved from the method `_buildUI()`
to the widget’s `build()` method. The `converter` callback from
`StoreConnector` looks for the *store* from the nearest `StoreProvider`
and returns the `isLoading` attribute. The value of `isLoading` is then
used to build either a `ProgressLoadingIndicator` or the weather UI.

In the method `_buildUI()`, a `StoreConnector` is used to connect the UI
to the Redux store. The `converter` callback returns the weather state,
which is used to determine which UI to build.

### Advantages

  - a clear separation of concerns
  - a single source of truth
  - easy to test
  - immutability

### Disadvantages

  - very complex
  - difficult to learn
  - a lot of boilerplate
  - simple functionalities require overhead to implement

## MobX

### Introduction

This example has been build with the help of Reso Coder’s written MobX
tutorial
[\[73\]](https://resocoder.com/2019/12/26/flutter-mobx-tutorial-transparent-reactive-state-management/).

> MobX is a battle tested library that makes state management simple and
> scalable by transparently applying functional reactive programming
> (TFRP). The philosophy behind MobX is very simple: *Anything that can
> be derived from the application state, should be derived.
> Automatically.* This includes the UI, data serialization, server
> communication, etc. [\[74\]](https://mobx.js.org//index.html)

Similar to Redux or Bloc, MobX has a unidirectional data flow.
Furthermore, MobX also uses the concept of a `Store` for its state and
`Actions`. But different from Redux, more than one store can be used.

|           ![MobX Data Flow](https://i.imgur.com/jLbZ564.png)           |
| :--------------------------------------------------------------------: |
| *Figure 37: Data Flow of MobX from the Official Mobx.js Documentation* |

`Actions` are fired via `Events`, which can be user interactions or
reactions. Actions are the only way to change the `State`. If `Computed
Values` are derived from the state they are updated. The state
modification automatically triggers `Reactions` if specified.

MobX follows the mutable state principle.

### Concepts

MobX consists of three core concepts: *(1) Observables, (2) Actions and
(3) Reactions* [\[75\]](https://mobx.netlify.app/concepts).

| ![MobX concepts](https://i.imgur.com/Go2v3hq.png) |
| :-----------------------------------------------: |
|           *Figure 38: Concepts of MobX*           |

`Observables` are the representatives of the reactive application state.
This means that when the data of the observable changes, it sends a
notification to its *listeners* (Observers).

`Computed Observables` are derived from `Observables`. They are based on
the philosophy of MobX.

The `Application State` is the combination of observables and computed
observables. To be more precise, the application state is the
combination of *core-state* and *derived-state*, where bservables mirror
the core-state and computed observables the derived-state.

An `Action` has to be used to change the data of an observable.
Therefore, similar to Redux, MobX uses the principle of a single source
of truth.

`Actions` can be triggered by events from the user via user interaction
or fired by a reaction. An example, for a user-triggered action, is the
tap of a button.

`Reactions` have a special place in the MobX implementation. They are
not necessarily needed in an application when the application has no
requirements to handle side effects.

Side effects are modifications of the state
[\[34\]](https://softwareengineering.stackexchange.com/questions/40297/what-is-a-side-effect).
In Flutter, an example for a side effect, is the automatic navigation to
a `Home` page after a successful login.

`Reactions` can also be used to fire `Actions` to start a specified
process.

### Implementation

For the implementation of the MobX example, three packages have to be
downloaded:

1.  mobx [\[76\]](https://pub.dev/packages/mobx)
2.  flutter\_mobx [\[77\]](https://pub.dev/packages/flutter_mobx)
3.  mobx\_codegen [\[78\]](https://pub.dev/packages/mobx_codegen)

The package `mobx` provides the concepts, logic, and interaction of MobX
to the project.

The package `flutter_mobx` provides access to the `Observable` widget.
This widget can be used to listen to observables and rebuild
automatically after the observables have been mutated.

The package `mobx_codegen` provides annotations that can be added to the
MobX code to reduce the amount of boilerplate needed. The added
annotations are:

  - **\@observable**
  - **\@computed**
  - **\@action**

As usual, the code implementation will be separated into the application
layer and presentation layer for the weather function.

#### Application Layer

To be able to use `mobx_codegen`, the `WeatherStore` class needs to be
mixed with the `Store` class. With the help of the `Store Mixin`, the
`WeatherStore` is treated as a store, and the annotations can be used.

``` dart
...
part 'weather_store.g.dart';

/// Helps to represent the state of the WeatherStore
/// for network requests.
enum StoreState { initial, loading, hasData, hasError }

/// Used in MobX to manage the state of weather related data.
@lazySingleton
class WeatherStore extends _WeatherStore with _$WeatherStore {
  WeatherStore({
    @required IWeatherFacade weatherFacade,
    @required ThemeStore themeStore,
    @required WeatherEntity weatherEntity,
  }) : super(
          weatherFacade,
          themeStore,
          weatherEntity,
        );
}

abstract class _WeatherStore with Store {
  final IWeatherFacade _weatherFacade;
  final ThemeStore _themeStore;
  _WeatherStore(
    this._weatherFacade,
    this._themeStore,
    this.weatherEntity,
  );

  /// A MobX observable future to help represent the state of the store
  @observable
  ObservableFuture<WeatherResponse> _weatherResponseFuture;

  /// A MobX observable for `WeatherEntity`.
  @observable
  WeatherEntity weatherEntity;

  /// A MobX computed value that computes the current `location` provided by
  /// the weather entity or `null` if none is present.
  @computed
  String get location {
    return weatherEntity.weatherResponse.getOrElse(() => null).title;
  }

  /// A MobX computed value that computes the `lastUpdated` property provided by
  /// the weather entity or `null` if none is present.
  @computed
  DateTime get lastUpdated {
    return weatherEntity.lastUpdated.getOrElse(() => null);
  }

  /// A MobX computed value that computes the current `state` of the store
  /// with the current state of weather response observable future.
  @computed
  StoreState get state {
    if (_weatherResponseFuture == null) {
      return StoreState.initial;
    }
    if (_weatherResponseFuture.status == FutureStatus.rejected) {
      return StoreState.hasError;
    }
    if (_weatherResponseFuture.status == FutureStatus.pending) {
      if (weatherEntity.weatherResponse.isSome()) {
        return StoreState.hasData;
      }
      return StoreState.loading;
    }
    return StoreState.hasData;
  }

  /// A MobX computed value that computes the current `WeatherCondition` provided by
  /// the weather entity.
  @computed
  WeatherCondition get weatherCondition {
    final Weather _weather = weatherEntity.weatherResponse
        .getOrElse(() => null)
        .weatherCollection
        .first;
    return _weatherFacade.getWeatherConditionForWeather(weather: _weather);
  }

  /// A MobX action that signals MobX to fetch new weather data.
  ///
  /// It updates [_weatherEntity] and [_weatherResponseFuture] to match the progress.
  ///
  /// After updating the progress it calls [weatherChanged] to signal MobX that the
  /// weather has been changed and the theme needs to be updated.
  @action
  Future getWeather(String location) async {
    weatherEntity = WeatherEntity.initial();
    _weatherResponseFuture = ObservableFuture(
      _weatherFacade.getWeatherForLocation(location: location),
    );
    final WeatherResponse _wr = await _weatherResponseFuture;
    weatherEntity = WeatherEntity(
      weatherResponse: some(_wr),
      city: location,
      lastUpdated: some(DateTime.now()),
    );
    _weatherChanged();
}
...
```

*Code snippet 42: MobX WeatherStore Class*

As most mutable state management solutions, MobX does not implement a
way to handle *initial state*, and the developer has to decide how to
handle it himself. In this example, an `enum` has been created to
represent the state of the store.

#### Presentation Layer

The weather store has to be injected into the widget tree to access it
in the application. The injection is done with the help of the
`provider` package inside the `WeatherApp` widget.

``` dart
...
class MobxApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final ThemeStore _themeStore = Provider.of<ThemeStore>(context);
    return MultiProvider(
      providers: [
        Provider<WeatherStore>(
          create: (context) => getIt<WeatherStore>(),
        ),
        Provider<SettingsStore>(
          create: (context) => getIt<SettingsStore>(),
        )
      ],
      child: Observer(
        builder: (_) {
          return MaterialApp(
            title: 'Flutter Demo',
            theme: _themeStore.theme,
            home: WeatherPage(),
          );
        },
      ),
    );
  }
}
```

*Code snippet 43: MobxApp Widget*

After the weather store has been injected, it can be accessed in any
descendant in the tree.

In the method `_buildUI()` the observable widget, provided by
`flutter_mobx,` comes into action.

``` dart
...
 WeatherStore _weatherStore;

...

  @override
  Widget build(BuildContext context) {
    return Center(child: _buildUI(context));
  }

  Widget _buildUI(BuildContext context) {
    _weatherStore = Provider.of<WeatherStore>(context);
    return Observer(builder: (_) {
      if (_weatherStore.state == StoreState.initial) {
        return _buildIdle();
      }
      if (_weatherStore.state == StoreState.hasError) {
        return _buildError();
      }
      if (_weatherStore.state == StoreState.loading) {
        return _buildLoading();
      }
      _refreshCompleter?.complete();
      _refreshCompleter = Completer<void>();
      return _buildWeather();
    });
  }
...
```

*Code snippet 44: MobX Weather Widget*

The `builder()` function of the observable widget will be monitored by
MobX. It tracks all observables and computed observables inside it,
which, in this example, is the computed observable `state`. Whenever a
tracked observable or computed observable changes, the widget gets
rebuilt.

### Advantages

  - no unnecessary boilerplates
      - focus on the key features
      - more “magic”
  - easy to learn
  - easy to use

### Disadvantages

  - no mutation history for undo/redo
  - more “magic”
      - a lot of logic happens in MobX internally
      - difficult to debug

## States Rebuilder

### Introduction

The example has been build following the written tutorial *States
Rebuilder - ZERO Boilerplate Flutter State Management* by Reso Coder
[\[79\]](https://resocoder.com/2019/12/30/states-rebuilder-zero-boilerplate-flutter-state-management/).

`States Rebuilder` is a state management solution, that is purely
written in Dart and comes with an integrated `Dependency Injection`
approach.

States Rebuilder can be used as a mutable or immutable state management
solution. Therefore, it follows both principles. In this example, it is
used as a mutable state management solution.

### Concept

The concepts of States Rebuilder are taken out of the *README.md* of the
official dart package
[\[80\]](https://pub.dev/packages/states_rebuilder).

States Rebuilder implements the **Observer-Observable-Pattern**.

The Observer-Observable-Pattern is a design pattern in object-oriented
software that specifies a distinct behavior. The behavior is a
one-to-many relationship, where the change of the *one (Observable)*
notifies the *many (Observers)*, which triggers an automatic update
[\[81\]](http://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612/ref=ntt_at_ep_dpi_1).

`ReactiveModel` is the representation of the observable, which multiple
observers can listen to.

#### ReactiveModel

`ReactiveModel` is an abstract class, which id wrapped around a
`singleton`. A singleton “ensure a class only has one instance, and
provide a global point of access to it”
[\[81\]](http://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612/ref=ntt_at_ep_dpi_1).

The `ReactiveModel` exposes specified getters to obtain the **last
state** of the singleton (`state`, `value`) and getters to track **the
state** of the singleton (`isIdle`, `isWaiting`, `hasError` and
`hasData`). Furthermore, it exposes two methods to **mutate the state**
of the singleton (`setState`, `setValue`).

The singleton can also be accessed as a simple model without the
provided getters and methods of the *ReactiveModel*.

#### StateBuilder

*Is one out of four observer widgets*, which can be used to connect the
UI to a `ReactiveModel`. The other three observer widgets are:

  - WhenRebuilder
  - WhenRebuilderOr
  - OnSetStateListener

`WhenRebuilder` enforces the implementation of UI-response for each of
the four state states, e.g., `isIdle`.

`WhenRebuilderOr`, in contrast to `WhenRebuilder`, enforces the
implementation of a `builder()` function and optional parameters for
`isIdle` etc.

`OnSetStateListener` is used to react to *side-effects*. It reacts to
notifications from its defined observables like any other observer in
States Rebuilder. It differs from the others by having a `child`
parameter instead of a `builder` parameter. The difference in these
parameters is that `child` will not be rebuilt when the observer
receives notifications from its observables.

#### Injector

`Injector` is a stateful widget that is used to register and unregister
`Models/ReactiveModels`, interfaces and flavors. It provides getters to
access a registered instance in any descendant in the widget tree.

### Implementation

For the example the package `states_rebuilder`
[\[80\]](https://pub.dev/packages/states_rebuilder) has to be added to
the pubspec.yaml file.

As usual, the code implementation will be separated into the application
layer and presentation layer for the weather function.

#### Application Layer

In states rebuilder, the model is usually named `store`. Therefore, in
the example, the model for weather-related functionality is called
`WeatherStore`.

Inside the `WeatherStore` class, no extension or mixin has to be
implemented since a `ReactiveModel will wrap it`.

``` dart
...
/// Used by the reative model in by states_provider.
class WeatherStore {
  /// Holds a reference to `WeatherRepositoryFacade` in the infrastructure layer where the
  /// interface `IWeatherFacade` is implemented.
  final IWeatherFacade _weatherFacade;
  WeatherStore(this._weatherFacade, this._weatherEntity);

  WeatherEntity _weatherEntity;
  WeatherEntity get weatherEntity => _weatherEntity;

  /// Fetches the weather for given [location]. It handles the
  /// updating of the [WeatherEntity] and delegates the
  /// updating of the theme to the `ThemeStore`.
  Future<void> fetchWeatherForLocation(String location) async {
    _weatherEntity = WeatherEntity.initial();
    final WeatherResponse _wr =
        await _weatherFacade.getWeatherForLocation(location: location);
    _weatherEntity = _weatherEntity.copyWith(
      weatherResponse: some(_wr),
      city: location,
      lastUpdated: some(DateTime.now()),
    );
  }

  /// Refreshes the weather for given [location]. It handles the
  /// updating of the [WeatherEntity] and delegates the
  /// updating of the theme to the `ThemeStore`.
  Future<void> refreshWeatherForLocation(String location) async {
    final WeatherResponse _wr =
        await _weatherFacade.getWeatherForLocation(location: location);
    _weatherEntity = _weatherEntity.copyWith(
      weatherResponse: some(_wr),
      city: location,
      lastUpdated: some(DateTime.now()),
    );
  }

  /// Returns the `WeatherCondition` for the current weather.
  WeatherCondition getWeatherCondition() {
    final Weather _weather = _weatherEntity.weatherResponse
        .getOrElse(() => null)
        .weatherCollection
        .first;
    return _weather.mapConditionToWeatherCondition(_weather.condition);
  }
}
```

*Code snippet 45: States Rebuilder WeatherStore Class*

In the method `_weatherChanged()`, the method `setState()` provided by
the `ReactiveModel` class is used to mutate the state of the store and
imply a notification to its observable.

#### Presentation Layer

To access the `WeatherStore` inside the application, it needs to be
injected into the widget tree.

This injection takes place inside the `StatesRebuilderApp` widget a.k.a.
`WeatherApp` widget.

``` dart
...
/// Injects the widget tree with a `ReactiveModel` to manage
/// the `weather` state and `settings` state.
class StatesRebuilderApp extends StatelessWidget {
  final _themeStore = Injector.getAsReactive<ThemeStore>();
  @override
  Widget build(BuildContext context) {
    return Injector(
      inject: [
        Inject<WeatherStore>(
          () => WeatherStore(
            getIt<IWeatherFacade>(),
            getIt<WeatherEntity>(),
          ),
        ),
        Inject<SettingsStore>(
          () => SettingsStore(
            getIt<SettingsEntity>(),
          ),
        )
      ],
...
```

*Code snippet 46: StatesRebuilderApp Widget*

The injector widget is used to get the instance of weather store as
`ReactiveModel`, to access the weather store inside the weather widget.

``` dart
...
class _WeatherState extends State<Weather> {
  Completer<void> _refreshCompleter;
  final ReactiveModel<ThemeStore> _reactiveThemeStoreModel =
      Injector.getAsReactive<ThemeStore>();
  final ReactiveModel<WeatherStore> _reactiveWeatherStoreModel =
      Injector.getAsReactive<WeatherStore>();

  @override
  void initState() {
    super.initState();
    _refreshCompleter = Completer<void>();
  }

  @override
  Widget build(BuildContext context) {
    return OnSetStateListener<WeatherStore>(
      models: [_reactiveWeatherStoreModel],
      onData: (context, _) {
        _refreshCompleter?.complete();
        _refreshCompleter = Completer();
        return _reactiveThemeStoreModel.setState((store) =>
            store.mapWeatherConditionToTheme(
     _reactiveWeatherStoreModel.state.getWeatherCondition()));
      },
      child: Center(
        child: _buildUI(context),
      ),
    );
  }

  Widget _buildUI(BuildContext context) {
    return StateBuilder<WeatherStore>(
        models: [_reactiveWeatherStoreModel],
        builder: (context, reactiveModel) {
          return reactiveModel.whenConnectionState(
              onIdle: () => _buildIdle(),
              onWaiting: () {
                return reactiveModel.state.weatherEntity.weatherResponse
                        .isSome()
                    ? _buildWeather()
                    : _buildLoading();
              },
              onData: (store) {
                _refreshCompleter?.complete();
                _refreshCompleter = Completer();
                return _buildWeather();
              },
              onError: (_) => _buildError());
        });
  }
...
```

*Code snippet 47: States Rebuilder Weather Widget*

The observer widget `StateBuilder` is implemented inside the method
`_buildUI()`.

The `ReactiveModel` `_reactiveWeatherStoreModel` is registered as the
only observable with the parameter `models`. Therefore the UI gets
rebuilt whenever `StateBuilder` receives a notification from
`WeatherStore`.

Inside the `builder` parameter, the attribute `whenConnectionState` of
`reactiveModel` (in this case, the `ReactiveModel` registered in
`models`) is used to handle different connections states, e.g.,
`isIdle`, and build the corresponding UI.

### Advantages

  - all-in-one package
  - easy to use
  - easy to learn
  - no unnecessary boilerplate

### Disadvantages

  - strongly coupled to its own `Dependency Injection`
      - all-or-nothing solution
  - hard to master


<p align="right">
<a href="https://github.com/eddiesTime/sme_app/wiki/400-Evaluation">Next Chapter ></a>
</p>

<p align="center">
<a href="#contents-of-the-section">Back to Top</a>
</p>