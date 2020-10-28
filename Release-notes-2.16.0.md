# Release 2.16.0

*Date released: 2020-10-28*

This release is focused on bringing Yo Teams up to date with all the latest manifest schemas (1.7 and 1.8) including support in the wizard for some of the new features. Also included in this release is some long awaited optimizations for bundle size, upgrades to newer versions of TypeScript and webpack and more. And last but not least - a new default icon, it's Microsoft PnP Parker the porcupine!

## Changes

* Updated to `@microsoft/teams-js` version `1.8.0`
* Updated core node packages of generator and generated solution, some related to security notifications
* Schema `1.8` is the default option for new projects
* Default app icons changed to PnP Parker
* Switched to `jwt-decode`, from `jsonwebtoken` to reduce bundle size
* Updated to use Typescript 4+
* Updated Webpack to 5.0.0
* Updated misc dependencies
* Using `module=es6` for client side TypeScript to improve tree shaking (#156)
* For testing upgraded `jest` and moved from custom TypeScript preprocessor to `ts-jest`

## Added

* Added support for Microsoft Teams schema `1.7`
* Added support for Microsoft Teams schema `1.8`
* Added the `isFullScreen` option for personal apps (schema `1.7`+)
* Added a default `Dockerfile` for deployment with containers
* Added support for `--help` (#127)

## Deleted

* Schema `1.5` is no longer available as an option when creating new projects

## Fixes

* Fixed an issue where nodemon exits during a build failure
* Removed the bot referencing a *master* (#152)
* Updated grammar and types (#138, #144, #145)
* Fixed issue #145

## How to upgrade an existing project

Only projects generated with generator `2.14+` can be upgraded with this version. For more details see the [2.14.0 Release notes](Release-notes-2.14.0).

### A note on upgrading projects with unit testing

If you do update a project that has unit tests you manually have to do the following updates:

``` bash
npm install ts-jest jest@26.6.1 @types/jest@26.0.15 --save-dev
```

Then in your `package.json` file under the `jest` configuration node change the `transform` option so that it looks like the following:

``` json
"transform": {
  "^.+\\.tsx?$": "ts-jest"
}
```

You can then freely delete the `test-preprocessor.js` file as it is not needed any longer.

## How to install

To get the latest version of the Microsoft Teams Apps generator use the following npm command:

``` bash
npm install generator-teams --global
```

And to install this version specifically use:

``` bash
npm install generator-teams@2.16.0 --global
```
