# Configuration Variables

Global configuration variables may be specified either at the top level of
`sitemap.yml` or under the `halcyon:` key; the latter is recommended.
Regardless of location, global configuration variables are removed and
processed; the processed versions are always recreated under `halcyon`.

Local configuration variables are specific to a particular page. These may be
specified at the global level to provide default values for all pages.

## The `halcyon:` Key

The following global configuration variables are available:

Variable | Default
----|--
`date_format` | `'%A %-d %B %Y %H:%M'`
`output_dir` | `./html`
`root` | `/`
`template_path` | `./templates`
`sass_path` | `./sass:./scss`
`assets_path` | `./assets`
`theme_path` | System-specific
`include_path` | System-specific
`pages` | Generated

### `date_format`

Default format for printing dates if the format argument to the date filter
is omitted.  This should be a string acceptable to `strftime()`.

### `output_dir`

Assets and generated files are created under the specified directory.
`output_dir` should correspond to an HTTP server's document root.

The directory pathname and the value of the `path` variable for the generated
page are combined to create the pathname of the file. Static files are named
by combining the directory pathname with the name of a file found under
one of the items in the `assets` path starting at the last component of the
`assets_path`.

### `root`

This is combined with the value of `path` to create the path component of the
output file's URL. This value is used to set the page variable `url`.

### `theme_path`

Search path for Halcyon themes.  A Halcyon theme is simply a directory
with sub-directories for a collection of templates and static files belonging
to the theme.

The default is a system specific list of data directories separated by a `:`
concatenated with `halcyon/<theme>/<subdir>`, where `<theme>` and `<subdir>`
are replaced by the theme name and jinja, assets or scss respectively.

### `include_path`

Search path for include files. Similar to `theme_path` except it is used to
locate templates or static content which can override theme defaults.
`include_path` is searched before `theme_path`.

### `template_path`

Directories path to search for Jinja template files. Searched before
`include_path`.

### `sass_path`

Directories path to search for Sass/SCSS library files. Searched before
`include_path`.

### `assets_path`

Directories path to search for assets files. Searched before `include_path`.

### `pages`

A list of output pages to be generated. This is automatically generated based
on the `!page` tags in `sitemap.yml`.

## Global Variables

Variable | Default
----|--
`theme` | `halcyon`

The only global variable is `theme`.  This is used to qualify `theme_path`
when searching for theme paths.

## Page Variables

Page variables are specific to individual pages. They are either specified
locally to the `!page` tag or as a top level global variable, to provide a
default value for all pages.

Local variables may be specified in `sitemap.yml` or in a markdown file's
metadata or frontmatter if `content` references a Markdown file.  Values
specified in Markdown metadata take precedence over frontmatter which, in turn,
overrides values in `sitemap.yml`.

Variable | Default
----|--
`layout` | `default`
`content` |
`title` | See note
`date` | See note
`path` | Required  - see note
`url` | Generated from `path`

* Note --- if `date` is not specified and the page `content` variable is a file
  then the value of `date` is the file's modification time.

### `layout`

Specify layout template from theme. If not specified, `default` is used. An
appropriate extension for the theme file is supplied if not explicit. Currently
only '.html' is supported.

### `content`

The primary content of a page. If set to the value of a `!content` tag,
variables from the metadata or frontmatter are merged with the page variables.
If the value is the name of a markdown file, the `!content` tag is implied.  If
a file is specified using `!content` or `!plaintext` the `path` variable is set
automatically from the filename, replacing the extension with `.html`.

### `title`

Page title.

### `date`

Format for printing dates / times.

### `path`

Relative pathname for output page. If `content` references a file it is derived from
the filename as described above, otherwise it must be explicitly specified.

### `url`

URL path component for output page. Derived from `path` and `root`.

