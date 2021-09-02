# How Halcyon Works

Halcyon is based on three technologies, [YAML][yaml], [Commonmark][cmark-gfm],
and [Jinja2 Templates][jinja]. There is also support for [Sass/SCSS][libsass].

Configuration and other data are provided in files containing YaML, content is
written using GitHub Flavor Commonmark with and pages are rendered using Jinja2.

## Configuration

Halcyon configuration is provided in the `sitemap.yml` file which must be in
the current directory when you run halcyon.

Everything in `sitemap.yml` is made available as variables in Jinja templates
which, with a few exceptions, have no special significance to Halcyon.  A
design principle of Halcyon is to avoid special cases or interpretation of the
sitemap data and to neither presume nor enforce its structure.

Template designers are therefore free to structure templates and their data in
any way that is appropriate however, for consistency, it is recommended that a
few conventions should be followed.

Nevertheless, to accomplish anything at all, Halcyon needs to interpret certain
parts of the configuration and provide defaults for missing values.  This is
achieved using special configuration values and YaML tags.  Configuration
variables are not made directly available however processed versions of these
are available in the 'halcyon' global variable, for example the variable
`assets_path` has ignored or non-existent directories and duplicates stripped.
YaML tags are instructions to Halcyon on how to use the contents of `sitemap.yml`.

## Operation

After the configuration has been read and parsed, Halcyon builds a list of
pages to be generated and traverses it in two passes.  By using two passes
templates which reference other pages are guaranteed to access valid data. This
is especially important for generating navigation menus.

During the first pass Halcyon ensures all page variables are available and have
valid values.

On the second pass Halcyon loads the Jinja template selected by the
page's theme, sets the template's global variables from the full content of
`sitemap.yml` and local variables from the current page.  Finally it calls the
template to render the page to the output file.

Static content such as image files or JavaScript and CSS are copied to the
output directory; if Sass or SCSS files are found they are processed to CSS
during the copy.

[jinja]: https://jinja.palletsprojects.com/en/2.11.x/
[cmark-gfm]: https://github.com/github/cmark-gfm.git
[yaml]: https://pyyaml.org/
[libsass]: https://sass.github.io/libsass-python/
