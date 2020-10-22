# How Halcyon Works

Halcyon is based on three technologies, [YAML][yaml], [Commonmark][cmark-gfm],
and [Jinja2 Templates][jinja].

Configuration and other data are provided in files containing YaML, content is
written using Commonmark with the GitHub extensions and pages are rendered
using Jinja2.

## Configuration

Halcyon configuration is provided in the `sitemap.yml` file which must be in
the current directory when you run halcyon.

Everything in `sitemap.yml` is made available as variables in Jinja templates
which, with a few exceptions, have no special significance to Halcyon.  A
design principle of Halcyon is to avoid special cases or interpretation of the
sitemap data and to neither presume nor enforce its structure (`assets_path`
breaks this rule but will be replaced with a tag).

Template designers are free to structure templates and their data in any way
that is appropriate however, for consistency, it is reccommended that a few
conventions should be followed.

## Special Variables

Nevertheless, to accomplish anything at all, Halcyon needs to interpret certain
parts of the configuration and provide defaults for missing values.  This is
achieved using special configuration values and YaML tags.  The special
configuration variables are not made directly available however the processed
versions of these are available in the 'halcyon' global variable, in particular
the `assets_path` has ignored directories and duplicates stripped..

Variable | Default | Description
----|--|--
`date_format` | `'%A %-d %B %Y %H:%M'` | Default format for printing dates.
`output_dir` | `./html`  | Assets and generated files.
`jinja_path` | `./templates` | Search path for Jinja template files.
`assets_path` | `./assets` | Search path for assets files.
`root` | `.` | Prefix for generated URLs in links etc.

## YaML tags.

Halcyon implements the following tags to mark points in the site configuration
which specify output pages and input and configuration data.

Tag | Argument |Description
------|------|----
`!page`. | mapping | Create output page based on variables in mapping.
`!content` | filename | Include Commonmark content and frontmatter.
`!markdown` | string | Mark plain text string for Commonmark processing.
`!config` | path | Search for config files and include content.
`!search` | path | Search for content files and add output pages.

The most important tags are `!page` and `!content`. When Halcyon encounters a
`!page` tag it adds the associated configuration data an internal list of pages
it should generate.  `!content` adds content from a markdown file to a page and
is automatically recognised in some cases. A page can contain any number of
`!content` tagged variables, although Halcyon treats the `content` variable
specially and this should be used for primary content.  A list of all pages to
render is available as `halcyon.pages`.

## Page Variables

Special variables in a page are:

Variable | Description
----|----
`content` | If set, merge Markdown frontmatter with the page variables.
`path` | Output file's pathname.
`url` | Path component of the page URL.
`theme` | Name of template to render this page.

## Operation

After the configuration has been read and parsed, Halcyon traverses the list of
pages created by the `!page` tags in two passes.  During the first pass it
ensures all page variables are available and have valid values.  By using two
passes templates which reference other pages, e.g. to extract headings for
links, are guaranteed to access valid data. This is especially important for
generating navigation menus.  On the second pass Halcyon Halcyon loads the
Jinja template selected by the page's `theme` variable, sets the template's
global variables from the full content of `sitemap.yml` and local variables
from the current page.  Finally it calls the template to render the page to the
output file.

[jinja]: https://jinja.palletsprojects.com/en/2.11.x/
[cmark-gfm]: https://github.com/github/cmark-gfm.git
[yaml]: https://pyyaml.org/
