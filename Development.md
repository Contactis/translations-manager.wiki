## Table of contens
 - [General](#generals)
    + [Technologies](#technologies)
    + [Project structure](#file-structure)
    + [Naming convention](#naming-convention)
    + [Git commitment](#git-commitment)
    + [Languages & localization](#languages--localization)
 - [Backend](#backend)
    + [Database conventions](#database-conventions)


## General

### Technologies

 - Common
    + CoffeeScript (JS sugar syntax)
 - Frontend
    + AngularJS 
    + JADE template engine
    + Bootstrap 3 (appearance)
 - Backend
    + Node.js
    + Loopback ([Angular SDK][loopback-angular-sdk-docs-webpage])
    + Sequelize ORM database



### File structure

```
.
├── backend
│   ├── app.coffee
│   ├── app.js
│   ├── config
│   ├── controllers
│   ├── migrations
│   ├── models
│   └── routes
├── build.config.coffee
├── build.config.js
├── frontend
│   ├── app
│   ├── assets
│   ├── bower.json
│   ├── build.config.coffee
│   ├── common
│   ├── .gitignore
│   └── vendors_offline
├── .git/
├── .gitignore
├── Gulpfile.js
├── gulp_src
│   ├── Gulpfile.coffee
│   ├── tasks
│   └── variables.coffee
├── node_modules/
├── package.json
└── README.md
```

### Naming Convention

##### Modules
Naming convention for modules is `lowerCamelCase`

Module names for dedicated, **single** element inside:

-   Providers: `project_name.providers.lowerCamelCase`
-   Services + Factories: `project_name.services.lowerCamelCase`
-   Controllers: `project_name.controllers.lowerCamelCase`
-   Directives: `project_name.directives.lowerCamelCase`

Module names for **multiple** element inside:

##### Controllers
Naming convention `UpperCamelCase + Controller`

##### Service
Naming convention: `UpperCamelCase + Service`

##### Providers
Naming convention: `UpperCamelCase`

##### Directives
Naming convention: `prefix + UpperCamelCase`

> `prefix` = for example project is called translation-manager so
> prefix can be named `tr`. Prefix is mainly for usage directives in HTML
> templates like name in JS is `trAccessLevel` into HTML template will be like
> `tr-access-level`

#### Order of DI
We want to implement unified order of writing DI modules into services/controllers/directives/filters ect. 

- internal angular libraries ($q, $rootScope, $scope, $window, ...)
- external angular libraries ($cookies, toastr, ...)
- `lbService` database models (Account, Project, Languages, ProjectAccount, ...)
- resolvers for view: (AllAccountsResolver, CurrentProjectResolver, ...) - `CamelCase` + `Resolver` na końcu
- our modules: (HelperService, AuthorizationService, ...)

Simple example:  

```coffeescript
angular.module[
  'toastr'
  'ngCookies'
  'lbServices'
  'helper'
]

.controller 'blabla', ($rootScope, $window, toastr, $cookies, Project, Account, ProjectAccount, AllAccountsResolver, CurrentProjectResolver, HelperService,) ->
  ...
  return
```

### Git commitment
When commiting to GIT use [FRONT] or [BACK] prefixes for all commits to
distinguish between two environments.

#### Switching between branches
If you change a branch you probably want to:

1.  `npm install` - install missing packages. We can pass removing `node_modules` directory, because download can take some time (many dependencies) and changes in there are not so frequent.
2.  `rm vendor -rf && bower install` - remove previous packages and install new ones (it's important - frequent changes).
3.  `gulp db:restore` - remove and seed database.
4.  `gulp watch` - build project in development mode.


### Languages & localization

In project we use IETF language tags to identify languages and its dialects. 

More information about types of IETF codes:

- full list of available codes: <http://data.okfn.org/data/core/language-codes#resource-ietf-language-tags>


##### Pluralization

More information about pluralization types used in project you can find at <http://unicode.org/repos/cldr-tmp/trunk/diff/supplemental/language_plural_rules.html>


## Backend

### Database conventions
Database, Table and Column Naming Conventions?

http://stackoverflow.com/questions/7662/database-table-and-column-naming-conventions


[loopback-angular-sdk-docs-webpage]: https://docs.strongloop.com/display/public/LB/AngularJS+JavaScript+SDK#AngularJSJavaScriptSDK-Delete