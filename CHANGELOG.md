# Changelog
 
All notable changes to this project will be documented in this file.
 
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.30.8] - 2026-12-09
### Security
- Updated the development-only dependency tree to resolve the vulnerable `glob` version used by `mocha`; `npm audit` now reports no vulnerabilities.

### Changed
- Updated the runtime dependency `markdown-it-attrs` and regenerated the distribution bundles. **Impact:** npm package consumers may be affected by changes to Markdown attribute parsing.
- Refreshed development and build dependencies.

## [v1.30.7] - 2026-11-02
### Security
- Updated the development-only dependency tree, including `puppeteer`, `glob` and `minimatch`; added npm overrides for `glob` and `minimatch`.
- The low-severity `deepmerge` advisory remains through `@rollup/plugin-node-resolve`.
- No production/runtime dependencies changed. **Impact:** npm package consumers are **not affected**.

## [v1.30.6] - 2026-10-16
### Fixed
- Removed leftover `nodemon` from `devDependencies` so `package.json` and `package-lock.json` are in sync and `npm ci` works in CI.

## [v1.30.5] - 2026-10-16
### Security
- Updated vulnerable dependencies (`markdown-it`, `proxy-addr`, `brace-expansion`, `braces`).
- **Impact:** `markdown-it` is a runtime dependency, so npm package consumers are affected. The rest are development-only.

### Changed
- Upgraded `mocha` to v12 and replaced `nodemon` with `node --watch`.
- CI now runs on Node 22.

## [v1.30.4] - 2026-09-17
### Changed
- Bumped version to 1.30.4

## [v1.30.3] - 2026-09-17
### Security
- Updated vulnerable **development-only dependencies** (`devDependencies`).
- No production/runtime dependency changes.
- **Impact:** npm package consumers are **not affected**.

## [v1.30.2] - 2026-09-03
### Security
- Updated vulnerable **production/runtime dependencies** (`dependencies`).
- **Impact:** npm package consumers **are affected**.

## [v1.30.1] - 2026-08-06
### Security
- Updated vulnerable **production/runtime dependencies** (`dependencies`).
- **Impact:** npm package consumers **are affected**.

## [v1.30.0] - 2026-06-24
## Added
- Support for `site.matomo.userId` only for authenticated users. Consuming application should provide a stable unique identifier that has already been pseudonymized

## [v1.29.0] - 2026-06-15
## Added
- `footerIcons` **presets**: Added the following presets: 
```json
"footerIcons": [
  {
    "preset": "dsf-badge",
    "badgeId": "E-Serv-07-MC-2025_2"
  },
  {
    "preset": "eu-next-generation"
  },
  {
    "preset": "cyprus-tomorrow"
  }
]
```

### Security
- Updated vulnerable **production/runtime dependencies** (`dependencies`).
- **Impact:** npm package consumers **are affected**.

## [v1.28.1] - 2026-05-26
## Added
- Added share component

## Changed
- Updated to version 3.3.0 of the Unified Design System

### Security
- Updated vulnerable **development-only dependencies** (`devDependencies`).
- No production/runtime dependency changes.
- **Impact:** npm package consumers are **not affected**.

## [v1.27.1] - 2026-05-13
### Security
- Updated vulnerable **development-only dependencies** (`devDependencies`).
- No production/runtime dependency changes.
- **Impact:** npm package consumers are **not affected**.

## [v1.27.0] - 2026-04-28
### Added
- Navigation menu on the header capabilities with `site.navigation`
- Optional hidden mobile menu label support with `site.menuHideLabelVisibility`

### Changed
- Fixed dev vulnerabilities

## [v1.26.10] - 2026-04-12
### Changed
- Fixed vulnerabilities
- Removed unnecessary dependencies `semver`
- Moved `express` to dev dependency

## [v1.26.9] - 2026-03-27
### Changed
- Fixed vulnerabilities
- Harden dependency behaviour with picomatch safeguards

## [v1.26.8] - 2026-03-15
### Changed
- Fixed vulnerabilities

## [v1.26.7] - 2026-03-01
### Changed
- Fixed vulnerabilities

## [v1.26.6] - 2026-02-26
### Changed
- Updated rollup

## [v1.26.5] - 2026-02-26
### Changed
- Fixed vulnerabilities

## [v1.26.4] - 2026-02-19
### Changed
- Fixed vulnerabilities

