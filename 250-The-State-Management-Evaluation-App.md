##### Contents of the Section

  - [Introduction](#introduction)
  - [Weather App](#weather-app)
     - [Additional Packages that Will Be Used](#additional-packages-that-will-be-used)

## Introduction

To evaluate multiple state management solutions, I had to find a way to
compare them. For this purpose, I choose to build an app with
*predefined functionalities*. That sets a goal to achieve and
requirements that SMSs had to fulfill. By having an app with predefined
functionalities/requirements, the state management solutions can be
directly compared in a specified scenario.

## Weather App

Since I want to focus on the SMS part, I don’t want to spend a lot of
time planning an app. So I have chosen to use the Weather App, build in
the tutorial by Felix Angelov, as my foundation
[\[31\]](https://bloclibrary.dev/#/flutterweathertutorial).

The reason for this example app is that I have started the project with
previous knowledge about the flutter\_bloc
[\[32\]](https://pub.dev/packages/flutter_bloc) package, which was also
created by Felix. And furthermore, because I like the app’s UI.

Take a look at the .gif of the weather app at bloclibrary
[\[33\]](https://bloclibrary.dev/#/) to get a first glimpse at what will
be built:

| ![Weather App](https://i.imgur.com/cgB1wse.gif) |
| :---------------------------------------------: |
|          *Figure 28: Weather App .gif*          |

From the .gif, you can take the four key features our application
offers:

1.  Fetch weather from an API on the search page
2.  Update the app theme to match the weather condition
3.  Toggle the temperature measurement unit on the settings page
4.  Refresh the weather by using a pull-down gesture on the weather page

These four features have to be implemented by each state management
solution, including their side effects
[\[34\]](https://softwareengineering.stackexchange.com/questions/40297/what-is-a-side-effect)
like the loading indicator when weather data is being fetched.

Since I already knew how to implement the BLoC pattern with the help of
flutter\_bloc, I’ve decided to start the evaluation process by rewriting
the example app to use Flutter’s own state management solution -
stateful widgets. From that point forward, the rewritten example app, in
this context vanilla app, has been used as a foundation to rewrite the
application using a different state management solution.

A simplified version of our example apps widget tree can be seen in
*Figure 29*:

| ![Weather App Widget Tree](https://i.imgur.com/uM2ab31.jpg) |
| :---------------------------------------------------------: |
|            *Figure 29: Weather App Widget Tree.*            |

The application consists of three screens: *(1) WeatherPage, (2)
LocationSearchPage, and (3) SettingsPage*.

### Additional Packages that Will Be Used

Before I finish this chapter, I want to mention some additional packages
used to create the examples. These packages are:

  - Freezed [\[35\]](https://pub.dev/packages/freezed)
      - Generates code to help to deal with immutable classes and
        provides a simple API to use.
  - Injectable [\[36\]](https://pub.dev/packages/injectable)
      - a convenient code generator for the get\_it package
  - GetIt [\[37\]](https://pub.dev/packages/get_it)
      - “Simple direct Service Locator that allows to decouple the
        interface from a concrete implementation and to access the
        concrete implementation from everywhere in your App”. It is used
        for Dependecy Injection.
  - Dartz [\[38\]](https://pub.dev/packages/dartz)
      - adds functional programming principles to dart
  - build\_runner [\[39\]](https://pub.dev/packages/build_runner)
      - a build system to generate dart files
  - injectable\_generator
    [\[40\]](https://pub.dev/packages/injectable_generator)
      - a generator to create code for injectable related annotations

Reso Coder’s DDD example motivated me to use of these packages. It
provides our application with the criteria: *How does the state
management solution work with the other packages used by the
application*.

This covers the methodology chapter. The next chapter -
[Results](https://github.com/eddiesTime/sme_app/wiki/300-results) covers the results of the implementation.

<p align="right">
<a href="https://github.com/eddiesTime/sme_app/wiki/300-Results">Next Chapter ></a>
</p>

<p align="center">
<a href="#contents-of-the-section">Back to Top</a>
</p>