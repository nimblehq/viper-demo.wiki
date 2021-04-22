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

- **Entity**: contains basic model objects used by the Interactor.
- **Interactor**: contains the business logic as specified by a use case.
- **Presenter**: contains view logic for preparing content for display (as received from the Interactor) and for reacting to user inputs (by requesting new data from the Interactor).
- **Router**: contains navigation logic for describing which screens are shown in which order.
- **View**: displays what it is told to by the Presenter and relays user input back to the Presenter.

![Parts of a VIPER module](https://github.com/nimblehq/viper/blob/assets/documentation/viper-parts.jpg)