## [v1.26.3] - 2026-01-08
### Changed
- Fixed vulnerabilities

## [v1.26.2] - 2025-12-22
### Changed
- Fixed vulnerabilities

## [v1.26.1] - 2025-10-23
### Changed
- Updated NPM publishing

## [v1.26.0] - 2025-10-02
### Added
- Support to add custom CSS using the `site.customCSSFile`.

## [v1.25.1] - 2025-10-02
### Changed
- Fixed vulnerabilities.

## [v1.25.0] - 2025-09-10
### Added
- Added the `inset` and `multipleThingsTable`(or summary list without a key) elements

## [v1.24.0] - 2025-09-11
### Added
- Added ability to add a link on the header title. To do that the `site.headerTitle` must look something like this:
```json
{
    "site" : {
        ...
        "headerTitle" : 
        {
            "title": {
                "en":"Header title", 
                "el":"Τιτλός επικεφαλιδας"
            },
            "href": {
                "en":"/service-id",
                "el":"/service-id"
            }
        },
        ...
    }
}
```
- **Backward compatibility**: If `site.headerTitle.title` is not set, the `site.headerTitle` will be used instead, for example:
```json
{
    "site" : {
        ...
        "headerTitle" : 
        {
            "en":"Header title", 
            "el":"Τιτλός επικεφαλιδας"
        }
        ...
    }
}
```

## [v1.23.0] - 2025-09-10
### Added
- Added the warning component.

## [v1.22.1] - 2025-09-02
### Changed 
- Improved accessibility for screen readers on `summaryList` element.

## [v1.22.0] - 2025-08-23
### Added 
- New sections on the `govcyBase.njk` 
    - **afterBody**: the section after the body. Usually reserved for overlay elements
    - **afterJS**: the section after the JS. Usually reserved for JS scripts

## [v1.21.0] - 2025-08-20
### Added 
- Support for `target` on `view` and `delete` links of the `fileView` element

## [v1.20.0] - 2025-08-05
### Added 
- Hidden inputs support in `fileInput` and `fileView`

## [v1.19.0] - 2025-08-05
### Added 
- Support for `enctype` in `form` element

## [v1.18.1] - 2025-08-04
### Changed
- `fileInput` now renders an id (`{{params.id}}-input-control`) in the element's top level form-control. 
- `fileView` now renders an id (`{{params.id}}-view-control`) in the element's top level form-control. 

## [v1.18.0] - 2025-08-04
### Added 
- Footer icons support with `site.footerIcons`

## [v1.17.2] - 2025-07-29
### Changed
- Fixed vulnerabilities.

## [v1.17.1] - 2025-07-29
### Changed
- Updated `textElement` to support `showNewLine` parameter. If True shows `\r \n` as new lines.

## [v1.17.0] - 2025-05-31
### Added 
- Copyrights support with `site.copyrightText`

## [v1.16.1] - 2025-05-18
### Changed
- Updated `readme.md`

## [v1.16.0] - 2025-05-14
### Added 
- Manifest support with `site.manifest`

## [v1.15.0] - 2025-05-13
### Added 
- Matomo tracking using `site.matomo`

## [v1.14.3] - 2025-04-22
### Changed
- Grouped standard content in one place, in `govcyUtilities.njk` macro `govcyGetContent`

## [v1.14.2] - 2025-04-17
### Changed
- Made `site.cdn.cssIntegrity` and `site.cdn.jsIntegrity` optional
- Updated to support version 3.2.0 of the Unified Design System

## [v1.14.1] - 2025-04-09
### Security
- Fixed tar-fs Vulnerable to Link Following and Path Traversal via Extracting a Crafted tar File - https://github.com/advisories/GHSA-pq67-2wwv-3xjx 

## [v1.14.0] - 2025-03-29
### Added
- Added userName sections in the page layout. This is the area that will host the username and logout links
- Added User name component 

## [v1.13.0] - 2025-03-22
### Added
- `params.value` support in `textInput`, `textarea`, `select`, `datePicker`, `dateInput`, `checkboxes`, `radios`. For details how it can be used for each element see the [design elements documentation page](DESIGN_ELEMENTS.md) 

## [v1.12.0] - 2025-03-21
### Added
- Added experimental progress indicator component 

## [v1.11.0] - 2025-03-20
### Added
- Language menu using `site.languages` and `site.menu`
- Footer links using `site.footerLinks`
- `method` in form component 

