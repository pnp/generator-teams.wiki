# Release 2.17.1

*Date released: 2020-12-07*

This new version has all embraced functional components and React hooks, using a new hook called `useTeams()`.

## Changes

* Changed to use React Hooks for UX instead of class based React components (#87)
* Client side scripts are now functional components (#112)
* This version does not support upgrading projects generated with prior generator versions

## Added

* Github workflows for build and publish

## Deleted

* Removed native support for direct Git deployment to Azure

## How to upgrade an existing project

`2.17.1` starts a new cycle of project upgrades due to the major change in the user interface components. Projects with earlier versions cannot be upgraded to `2.17.1`.

## How to install

To get the latest version of the Microsoft Teams Apps generator use the following npm command:

``` bash
npm install generator-teams --global
```

And to install this version specifically use:

``` bash
npm install generator-teams@2.17.0 --global
```
