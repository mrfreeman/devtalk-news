The djLint project tagged version 1.56.0 on January 2. Its GitHub changelog introduces a Chameleon profile for HTML page templates used by Zope and Plone. The linter reads TAL, METAL and translation directives, so it can account for markup that gets its final attributes or structure when the template renders.

For example, the profile accepts an image whose alt attribute is set by a template directive. It also avoids requiring a page title in a template fragment that is meant to be rendered inside a larger page. The formatter can indent template blocks and slots while leaving embedded Chameleon expressions alone. The tagged version includes separate pre-commit hooks for linting and reformatting files with the PT, ZPT and CPT extensions.

A practical starting point is to enable the lint hook on a small set of templates and render a page with representative data. If a product image gets its description from a template directive, include a case where that description is missing in the data. The linter can see how the attribute is assigned, while the rendered page shows whether users actually get the text they need.

https://github.com/djlint/djLint/blob/v1.56.0/CHANGELOG.md