### Changed
- Allow `span` type in textElement

## [v1.10.0] - 2025-03-11
### Added
- Added Step by steps (static) pattern

## [v1.9.0] - 2025-03-10
### Added
- Added details component

## [v1.8.1] - 2025-03-04
### Changed
- `render.client.test.mjs` updated to run on the browser the same rendering tests as with node.js 

## [v1.8.0] - 2025-03-04
### Added
- Added error summary component

## [v1.7.0] - 2025-03-03
### Added
- `GovcyFrontendRendererBrowser.updateDOMAndInitialize` function to update dom and initialize components on the browser

## [v1.6.0] - 2025-03-01
### Added
- `params.elements` in `radios` to add any element after the legend
- `params.elements` in `checkboxes` to add any element after the legend

## [v1.5.0] - 2025-02-28
### Added
- Added task list pattern

## [v1.4.0] - 2025-02-26
### Added
- Added date input component

## [v1.3.0] - 2025-02-25
### Added
- Added date picker component

## [v1.2.1] - 2025-02-14
### Changed
- Support for version 3.1.0 of the Unified Design System

## [v1.2.0] - 2025-02-13
### Added
- Added panel component

## [v1.1.1] - 2025-01-15
### Fixed
- `classes` under `actions` in `summaryList` not rendered

## [v1.1.0] - 2025-01-01
### Added
- Browser version of the renderer and compiled templates.  Distribution files are `dist/govcyCompiledTemplates.browser.js`, `dist#govcyFrontendRenderer.browser.js`
- Test page for browser version on `client\testclientjson.html`
- Test script that checks browser it renders on `test\moca\render.client.test.mjs` 

### Changed
- Rollup build script to create the browser version
- Test scripts 
- `unit-test.yml` workflow to start the express server

## [v1.0.2] - 2024-12-21
### Added
- Added markdown component

## [v1.0.1] - 2024-11-28
### Changed
- Updated reademe
- Updated version workflow to publish on NPM

## [v1.0.0] - 2024-11-28
### Added
- Added complex summary list

## [v0.0.19] - 2024-11-26
### Added
- Version control workflow

## [v0.0.15] - 2024-11-26
### Added
- Text Area component

## [v0.0.14] - 2024-11-19
### Added
- Conditional radios
### Changed
- Added `params.hideFormControlError` in elements `checkboxes`, `fileInput`, `radios`, `select`, `textInput` to hide the form control error (red line on the left). Mostly used in conditional radio elements.

## [v0.0.13] - 2024-11-05
### Added
- Summary list component
- `govcyUtilities.govcyElementsFromArray` to render govcy elements from an array

## [v0.0.12] - 2024-09-16
### Added
- Table component
- Precompile nunjucks script (experimental)

### Changed
- Use `merge` filter in nunjucks

## [v0.0.11] - 2024-09-05
### Added
- Tag component

## [v0.0.10] - 2024-09-05
### Added
- Back link component

## [v0.0.9] - 2024-09-04
### Added
- `"isTesting" : true,` option for site data

### Changed
- Site and page data are now multilingual
- Changed the structure of data passed when rendering with nunjucks

## [v0.0.8] - 2024-09-04
### Added
- Rollup and `built` script

### Changed
- Using rollup, `govcyFrontendRenderer` is available as an ES module and CommonJS
- The built versions are now available in the `dist` folder
- Unit tests are made on the ES module version in the `dist` folder

## [v0.0.7] - 2024-08-30
### Added
- File input component
- File view component

## [v0.0.6] - 2024-08-29
### Added
- Checkboxes component

## [v0.0.5] - 2024-08-28
### Added
- Fieldset component
- Radios component 

### Changed
- Form control to have `lang='{{ params.lang }}'`attribute 

## [v0.0.4] - 2024-08-28
### Added
- Text input component

## [v0.0.3] - 2024-08-25
### Changed
- govcyFrontendRenderer to pass site data as global valiables in nunjucks templates
- Handle localized content in a page or site level
    - pass global lang parameter 
    - set priotity on lang in `govcyUtilities.govcyLocalizeContent`
    - add a unit test with no lang in site global data
    - add `lang='{{ params.lang }}'` in components

## [v0.0.2] - 2024-08-21
### Added
- Unit test on push automation

## [v0.0.1] - 2024-08-21
### Added
- Initial release
