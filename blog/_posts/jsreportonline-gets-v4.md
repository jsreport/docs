{{{
    "title": "jsreportonline gets v4",
    "date": "12-13-2027 09:23"
}}}

📢 We are preparing a major update of jsreportonline. The service is going to be upgraded to the latest jsreport v4, so all the features and improvements shipped in the jsreport v4 releases will become available to jsreportonline users.

📆 We expect the final release at the end of Q1 2027. You can already test the new version at [https://jsreportonline-test.net](https://jsreportonline-test.net).

## Test environment
The test environment is a separate environment with a copy of the production data from December 3, 2026. Feel free to modify templates there, but keep in mind that the changes you make in the test environment are not copied to production. **Please pay attention to careful testing of your current templates.**

## phantom-pdf, wkhtmltopdf and electron-pdf are going away
The biggest change is that the `phantom-pdf`, `wkhtmltopdf` and `electron-pdf` recipes won't be available in jsreportonline v4. The same applies to the `phantom-image` recipe. These recipes are built on top of browser engines which aren't maintained anymore. The [chrome-pdf](/learn/chrome-pdf) recipe has been the default and recommended recipe since jsreport v2.

Templates using these recipes were automatically switched to [chrome-pdf](/learn/chrome-pdf) (`phantom-image` to [chrome-image](/learn/chrome-image)) in the test environment, and the same will happen in production during the upgrade. The migration carries over the basic page settings like the paper format, orientation and margins, but it doesn't adjust your template's layout or styles. Every engine renders HTML a bit differently, so the output may look different than with the original recipe.

The `html-to-xlsx` recipe doesn't support the `phantom` html engine anymore either. Templates using it were switched to the `chrome` html engine in the same way.

The page number placeholders `{#pageNum}` and `{#numPages}` from `phantom-pdf` and the `page` and `topage` elements from `wkhtmltopdf` were converted to the `pageNumber` and `totalPages` classes of the chrome-pdf [native headers and footers](/learn/chrome-pdf#native-headers-and-footers) in the header and footer of the template. If you insert the header or footer from another template (for example with `{#child header}`) or set it in a script, replace the placeholders there.

## How to prepare
Open your templates in the test environment and check the output.

- If the output looks fine, you don't need to do anything.
- If it needs adjustments, update the template in production at [https://jsreportonline.net](https://jsreportonline.net) to use `chrome-pdf` before the upgrade. Remember that the changes made in the test environment aren't copied to production.

If you have many templates using the removed recipes, go through them one by one and adjust the styles so the templates render the same way with `chrome-pdf`.

If rewriting all your templates to `chrome-pdf` is a problem for you, please contact us at [support@jsreport.net](mailto:support@jsreport.net). We will help you migrate to an on-premise jsreport running on your own server or find another solution.

## Chromium update
jsreport v4 uses the latest Chromium, so templates that already use `chrome-pdf` may render slightly differently. Please check them as well. Most differences are cosmetic, but these cases need an update of the template:

- **Header and footer templates merged with pdf-utils.** Templates that loop over `$pdf.pages` should set `html, body { height: 100%; }`, otherwise the headers and footers shift on the second and later pages and overlap the content.
- **Native headers and footers are smaller.** The new Chromium prints the `headerTemplate` and `footerTemplate` of chrome-pdf about 25% smaller than before. During the upgrade, we add a style that keeps the original size to the headers and footers stored in your templates. If you set the header or footer in a script or send it in the API request, add the same style to the beginning of it: `<style>@supports (field-sizing: content) { #header, #footer { zoom: 1.3333; isolation: isolate; } }</style>`.

  For headers and footers sent in the API request, you can also create a global script (a script with the scope set to `global`) that adds the style to every request automatically. Global scripts run before the template scripts, so a header or footer set in a template script needs the style added in that script.

```js
const style = '<style>@supports (field-sizing: content) { #header, #footer { zoom: 1.3333; isolation: isolate; } }</style>'

function beforeRender (req, res) {
  const chrome = req.template.chrome

  if (req.template.recipe !== 'chrome-pdf' || !chrome) {
    return
  }

  for (const prop of ['headerTemplate', 'footerTemplate']) {
    // the templates migrated during the upgrade already contain the style
    if (chrome[prop] && !chrome[prop].includes('field-sizing')) {
      chrome[prop] = style + chrome[prop]
    }
  }
}
```
- **Content wider than the page.** The previous Chromium shrank such content automatically, the new one may cut it off. Make sure the content fits the page width, for example by using the `landscape` option or the right paper format instead of fixed widths larger than the page.
- **Fixed height page containers.** Layouts that split pages with elements of a fixed height (for example `height: 297mm`) paginate differently. Use `page-break-before: always` to start a new page. Multi-column text (`column-count`) inside a fixed height container is a special case: the new Chromium puts the overflowing text into extra columns on the right and shrinks the whole page to fit them. Remove the fixed height and let the content flow to the next pages.

## Smaller breaking changes
- **The input data can't be an array.** The data sent in the API request has to be an object. If you send an array, the render fails with `Request data can not be an array`. Wrap the array into an object, for example `{ "items": [...] }`, and loop over it in the template with `{{#each items}}` instead of `{{#each this}}`.
- **The helpers can't end with a `return` statement.** The helpers section should only define functions, and every top-level function is automatically available as a helper. Templates whose helpers end with something like `return { formatDate, formatAmount }` fail with `fnToExecute is not a function`. Remove the `return` statement.
- **Number and date formatting with `toLocaleString` and `Intl` changed for some languages.** jsreport v4 runs on a newer Node.js with newer locale data. Some languages format the values differently now:
  - Italian, Hungarian and Slovenian don't use the thousands separator for four-digit numbers anymore, for example `(1900.5).toLocaleString('it-IT', { minimumFractionDigits: 2 })` returns `1900,50` instead of `1.900,50`. Add `useGrouping: true` to the options to keep the separator: `(1900.5).toLocaleString('it-IT', { minimumFractionDigits: 2, useGrouping: true })`.
  - Several Latin American Spanish locales (`es-MX`, `es-CR`, `es-CL`, `es-PE`, `es-AR`) now format the time in the 12-hour clock. Dutch, Danish and Finnish use different separators between the date and the time. Specify the format explicitly, for example `{ hourCycle: 'h23' }`, or format the date and the time separately.
  - The Swiss German thousands separator changed from `’` to `'`, and `ar-SA` uses the Gregorian calendar by default.

  Both options work the same in the current version, so you can update your templates before the upgrade.
- **PDF signing requires the certificate password.** Previously, when the password of the signing certificate wasn't set, the signing was silently skipped and the PDF wasn't signed. Now the render fails with `PKCS#12 MAC could not be verified. Invalid password?`. Set the certificate password in the certificate asset, or remove the signing from the template if you don't need it.

Questions or problems? Contact [support@jsreport.net](mailto:support@jsreport.net) and we'll work through it with you.
