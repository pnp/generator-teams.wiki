# Microsoft Teams manifest version support

The Microsoft Teams Apps generator supports the following Microsoft Teams Apps manifest versions:

* **1.6**
* **1.7**
* **1.8** - latest supported version (default)
* **devPreview** - includes unsupported developer preview features of Microsoft Teams, generally not recommended for productions scenarios

When creating a new app using the generator you will be asked which version to use.

## Changing version using the generator

The Yeoman generator supports changing the version of your scaffolded project, without you modifying the manifest file, and ensuring that all necessary changes in the manifest file is done automatically.

To upgrade an existing project, re-run the generator (`yo teams`) in your project folder. You will be asked if you want to continue running the generator and following that you will be given the option of upgrading the version. This upgrade option will only be shown if there is a supported way of upgrading.

![](images/upgrade-manifest-version.png)

> NOTE: if you made substantial changes to the project this operation might fail. Recommended is to have your project under version control, so that you can roll back any changes made.

## Currently supported upgrade paths

The following versions can be upgraded using the generator.

| Source version | Target versions | Comment |
|----------------|----------------|---|
| `1.3` | `1.4`, `1.5`, `devPreview` | Not longer available in Yo Teams since v 2.14.0 |
| `1.4` | `1.5`, `devPreview` | Not longer available in Yo Teams since v 2.14.0 |
| `1.5` | `1.5`, `devPreview` | Not longer available in Yo Teams since v 2.16.0 |
| `1.6` | `1.7`, `1.8`, `devPreview` | |
| `1.7` | `1.8`, `devPreview` | |
| `1.8` | `devPreview` | |
| `devPreview` | n/a | |

## Feature support for the different versions

This table describes what features are supported, and implemented in the generator, for the different versions of the Microsoft Teams manifest

| Version | Tab | Connectors | Bots | Outgoing Webhooks | Messaging Extensions | Localization |
|---------|-----|------------|------|-------------------|----------------------|--------------|
| `1.6` | Yes + SharePoint config+ static/personal, SSO | Yes | Yes | Yes | Search and action based, and context | Yes |
| `1.7` | Yes + SharePoint config+ static/personal, SSO | Yes | Yes | Yes | Search and action based, and context | Yes |
| `1.8`| Yes + SharePoint config+ static/personal, SSO | Yes | Yes | Yes | Search and action based, and context | Yes |
|`devPreview` | Yes + SharePoint config + static/personal, SSO | Yes | Yes + audio/video calling| Yes | Search and action based, and context | Yes |

### No longer supported versions for Yo Teams

| Version |
|---------|
| `1.3` |
| `1.4` |
| `1.5` |
