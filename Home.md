This wiki provides an overview of VIPER. Work through the tutorials to understand more about VIPER from Nimble.

# What is VIPER for?

VIPER is an application of **Clean Architecture** to iOS apps.

The word VIPER is a backronym for `View`, `Interactor`, `Presenter`, `Entity`, and `Router`.

The VIPER provides:
- **Isolation**. Individual VIPER classes have distinct responsibilities like routing, business, view logic.
- **Testability**. Classes must be easy to unit test.
- **Scalability**. VIPER is an architecture pattern that supports scaling to developers working on the same codebase and dozen VIPER modules.
- **Tooling**. XCode templates improve developer productivity for teams.

# Parts of a VIPER module

![Parts of a VIPER module](https://github.com/nimblehq/viper/blob/assets/documentation/viper-parts.jpg)

## Interactor

An interactor contains the business logic as specified by **a single use case**.

## Presenter

A presenter contains view logic for preparing content for display by translating business models into view models (as received from the Interactor) and for reacting to user inputs (by requesting new data from the Interactor).

A presenter can connect with multiple interactors.

## View(Controller)

A view(controller) displays what it is told to by the Presenter and relays user input back to the Presenter. View build and update the UI. This includes laying out UI components, handing user interaction, filling UI components with view models, and animations.

## Router

A router contains navigation logic for describing which screens are shown in which order.

## Entity

An entity contains basic model objects used by the Interactor.

# How we work with a VIPER module

![each-module](https://github.com/nimblehq/viper/blob/assets/documentation/each-module.jpg)

# Communication Between VIPERs

![modules](https://github.com/nimblehq/viper/blob/assets/documentation/modules.jpg)

# VIPER Tooling

Code generation: [Xcode Templates](https://github.com/nimblehq/viper-demo/tree/master/tooling) for creating a new VIPER module and accompanying tests.

# Where to Go From Here

We highly encourage you to run through each of the tutorials. You can find them in the side pane of this wiki.