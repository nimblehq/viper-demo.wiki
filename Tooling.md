# Xcode Templates

Nimble iOS developers have created Xcode templates to generate VIPER scaffolding and test scaffolding.

## Installation Instructions

To install the Xcode templates, run the `[install.sh](http://install.sh)` shell script in [tooling](https://github.com/nimblehq/viper-demo/tree/master/tooling) folder to copy the templates to the Xcode templates folder. After running the install.sh file, when adding a new file in Xcode, the VIPER group will show up.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4978ed00-65c0-4745-9a2f-869fd80145ff/Screen_Shot_2021-05-26_at_00.53.04.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4978ed00-65c0-4745-9a2f-869fd80145ff/Screen_Shot_2021-05-26_at_00.53.04.png)

## Generating VIPER Classes

After installing templates, VIPER can be added with the `New File...` command in Xcode. We have separated VIPER scaffolding into 2 templates. 

The first templates (`VIPER Module Compact`) will generate:

- [ModuleName]View
- [ModuleName]Presenter
- [ModuleName]Router

The second templates (`VIPER Interactor`) will generate:

- [UseCaseName]Interactor

In some cases, a VIPER module can reuse a defined Interactor, so we don't need to add an Interactor in a module at the beginning, that's why we have 2 Xcode templates.

We also put _[Sourcery](https://github.com/krzysztofzablocki/Sourcery) Annotation for protocols_ as default when generating VIPER scaffolding.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/127c4e57-0947-4253-bcc6-ed2893577aed/Screen_Shot_2021-05-26_at_00.47.38.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/127c4e57-0947-4253-bcc6-ed2893577aed/Screen_Shot_2021-05-26_at_00.47.38.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/43d007ac-c9bd-438f-9bc0-cf892bb3c913/Screen_Shot_2021-05-26_at_00.47.57.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/43d007ac-c9bd-438f-9bc0-cf892bb3c913/Screen_Shot_2021-05-26_at_00.47.57.png)

## Generating VIPER Spec Classes

Same with VIPER scaffolding, in test target, to generate the test scaffolding, choose `VIPER Module Spec` and `VIPER Interactor Spec`.