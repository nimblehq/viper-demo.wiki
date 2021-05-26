# Xcode Templates

Nimble iOS developers have created Xcode templates to generate VIPER scaffolding and test scaffolding.

## Installation Instructions

To install the Xcode templates, run the `[install.sh](http://install.sh)` shell script in [tooling](https://github.com/nimblehq/viper-demo/tree/master/tooling) folder to copy the templates to the Xcode templates folder. After running the install.sh file, when adding a new file in Xcode, the VIPER group will show up.

<img src="https://github.com/nimblehq/viper-demo/blob/assets/documentation/viper-templates.png?raw=true" alt="VIPER templates" width="400"/>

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

<img src="https://github.com/nimblehq/viper-demo/blob/assets/documentation/module-templates.png?raw=true" alt="VIPER module templates" width="400"/>

<img src="https://github.com/nimblehq/viper-demo/blob/assets/documentation/interactor-templates.png?raw=true" alt="Interactor templates" width="400"/>

## Generating VIPER Spec Classes

Same with VIPER scaffolding, in test target, to generate the test scaffolding, choose `VIPER Module Spec` and `VIPER Interactor Spec`.