# Create your first VIPER module

Welcome to the first tutorial! We will give you a hands-on through the core concepts of VIPER from Nimble. As part of the tutorial, you'll be building a simple project with just only a login screen using the VIPER architecture pattern.

## Audience

This tutorial is for iOS developers who already know how to develop an iOS application. We only focus on the VIPER pattern, we will not explain about iOS technical.

## Goal

The goal of this tutorial is to understand the parts of a VIPER module, how they interact and communicate with each other. At the end of this tutorial, we should have an app that launches into a login screen where the user can type in email, password, and tap on a login button. Tapping the button should then show an alert with the message "Login Successful!".

## Prerequisites

Before reading any further, please check the tooling page to install the Xcode templates for easy follow our tutorial.

## Create the iOS project

First, we need to create an iOS project `Tutorial1` with this structure (for easy to follow out steps)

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

### Create a Login screen

Normally, we will create a VIPER module based on a screen, you can follow these steps to create your first module:

1. Create a group `Login` in the `Modules` group
2. Select the `New File...` menu item on the Login group.

    ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bb48fdec-4221-4d2d-afb9-c3c95ce9ee48/Screen_Shot_2021-05-26_at_10.37.07.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bb48fdec-4221-4d2d-afb9-c3c95ce9ee48/Screen_Shot_2021-05-26_at_10.37.07.png)

3. Select the Xcode VIPER templates

    ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/856703ed-37f6-48ed-802f-50c8965898ab/Screen_Shot_2021-05-26_at_10.38.00.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/856703ed-37f6-48ed-802f-50c8965898ab/Screen_Shot_2021-05-26_at_10.38.00.png)

4. Name the new VIPER `Login` and please ignore about *Sourcery Annotation for protocols*

    ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/81e14189-f00c-4403-94a2-45eb0bdd229d/Screen_Shot_2021-05-26_at_10.39.48.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/81e14189-f00c-4403-94a2-45eb0bdd229d/Screen_Shot_2021-05-26_at_10.39.48.png)

5. Press `Create` to create files and make sure they are saved into the `Login` folder.

### Understanding VIPER module

# Tutorial complete

You can find the source files [here](https://github.com/nimblehq/viper-demo/tutorials/tutorial1). Follow the `README.md` to install and open the project to check the final code.