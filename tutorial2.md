# Tutorial Part 2

## Add a Footer

We will now add a footer to the page to demonstrate a few more Halcyon
features. Our footer will contain a copyright message and navigation
links for the next and previous pages.

Add a copyright value to `sitemap.yml`. It doesn't matter where in the file
this appears.

```yaml
copyright: "&copy; 2020 Brian Stafford"
```

Add the following to `templates/default.html` at line 14 and rebuild.

The `previous()` and `next()` methods belong to the current page and find the
previous and next pages in the sequence argument.

```html
    <hr />
    <p>
      {{ copyright }}
      &middot;
      <a href="{{ previous(pages).url }}">Previous</a>
      &middot;
      <a href="{{ next(pages).url }}">Next</a>
    </p>
```

Not quite, the first and last pages have empty links for Previous and Next
respectively.

Since `previous()` and `next()` are undefined if the page
does not belong to the sequence or if there is no previous or next page, we
can use this feature to fix the footer as follows:

```html
    <hr />
    <p>
      {{ copyright }}
      {% set link = previous(pages) %}
      {% if link  %}
      &middot;
      <a href="{{ link.url }}">Previous</a>
      {% endif  %}
      {% set link = next(pages) %}
      {% if link  %}
      &middot;
      <a href="{{ link.url }}">Next</a>
      {% endif  %}
    </p>
```

Now the first and last page in the pages sequence have only one link in the
footer. Before moving on we'll make one more aesthetic improvement.
Firstly, change the links as follows to add the page titles to the links:

```html
      <a href="{{ link.url }}"><b>Previous</b> ({{ link.title or link.content.heading }})</a>
      ...
      <a href="{{ link.url }}"><b>Next</b> ({{ link.title or link.content.heading }})</a>
    </p>
```

The final version of `templates/default.html` is:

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
      <li><a href="{{ link.url }}">{{ link.title or link.content.heading }}</a></li>
      {% endfor %}
    </ul>
    {{ content }}
    <hr />
    <p>
      {{ copyright }}
      {% set link = previous(pages) %}
      {% if link  %}
      &middot;
      <a href="{{ link.url }}"><b>Previous</b> ({{ link.title or link.content.heading }})</a>
      {% endif  %}
      {% set link = next(pages) %}
      {% if link  %}
      &middot;
      <a href="{{ link.url }}"><b>Next</b> ({{ link.title or link.content.heading }})</a>
      {% endif  %}
    </p>
  </body>
</html>
```

## The !markdown Tag

Sometimes it is convenient to include text to be marked up in the sitemap, for
example we could add a header with a disclaimer at the start of every page in
the tutorial.

The disclaimer is added to `sitemap.yml`:

```yaml
disclaimer: !markdown |
  This tutorial makes **every effort** to be accurate but there is no warranty
  that the examples are correct, or even work at all!.
  > But where it is inaccurate, it is *definitively* inaccurate.
  >
  > -- Douglas Adams

  If they do work *then lucky you!*
```

and extra lines in the template add the disclaimer just before the content,
if present.

```html
    {% if disclaimer %}
    <hr />
    {{ disclaimer }}
    <hr />
    {% endif %}
    {{ content }} <!-- this line as before -->
```

The disclaimer is added to each page fully marked up and before the main
content.
