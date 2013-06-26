# Theme Updates

PhpWebsite's default theme is now based on the [Bootstrap](http://twitter.github.io/bootstrap/index.html) HTML5/CSS front-end framework. The HTML in each modules templates is in the process of being updated (see [#26](https://github.com/AppStateESS/phpwebsite/issues/26)). This means that previous CSS styles in previously existing themes will no longer be compatible with the default HTML markup.

### Backwards Compatibility

We're making every effort of ensure old themes continue working (or, at worst, involve minimal work). To that end, we've created a [compatibility theme](https://github.com/AppStateESS/phpwebsite/tree/1.8.x/themes/compat) which contains all of the old HTML markup and tags. These templates can be used to override the new HTML markup in the default templates. In order to do this, just copy the `themes/compat/templates` directory into your existing theme.

The template tags used for dynamic content in previously existing templates will continue to work. New Bootstrap-style templates will use new tags when necessary.

### Mini-admin
// Todo

### Javascript
// Todo