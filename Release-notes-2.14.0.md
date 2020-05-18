# Release 2.14.0

*Date released: 2020-05-18*

This release includes support for manifest schema 1.6 and includes updates to dependencies that might require you to update existing code if migrating projects scaffolded using earlier versions of the *yoteams* generator, see below.

## Added

* Support for Teams manifest schema version 1.6
* Added new question for the *loading indicator* (manifest schema 1.6+)
* Added support for signalling app/tab load success or failure
* New projects are generated with a `VERSION` environment variable used to sync version between the `package.json` file and the `manifest.json` file
* New projects are generated with `APPLICATION_ID` and `PACKAGE_NAME` is replaceable parameters for `manifest.json` so packages can be built with multiple `.env` files
* A new parameter to *Gulp* has been added to specify alternative `.env` files. Syntax: `--env <file>`

## Changes

* Changed wording in Tabs questions: from *static* to *personal* tab
* Updated some core build packages
* Updated language to match Microsoft documentation principles (#120)
* Moved to `@fluentui/react-northstar` for user experience - see below
* (**Breaking changes when updating**) Updates to React pages due to changes in `msteams-react-base-component@2.1.0` - see below

## Deleted

* Manifest version 1.3 and 1.4 are now hidden when scaffolding a new project

For full details see the [change log](https://github.com/pnp/generator-teams/blob/49afb1175713a75d2ce478eb14526a7b4ba7313c/CHANGELOG.md).

## How to upgrade an existing project

After upgrading an existing project it is highly recommended that you install/upgrade the following packages, to the latest available cersion, and it is also a requirement if any additional features (such as tabs) has been added to the project during or after the upgrade.

* [express-msteams-host](https://www.npmjs.com/package/express-msteams-host)
* [msteams-react-base-component](https://www.npmjs.com/package/msteams-react-base-component)
* [botbuilder-teams-messagingextensions](https://www.npmjs.com/package/botbuilder-teams-messagingextensions)

``` bash
npm install express-msteams-host@latest msteams-react-base-component@latest botbuilder-teams-messagingextensions@latest --save
```

The signature of `this.inTeams()` has been updated to return a Promise instead. You should update all code to reflect this. For example, this code:

``` TypeScript
public componentWillMount() {
    this.updateTheme(this.getQueryVariable("theme"));
    if (this.inTeams()) {
        microsoftTeams.initialize();
        microsoftTeams.registerOnThemeChangeHandler(this.updateTheme);
    }
}
```

Should be converted into this, where `async` and `await` is used

``` TypeScript
public async componentWillMount() {
    this.updateTheme(this.getQueryVariable("theme"));
    if (await this.inTeams()) {
        microsoftTeams.initialize();
        microsoftTeams.registerOnThemeChangeHandler(this.updateTheme);
    }
}
```

You must also uninstall the `@fluentui/react` package and replace it with [@fluentui/react-northstar](https://www.npmjs.com/package/@fluentui/react-northstar), as well as replace all occurences in code to `@fluentui/react` to `@fluentui/react-northstar`

``` bash
npm uninstall @fluentui/react --save
npm install @fluentui/react-northstar@0.49.0 --save
```

### Warnings and errors seen when not upgrading

The following warnings and errors can be seen during build if you have not upgraded the packages correctly or updated the code according to above:

* `TS2339: Property 'setValidityState' does not exist on type 'XYZ'.` - This method has been deprecated use the native Teams JS SDK method for this instead: `microsoftTeams.settings.setValidityState(value)`
* `TS2724: Module '"..."' has no exported member 'ITeamsBaseComponentProps'. Did you mean 'ITeamsBaseComponentState'?` - The `ITeamsBaseComponentProps` interface has been removed. Remove the import and the extend statements where this is used.


## How to install

To get the latest version of the Microsoft Teams Apps generator use the following npm command:

``` bash
npm install generator-teams --global
```

And to install this version specifically use:

``` bash
npm install generator-teams@2.14.0 --global
```
