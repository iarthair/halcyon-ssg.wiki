# Tutorial Part 3

This part of the tutorial demonstrates some more features of Halcyon pages and
content.

Our basic web site is reasonably complete, if not exactly pretty.  Adding a few
images and some CSS to style it would considerably modernise its appearance but
that is left as an exercise.

## Blogs

Halcyon has features useful for creating blog pages. Or to be more precise,
Halcyon has no features specific to blogging, but some of its features,
especially when combined with certain Jinja template features, make this easy.

We have already seen the `previous()` and `next()` functions to make links to
adjacent pages and extracting titles from pages when making the navigation
menu.  Halcyon page and content tags also provide a facility to get a timestamp
for content, and to generate an excerpt from the page text.  We will create an
overview page linking to each page in our example site, similar in concept to a
blog overview page.

To emphasise the point that it is not required, the overview will have no
content of its own.  It will include the page title, the date and an excerpt
from the text, followed by a link for each page in this document.  Since this
page is structured differently, we will need to use a different template for
that page.

Create a new template `templates/overview.html`.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>{{ title }}</title>
  </head>
  <body>
    <h1>{{ title }}</h1>
    {% for summary in pages %}
    <h2>{{ summary.title or summary.content.heading }}</h2>
    <h3>{{ summary.date }}</h3>
    <p>{{ summary.content.excerpt|truncate(72) }}</p>
    <p><a href="{{ summary.url }}">Go To Page</a>
    {% endfor %}
  </body>
</html>
```

The Halcyon `!content` variable supports a `heading` property which we have
already seen and also an `excerpt` property which is text extracted from the
first paragraph in the Markdown text. This could be long so Jinja's
`truncate()` filter is used to limit the amount of text displayed.

Add the following to the sitemap.

```yaml
overview: !page
    title: Overview
    theme: overview.html
    path: overview.html
```

This creates a page that has no content of its own, it follows that it has no
file to contain any frontmatter. Therefore the page title is specified directly
in the sitemap. The same consideration applies to the name of the output file
which must also be specified explicitly.

The new template file is specified by 'theme' and the output filename with
'path'.  It does not matter that it has the same name as the template file
because templates and output files do not share the same directory.

Run Halcyon and the resulting [overview page](overview.html) is available.

The dates are printed in ISO format which is not particularly readable so
we will use a filter to reformat into something more readable.  Halcyon
provides a 'date' filter to do this.  Modify the template to change the date
heading:

```html
    <h3>{{ summary.date|date }}</h3>
```

The overview should now read much better.

The simple overview template doesn't have the standard header and footer.  This
could be copied from the `default.html` template but it is better to use
template inheritance. This is a Jinja rather than a Halcyon feature however it
is simple and useful to do. Add the following lines flanking the content line
in `default.html` to read as follows:

```html
    {% block content %}
    {{ content }}
    {% endblock content %}
```

Now edit `templates/content.html` to read as follows:

```html
{% extends "default.html" %}
{% block content %}
    <h1>{{ title }}</h1>
    {% for summary in pages %}
    <h2>{{ summary.title or summary.content.heading }}</h2>
    <h3>{{ summary.date|date }}</h3>
    <p>{{ summary.content.excerpt|truncate(72) }}</p>
    <p><a href="{{ summary.url }}">Go To Page</a>
    {% endfor %}
{% endblock content %}
```

Problem solved. But this is not a tutorial about Jinja templates, which have
[excellent documentation][1] so we'll leave it at that.
The overview page has no entry in the index. That will be left as an exercise
(hint: added it to the `pages:` list but you will need to modify the
overview template to skip itself when listing pages).

[1]: https://jinja.palletsprojects.com/en/2.11.x/templates/

## Easier Blogging

It would be much easier to maintain a blog if we could just drop new articles
into a directory and regenerate the web site, rather than having to edit
`sitemap.yml` for each and every file, every time we want to do this. Indeed
this would make maintenance of many websites much easier.

Let's assume we have a directory called `blog` and all our articles are
copied here. The blog articles are, of course, Markdown files with the usual
frontmatter, if required.

Edit `sitemap.yml` to add the lines

```yaml
# Add the blog page to the list of pages, shown first here for clarity.
pages:
  - !page
    path: blogindex.html
    title: Blog
    theme: blog.html

# Add this anywhere suitable
blog: !search blog
```

This tells Halcyon to search for content in the directory `blog` and all its
sub-directories.  For every Markdown file it finds it adds a page as if

```yaml
  - !page
    path: file.html
    content: !content file.md
```

had been explicitly typed in.  Now we can create the file `templates/blog.html`.
This is very similar to the overview page we created above. The only essential
change is to create the summary from `blog` instead of `pages` because that
is where we have configured our blog section of the website. Changing `summary`
for `article` just makes the template read better.

```html
{% extends "default.html" %}
{% block content %}
    <h1>{{ title }}</h1>
    {% for article in blog %}
    <h2>{{ article.title or article.content.heading }}</h2>
    <h3>{{ article.date|date }}</h3>
    <p>{{ article.content.excerpt|truncate(72) }}</p>
    <p><a href="{{ article.url }}">Go To Page</a>
    {% endfor %}
{% endblock content %}
```

If we were to run Halcyon now, it would scan and build all the blog pages it
finds and add a page with the blog index and extracts.  However the scan finds
files in no particular order, so we should probably sort them by date with the
most recent article listed first.  Also, the blog pages are using the default
template, which will be missing the correct links in the footer, and the
navigation on each page should be relevant to the blog.

Let's fix that before proceeding.

Edit the `for` loop in the template to sort entries by date (remember that
the date will need to be set in the blog article's frontmatter otherwise
the file's modification time will be used which may not be what you want).

```html
    {% for article in blog|sort(attribute="date", reverse=True) %}
```

We need a template specifically for the blog posts to fix the footers,
but first we need to edit `default.html` again and add the following lines
flanking the footer sections:

```html
    <p>
      {{ copyright }}
      {% block footer %} <!-- new line -->
      {% set link = previous(pages) %}
      <!-- etc as before -->
      {% endif  %}
      {% endblock footer %} <!-- new line -->
    </p>
```

Create a new template for blog articles, `templates/article.html`

```html
{% extends "default.html" %}
{% set blog_by_date = blog|sort(attribute="date", reverse=True) %}
{% block footer %}
    {% set link = previous(blog_by_date) %}
    {% if link  %}
    &middot;
    <a href="{{ link.url }}"><b>Previous</b> ({{ link.title or link.content.heading }})</a>
    {% endif  %}
    {% set link = next(blog_by_date) %}
    {% if link  %}
    &middot;
    <a href="{{ link.url }}"><b>Next</b> ({{ link.title or link.content.heading }})</a>
    {% endif  %}
{% endblock footer %}
```

In each of the blog articles, add `theme: article.html` to the frontmatter
to make sure this template is used.

Now when we run Halcyon, it will scan the blog directory. For each article it
finds it will create a page and and add a page with the blog index and
extracts. The blog pages themselves have links to the previous and next
articles in the footer and everything is ordered by date.  The index at the top
of the blog pages still refers to the main site pages, this may be what is
wanted, or, it could be augmented or replaced by an index of, say, the three
most recent articles.  The page header can be marked as a block and extended in
the same way as we did for the footer above, with the replacement content in
the `article` template.

# Missing Topics

`!config` tag

`date` filter


