{{{
    "title": "Release 4.16.0",
    "date": "12-12-2026 19:25"
}}}

**jsreport 4.16.0 is here.**

You can now use ES modules in template helpers and scripts, add conditional content to Excel reports, and remove table columns from Docx reports based on your data. Standalone binaries are back, too.

See the detailed [release notes](https://github.com/jsreport/jsreport/releases/tag/4.16.0).

## ES modules in the sandbox

You can now use `require()` in a template helper or script to load packages published as ES modules. There are a few limitations, described below.

By default (`sandbox.isolateModules: true`), jsreport loads fresh instances of CommonJS modules on every render, so changes to module state don't carry over to later renders. Due to current Node.js limitations, this isolation doesn't apply to ES modules and everything they import, including CommonJS dependencies. They use the Node.js module cache, so if a render changes state in one of those modules, later renders on the same worker can see those changes. jsreport logs a warning when it loads an ES module without isolation.

`require()` loads ES modules synchronously, so the module and its dependencies must not use top-level `await`. Dynamic `import()` is still not supported in helpers and scripts. See the [Node.js rules for loading ES modules with require()](https://nodejs.org/docs/latest/api/modules.html#loading-ecmascript-modules-using-require).

```js
// the default export of an ES module is in the "default" property
const { default: got } = require('got')
```

ES modules can also be loaded with [jsreport.npm.require](/learn/npm). See the [documentation](/learn/templating-engines#es-modules) for more details.

## Conditional content in xlsx
The `xlsx` recipe now supports Handlebars `#if` and `#unless` blocks spanning multiple cells. When the condition is false, its cells are removed and the content after them moves up or left, the same as when you delete cells in Excel. For example, the following row is rendered only when `showDiscount` is true. Otherwise, the row is removed and the rows below move up.

|   |  |  |
| - | - | - |
| `{{#if showDiscount}}Discount` | `{{discount}}` | `{{currency}}{{/if}}` |

The condition can also start and end in different rows to control a whole block of rows. Use `vertical=true` to make the condition span a column instead, for example to hide a column of a table, and `keepCells=true` to keep the cells empty instead of removing them. Note that `{{else}}` isn't supported in conditions spanning cells yet, use `{{#unless}}` instead. See the [documentation](/learn/xlsx#conditions) for all the options and [release notes](https://github.com/jsreport/jsreport/releases/tag/4.16.0#xlsx).

## Remove table columns in docx
The `docxRemove` helper now accepts `t="column"`. Add it to a cell in the column you want to remove. For example, put this in the header cell of an internal-cost column to drop the whole column when `hideCosts` is true. The width of the removed column is distributed among the remaining columns. See the [documentation](/learn/docx#docxremove) and [release notes](https://github.com/jsreport/jsreport/releases/tag/4.16.0#docx).

```handlebars
{{docxRemove v=hideCosts t="column"}}
```

Note that `v` defaults to `true`, so the column is also removed when `hideCosts` is missing from the data.

## PDF improvements

`pdfCreatePagesGroup` and `pdfAddPageItem` now accept values returned by async helpers.

```
{{{pdfAddPageItem (anAsyncHelper "foo")}}}
```

We also improved PDF parsing so that signing and merging work with more valid PDFs. [Release notes](https://github.com/jsreport/jsreport/releases/tag/4.16.0#pdf-utils)

## Standalone binaries are back
Starting with 4.16.0, we publish compiled binaries for every release again: Windows, Linux and macOS (x64 and arm64). Download them from the [GitHub release](https://github.com/jsreport/jsreport/releases/tag/4.16.0).

## Other changes
We updated Chrome to 158, fixed security issues reported by external contributors, and updated dependencies across all extensions.
