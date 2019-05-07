# Microsoft Teams manifest version support

The Microsoft Teams Apps generator supports the following Microsoft Teams Apps manifest versions:

* **1.3** - latest supported version
* **devPreview** - includes unsupported developer preview features of Microsoft Teams, generally not recommended for productions scenarios

When creating a new app using the generator you will be asked which version to use.

## Changing version using the generator

The Yeoman generator supports changing the version of your scaffolded project, without you modifying the manifest file, and ensuring that all necessary changes in the manifest file is done automatically.

To upgrade an existing project, re-run the generator (`yo teams`) in your project folder. You will be asked if you want to continue running the generator and following that you will be given the option of upgrading the version. This upgrade option will only be shown if there is a supported way of upgrading.

![](images/upgrade-manifest-version.png)

> NOTE: if you made substantial changes to the project this operation might fail. Recommended is to have your project under version control, so that you can roll back any changes made.

## Currently supported upgrade paths

The following versions can be upgraded using the generator.

| Source version | Target version |
|----------------|----------------|
| 1.3 | devPreview |