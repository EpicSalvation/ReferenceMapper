# Third-party content and the scope of our license

## What the MIT license covers

[`LICENSE`](LICENSE) is a plain MIT license and it covers the ReferenceMapper
software only: the PHP, JavaScript, CSS and HTML in this repository, together
with its build scripts, tests and documentation.

It does **not** cover the bundled cross-reference dataset, which is third-party
content we are not able to relicense.

## Cross-reference dataset - CC-BY 4.0

| | |
|---|---|
| Files | `cross_references.txt`, and any database built from it (`data/refs.sqlite`) |
| Source | [openbible.info cross references](https://www.openbible.info/labs/cross-references/) |
| License | [Creative Commons Attribution 4.0 International (CC-BY 4.0)](https://creativecommons.org/licenses/by/4.0/) |

`cross_references.txt` carries the upstream stamp `#www.openbible.info CC-BY`
on its header line. The data stays under CC-BY 4.0; the MIT grant above does
not extend to it, and nothing here relicenses it.

If you redistribute the dataset, a database built from it, or images derived
from it, you must keep the openbible.info attribution and the CC-BY 4.0 notice.
The application already does this in two places:

- the page footer (`public/index.html`), which links both openbible.info and
  the CC-BY 4.0 license;
- every exported PNG and SVG (`public/js/export.js`), which draws the credit
  and the license URL into the image footer, because an image cannot carry a
  hyperlink.

## No other bundled third-party code

The application has no runtime dependencies - no npm packages, no Composer
packages, no vendored libraries, and no CDN assets. The browser code is plain
ES modules and the server side is plain PHP with `pdo_sqlite`.
