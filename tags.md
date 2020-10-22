# YaML tags.

Halcyon implements the following tags to mark points in the sitemap
which specify output pages and included input and configuration files.

## `!page` -- Create Output Page

Mark variables from a YaML mapping for creating an output page.  When Halcyon
encounters a `!page` tag it adds the mapping to an internal list of pages to
generate. To operate correctly the mapping should contain at least the
following values:

Variable | Default | Description
----|--|--
content | | If set, merge Markdown frontmatter with the page variables.
path | html | Output file's pathname.
url | | Path component of the page URL.
page | | Self reference for better Jekyll compatibility.
theme | | Name of template to render this page.

Any non-special page variable may be tagged as content, and a  page can contain
any number of `!content` tagged variables.

However, Halcyon treats the `content` variable specially and this should be
used for primary content.  Any frontmatter found the the Markdown file is
merged with the page variables before computing defaults for the special
variables.

In addition, when a page is rendered in a template the following methods are
available:

Method | Arguments | Description
---|---|---
next | list | Find the page after the current page in the specified list.
previous | list | Find the page before the current page in the specified list.

If necessary, a page can be referenced from several places in the sitemap
by using YaML alias references. 

## `!content` -- Include Markdown Content

`!content` includes content from a markdown file. It may appear anywhere in the
sitemap and need not be part of an output page.  The `!content` is recognised
automatically when a scalar value looks like a Markdown filename. This is
recognised by having one of the commonly used filename extensions, typically
'.md'.  Markdown files may optionally contain 'frontmatter' which is YaML
structured data between YaML document marks ('---').

The values created using `!content` have the following properties:

Property | description
---|---
filename | Source file name.
date | Source file modification time.
source | Unprocessed (raw) text less any frontmatter.
excerpt | Raw text from the first paragraph in the document.
heading | Raw text from the first level 1 heading in the document.
frontmatter | YaML structured front matter, if provided.
metadata | Markdown metadata, if supported.
toc | List of 3-tuples for first and second level headings, if supported.

If the source frontmatter does not specify a `date` value, the source file's
modification time is used.  The actual modification time is always available
as the date property.

## `!markdown` -- Include Markdown from YaML Value

Mark a value for processing as Markdown. This is intended for shorts pieces of
text which might benefit from inline ior block markup but which storing in a
separate file might be overkill.

If the raw text is required it can be accessed via the value's `source`
property as for `!content`. No other properties are supported.

## `!search` -- Automatically Create Output Pages

Halcyon can automatically perform a recursive directory scan for markdown files
using `!search`. The parameter is a list of dircetories to search for content.
Directories are separated with the system's PATH separator (normally ':',
';' for Windows).

Halcyon automatically creates a list of pages with default settings for each
file it finds. These may use frontmatter to override or augment the default
page setting.

## `!config` -- Include Extra Configuration

Finally '!config' is used to read extra configuration files. The parameter is a
list of directories to search using the same syntax as `!search`.  Unlike
`!search`, only a single level directory scan is performed.

Halcyon scans each directory and for each YaML file it finds, a variable with
the same name as the file stripped of its extension and any punctuation, is
created containing the content read from the file.

