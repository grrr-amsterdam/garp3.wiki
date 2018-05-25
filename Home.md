# Garp v3 Docs

Welcome to Garp! Garp is a framework and CMS built on top of Zend Framework.  

## Getting started

To start a Garp project on your machine, check out the [Garp Scaffold](https://github.com/grrr-amsterdam/garp_scaffold) project. It lets you setup a blank project using `Composer`'s `create-project`.

- [Detailed quickstart guide is here.](quickstart)
- [Prerequisites](prerequisites)

## Garp on the command-line

Garp installs a `g` binary into `vendor/bin`. It helps you perform numerous tasks, such as asset distribution, cache clearing, adding users, shortcuts for `git-flow` or Amazon AWS.

Related reading: 
- [Command-line primer](cli)   
- [List of cli commands](All-CLI-commands)

## Running Garp projects

The easiest way to start is to use our [Docker configuration for Garp 3](docker).

## Upgrading from an old version?

- The [changelog](https://github.com/grrr-amsterdam/garp3/blob/master/CHANGELOG.md) will tell you exactly what to do.

---------------------------

Documentation roughly grouped into meaningful sections:

## Core

- [Models](models)
- [Spawn](spawn) — Model generator
- [Routing](routing)
- [Authentication](authentication)
- [REST API](REST-API)
- [Images](images)
- [Snippets](snippets) — Loose fragments of content
- [Internationalisation](internationalisation) — I18n
- [Cache](cache)
- [Command-line](cli)
- [Utility](util)
- [Views](views)
- [Unit testing](unit-testing)
- [E2E testing](e2e-testing)
- [A/B testing](ab-testing)
- [Functions](functions)

## Modules
- [CMS](cms)
- [Forms](forms)
- [Facebook](facebook)
- [Email](email)
- [Pagination](pagination)
- [Flash messages](flash-messages) — Alerts
- [Vimeo](vimeo)
- [ExtJS](extjs)

## Meta

- [Prerequisites](prerequisites)
- [Deployment](deployment)
- [Contributing](contributing)
- [Versioning](versioning)
- [Coding standards](coding-standards)
- [Setting up PHP CodeSniffer](php-codesniffer)
- [Running HTTPS locally](local-https)
- [Changelist](changelist)
- [Troubleshooting](troubleshooting)
- [Migrating to Composer package](garp-composer)
- [Moving to .env configured setup](dotenv)

## Frontend

Garp is not a front-end framework per se, but the Garp Scaffold is opinionated and contains a `Gulpfile.js` and some JS dependencies.

- [Running Tasks with Gulp](gulp)
- [Recommended Javascript plugins](recommended-js-plugins)