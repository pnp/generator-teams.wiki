# Release 2.15.0

*Date released: 2020-06-15*

This release includes multiple minor enhancements as well as several bugfixes discovered using the new full integration testing.

## Changes

* Updated to use Adaptive Cards schema 1.2 as default (#101, #125)
* Updated type declarations required during build
* Node 8 no longer supported, reached EOL 2019-12-31

## Added

* Added *alt* text to images (#88, #123)
* Added contextual parameters to all tabs/configuration pages
* Full integration testing and additional tests

## Fixes

* Fixed issues with flickering when using non-default themes in configuration dialogs
* Fixed issues in tests related to `@fluentui/react-northstar` (#108, #48)
* Fixed an issue where generated `componentWillMount` for Messaging Extensions configuration page was misspelled
* Fixed an issue where an extra `style` element tag was generated in some web files
* Fixed an issue where static tabs all got the same hardcoded entity id (#126)

For full details see the [change log](https://github.com/pnp/generator-teams/blob/48d34b5b86211b60d415a1c3c02f0e2d688fd152/CHANGELOG.md).

## How to upgrade an existing project

Only projects generated with generator `2.14+` can be upgraded with this version. For more details see the [2.14.0 Release notes](Release-notes-2.14.0).

## How to install

To get the latest version of the Microsoft Teams Apps generator use the following npm command:

``` bash
npm install generator-teams --global
```

And to install this version specifically use:

``` bash
npm install generator-teams@2.14.0 --global
```
