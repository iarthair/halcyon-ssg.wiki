# Tutorial Part 1

Getting started with Halcyon is pretty straightforward.  We can start by
generating a very traditional website from Halcyon's Markdown documentation.

Building a modern responsive site isn't much different in principle, the only
real differences are the use of CSS, Javascript and significantly more complex
structures in the HTML itself.  A traditional web site has much less
boilerplate making it a better choice to demonstrate principles.

## Traditional Web Site

Create `sitemap.yml` with the content below.

```yaml
# Halcyon sitemap structure

title: "Halcyon"

pages:
  - !page
    content: index.md
  - !page
    content: description.md
  - !page
    content: download.md
  - !page
    content: tags.md
  - !page
    content: tutorial.md
```

Create a directory `templates` and add
add an HTML template file, `templates/default.html`.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>{{ title }}</title>
  </head>
  <body>
    {{ content }}
  </body>
</html>
```

The curly brackets (braces) are part of Jinja's syntax and substitute the
corresponding value from sitemap.yml.  'title' refers to the global value
taken from line 3 of sitemap.yml and 'content' is a local variable belonging
to the current page.

Run Halcyon and browse the resulting site. For example:

```sh
$ halcyon
$ firefox html/index.html
```

## Navigation

So far, so good, but our website has no navigation making it difficult to
browse.  Halcyon does not support site navigation by design, however it does
make it easy to implement this in the page template. Modify
`templates/default.html` by changing the '<body\>' element.

```html
  <body>
    <h1>Index</h1>
    <ul>
      {% for link in pages %}
      <li><a href="{{ link.url }}">{{ link.url }}</a></li>
      {% endfor %}
    </ul>
    {{ content }}
  </body>
```

In the example above '{%' and %}' introduce Jinja control statements.
In this case we loop over each of the pages and build an index using each
page's URL.

This works because we added all the '!page' tags to the 'pages' sequence
which is available to Jinja as a global value. Inside the for loop,
`link` is set to each page in turn.

Save the file, re-run Halcyon and refresh the page in your browser. If you want
a mid-90's style website then you are pretty much there!

## Improvement

However there is still room for improvement. The template so far uses little of
Halcyon's features.

The navigation menu could be improved by using each page's title rather than
showing its URL which can be cryptic.  There are a few options to do this, for
example by adding a 'title:' for each page in either the sitemap or in the
page's frontmatter. We will examine this option later but for now we can use
Halcyon's feature to extract the title from the Markdown text itself. We
can use the content's 'heading' property.

Change line 10 of `templates/default.html` as follows:

```html
      <li><a href="{{ link.url }}">{{ link.content.heading }}</a></li>
```

Re-run Halcyon and reload the page.  Almost right. The 'heading' property is
the text from the first level 1 or 2 heading in the text which isn't always
what you might want.  We can fix this by setting 'title:' as mentioned above.
If 'title:' has not been set explicitly then, as a convenience, Halcyon copies
the value of 'content.heading' into 'title' automatically.

```yaml
---
title: Download
---
```

Update line 10 of `templates/default.html` once more:

```html
      <li><a href="{{ link.url }}">{{ link.title }}</a></li>
```

This tells Jinja to use the value of `link.title` if it exists or the
`link.content.heading` property otherwise.

The final version of `templates/default.html` now reads:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>{{ title }}</title>
  </head>
  <body>
    <h1>Index</h1>
    <ul>
      {% for link in pages %}
      <li><a href="{{ link.url }}">{{ link.title }}</a></li>
      {% endfor %}
    </ul>
    {{ content }}
  </body>
</html>
```

We are now ready for the [next part](tutorial2.html) of the tutorial.
