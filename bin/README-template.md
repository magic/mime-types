<!--

This file gets generated via 'bin/README-template.md'
do not change README.md, change the template instead!

-->

# @magic/mime-types

exports all mime-db mimetypes that have file extensions.

exports a key => value store,

where key = extension and value = mime/type

[html-docs](https://magic.github.io/mime-types)

### installation

be in a nodejs project

```bash
npm install --save-exact @magic/mime-types
```

### recreate README.md

**README.md should never be changed manually.**
run

```bash
./bin/bin.js docs
```

to rebuild the file.

### usage:

in yourproject.js

```javascript
import defaultMimes, { mimes, compressibles } from '@magic/mime-types'
```

very detailed usage below

## Dev

### recreate src/index.js

**src/index.js should never be changed manually.**
run

```bash
./bin/bin.js build
```

to rebuild the file.

### changelog

#### 0.0.1

first publish

#### 0.0.2

- required node version is >= 13.5.0
- update mime-db

#### 0.0.3

bump required node version to 14.2.0

#### 0.0.4

small change

#### 0.0.5

- bin now only builds, no commands needed.
- build only loops once.
- update documentation.

#### 0.0.6

update mime-db

#### 0.0.7

update mime-db

#### 0.0.8

update mime-db

#### 0.0.9

- remove greenkeeper badges from readme
- update @magic devdependency libraries

#### 0.0.10

update mime-db

#### 0.0.11

update mime-db

#### 0.0.12

- update mime-db
- add mimetype: ply === application/octet-stream

#### 0.0.13

update dependencies

#### 0.0.14

update dependencies

#### 0.0.15

update dependencies

#### 0.0.16

- ply files are compressible
- update dependencies
- mimetypes are sorted alphabetically by extension
- add custom mimetype additions to docs

#### 0.0.17

update dependencies

#### 0.0.18

- update dependencies
- rebuild docs

#### 0.0.19

- update mimes from db
- add typescript types to exports
- update dependencies

#### 0.0.20

- rename .mjs files to .js
- now correctly export types

#### 0.0.21

- update types

#### 0.0.22

- update dependencies

#### 0.0.23

- update dependencies

#### 0.0.24

- remove duplicate keys from bin/overwrites
- add npm run tsc, tsc:test, lint and check tasks
- update dependencies

#### 0.0.25

- add tsc and @magic/lint checks
- update dependencies

#### 0.0.26

- update dependencies

#### 0.0.27

- update dependencies

#### 0.0.28

- update dependencies

#### 0.0.29 - unreleased

- ...

### import / usage

```javascript
import mimes from '@magic/mime-types'

||::mime-db-content::||
```

[![NPM version][npm-image]][npm-url]
[![Linux Build Status][travis-image]][travis-url]
[![Windows Build Status][appveyor-image]][appveyor-url]
[![Coverage Status][coveralls-image]][coveralls-url]
[![Known Vulnerabilities][snyk-image]][snyk-url]

[npm-image]: https://img.shields.io/npm/v/@magic/mime-types.svg
[npm-url]: https://www.npmjs.com/package/@magic/mime-types
[travis-image]: https://img.shields.io/travis/com/magic/mime-types.svg?branch=master
[travis-url]: https://travis-ci.com/magic/mime-types
[appveyor-image]: https://img.shields.io/appveyor/ci/magic/mime-types/master.svg
[appveyor-url]: https://ci.appveyor.com/project/magic/mime-types/branch/master
[coveralls-image]: https://coveralls.io/repos/github/magic/mime-types/badge.svg
[coveralls-url]: https://coveralls.io/github/magic/mime-types
[snyk-image]: https://snyk.io/test/github/magic/mime-types/badge.svg
[snyk-url]: https://snyk.io/test/github/magic/mime-types
