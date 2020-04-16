# Release 2.13.0

*Date released: 2020-04-16*

This releases focuses on one major feature addition - the support for Single-Sign-On Tabs.

## Added

* Added support for SSO Tabs (#59)

## Fixes

* Fixed an issue where theme was not set for Connector configurations

## Changes

* Updated links reflecting the move from github.com/OfficeDev to github.com/PnP
* Tabs are also by default marked as available in the mobile app (`websiteUrl`)
* Replaced use of the `request` package in favor of `axios` (#104)
* Updated versions of some dependencies
* Added `dist` folder to `.gitignore`
* Added Travis CI parameters for npm publishing
* Updates of package dependecies (`chalk`, `uuid`, `webpack-copy-plugin` and `ts-morph` had some minor syntax changes)
* Updated the `yeoman-generator` to 4.8+
* Updated `deploy.cmd` to not use the `--production` flag

For full details see the [change log](https://github.com/pnp/generator-teams/blob/c7d706e4d2ea07b01d3c15b678298738c946fffb/CHANGELOG.md).

## How to upgrade an existing project

Due to breaking changes in this project cannot be upgraded by using the upgrade option in the generator.

It is recommended that you create a new project with the `2.12+` generator and manually move/copy your solution over.

* **manifest.json** && **.env** - can be copied over as is
* **scripts/*** - all React pages has to be updated to use the new `@fluentui/react` component
* **bots** - bots has to changed so that they extend [`TeamsActivityHandler`](https://github.com/wictorwilen/express-msteams-host)

## How to install

To get the latest version of the Microsoft Teams Apps generator use the following npm command:

``` bash
npm install generator-teams --global
```

And to install this version specifically use:

``` bash
npm install generator-teams@2.13.0 --global
```
