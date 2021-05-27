# Create your first VIPER module

Welcome to the first tutorial! We will give you a hands-on through the core concepts of VIPER from Nimble. As part of the tutorial, you'll build a simple project with just a login screen using the VIPER architecture pattern.

## Audience

This tutorial is for iOS developers who already know how to develop an iOS application. We only focus on the VIPER pattern, and we will not explain iOS technicals.

## Goal

This tutorial aims to understand the parts of a VIPER module and how they interact and communicate. At the end of this tutorial, we should have an app that launches into a login screen where the user can type in email, password, and tap on a login button. Tapping the button should then show an alert with the message "Login Successful!".

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6db187cf-7c12-4f8a-a6d2-91dcad232660/Screen_Shot_2021-05-26_at_22.26.51.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6db187cf-7c12-4f8a-a6d2-91dcad232660/Screen_Shot_2021-05-26_at_22.26.51.png)

## Prerequisites

Before reading any further, please check the tooling page to install the Xcode templates for easy follow-up.

## Create the iOS project

First, we need to create an iOS project call `Tutorial1` with this structure (for easy to follow out steps)

```
Tutorial1
├─ Application
│  ├─ AppDelegate
|  │  ├─ AppDelegate.swift
|  │  └─ SceneDelegate.swift
│  ├─ Configuration
|  │  └─ Info.plist
│  └─ Resources
|     ├─ Assets.xcassets
|     └─ LaunchScreen.storyboard
├─ Interactors
│  └─ // empty folder
└─ Modules
   └─ // empty folder
```

### Create The Login screen

Normally, we will create a VIPER module based on a screen. You can follow these steps to create your first module:

1. Create a group `Login` in the `Modules` group
2. Select the `New File...` menu item on the Login group.

    ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bb48fdec-4221-4d2d-afb9-c3c95ce9ee48/Screen_Shot_2021-05-26_at_10.37.07.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bb48fdec-4221-4d2d-afb9-c3c95ce9ee48/Screen_Shot_2021-05-26_at_10.37.07.png)

3. Select the `VIPER Module Compact` templates

    ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/856703ed-37f6-48ed-802f-50c8965898ab/Screen_Shot_2021-05-26_at_10.38.00.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/856703ed-37f6-48ed-802f-50c8965898ab/Screen_Shot_2021-05-26_at_10.38.00.png)

4. Name the new VIPER `Login` and please ignore about *Sourcery Annotation for protocols*

    ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/81e14189-f00c-4403-94a2-45eb0bdd229d/Screen_Shot_2021-05-26_at_10.39.48.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/81e14189-f00c-4403-94a2-45eb0bdd229d/Screen_Shot_2021-05-26_at_10.39.48.png)

5. Press `Create` to create files and make sure they are saved into the `Login` folder.

### Understanding VIPER module

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4ef393a8-6e59-4a41-b27f-c614e32da816/Blank_diagram-2.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4ef393a8-6e59-4a41-b27f-c614e32da816/Blank_diagram-2.png)

We have generated all the classes for the `Login` module except Interactor. We need to define all use cases that the module will apply, the add Interactor based on a use case into the module.

With the login screen, we have one use case, it's `login` action.

We create an `Interactor` based on the login use case, same as creating a VIPER module. You can follow these steps:

1. Select the `New File...` menu item on the Interactors group.
2. Select the `VIPER Interactor` templates.
3. Name the new Interactor based on the name of the use case  `Login`.
4. Press `Create` to create the file `LoginInteractor` and make sure they are saved into the `Interactors` folder.

Now we have all the needed classes for the Login screen:

- The `LoginInteractor` conforms to `LoginInteractorInput` to implement the business logic of the use case and uses `LoginInteractorOutput` protocol to communicate with Presenter.
- The `LoginRouter` conforms to `LoginRouterInput` to implement the router logic to navigate to another module. We will not navigate to another screen in this tutorial, so we don't care this class.
- The `LoginPresenter` use the `LoginViewInput` protocol to communicate with `LoginViewComtroller`.
- The `LoginViewController` uses `LoginViewOutput` protocol to communicate with Presenter.
- The `LoginModule` is a wrapper, that contains all parts of VIPER modules: View, Presenter, Router, Interactor.

### Implement LoginInteractor - Login Use Case

First, we need to implement the login use case, and we define its input and output.

```swift
protocol LoginInteractorInput: AnyObject {

    func login(email: String, pass: String)
}

protocol LoginInteractorOutput: AnyObject {

    func userDidLogin()
    func userDidFailToLogin(message: String)
}
```

then implement it in LoginInteractor class

```swift
final class LoginInteractor {

    weak var output: LoginInteractorOutput?
}

// MARK: - LoginInteractorInput

extension LoginInteractor: LoginInteractorInput {

    func login(email: String, pass: String) {
        guard email.isEmail && !pass.isEmpty else {
            output?.userDidFailToLogin(message: "Invalid inputs")
            return
        }
        // just fake login logic
        if email.lowercased() == "admin@admin.admin" && pass.lowercased() == "admin" {
            output?.userDidLogin()
        } else {
            output?.userDidFailToLogin(message: "Wrong email or password!")
        }
    }
}
```

After implementing the `LoginInteractor`, we need to connect it with the `LoginModule`

1. Add `LoginInteractor` into `LoginPresenter`

```swift
final class LoginPresenter {

...
    let loginInteractor: LoginInteractor
...

    init(..., loginInteractor: LoginInteractor) {
...
        self.loginInteractor = loginInteractor
    }
}
```

2. Add `LoginInteractor` into `LoginModule`

    ```swift
    final class LoginModule {

    		...
        let loginInteractor: LoginInteractor
    		...

        init() {
            loginInteractor = LoginInteractor()
            ...
            presenter = LoginPresenter(router: router, loginInteractor: loginInteractor)
    			...
            loginInteractor.output = presenter
        }
    }
    ```

Now we can use `LoginInteractor` into `LoginPresenter`.

### Login Screen UI

Below is the UI we want to build, we will need to modify the LoginViewController. To save time, you can use our code and make sure to `import SnapKit`.

Please check the function `configure()` to configure the layout and views for the view controller.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6db187cf-7c12-4f8a-a6d2-91dcad232660/Screen_Shot_2021-05-26_at_22.26.51.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6db187cf-7c12-4f8a-a6d2-91dcad232660/Screen_Shot_2021-05-26_at_22.26.51.png)

After setup, we need to define the function `loginButtonDidTap(email: String, pass: String)` in the protocol `LoginViewOutput` to hook up our view controller to call the ouput when the login button is pressed.

```swift
@objc private func loginButtonDidTap() {
		let email = emailField.text ?? ""
		let pass = passField.text ?? ""
		output?.loginButtonDidTap(email: email, pass: pass)
}
```

### Implement Presenter

The `LoginPresenter` conforms the protocol `LoginViewOutput`, we will implement the function `loginButtonDidTap(email: String, pass: String)` by using `loginInteractor`

```swift
func loginButtonDidTap(email: String, pass: String) {
		loginInteractor.login(email: email, pass: pass)
}
```

The `LoginPresenter` also conforms the protocol `LoginInteractorOutput`, that is output from the `LoginInteractor`. You can add some log or follow our code to add an alert.

# Tutorial complete

Congratulations! You have just created your first VIPER module. If you build and run our project now, you will see the login screen with the login button.

After input email `admin@admin.admin` and password `admin` and tapping the login button, you'll see the alert with message `"Login Successful!"`

You can find the source files [here](https://github.com/nimblehq/viper-demo/tutorials/tutorial1). Follow the `README.md` to install and open the project to check the final code from our team.