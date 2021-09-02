# Halcyon

## What is Halcyon?

**Halcyon** is a simple static website generator written in Python3 and based
on [Jinja2][1] and [PyYAML][2] and [cmark-gfm][7].

## Seriously? Another Static Site Generator?

It came about because I was putting together a website using [Jekyll][5], which
is a great tool and I thoroughly recommend it, but I found Ruby's module
infrastructure infuriating.  As I develop across a few machines regularly I
wanted compatible environments on each, but after a few false starts I ended up
with Ruby broken and un-uninstallable on one system and what did work wasn't
compatible with my other system.

## Aren't There Alternatives?

I have used [Sphinx][3] and [Mkdocs][4] to build documentation, they are
excellent tools, however they have different aims than Jekyll being intended
for documentation rather than general websites.  Being Python applications,
however, I have a lot more experience with the Python development environment
and I find them no trouble.

## So Adapt Mkdocs, Duh!

Rather than figuring out how to adapt Mkdocs, which I really should have done,
I knocked up a simple Python script which satisfied my immediate need. I could
have made more effort to understand Mkdocs, however it has been a few years
since I wrote a serious Python program, so I decided it would be handy to
revise my skills, particularly adapting to Python 3 differences.  Additionally
it was a useful exercise to familiarise myself with PyYAML and Jinja.

## Ok So Your Python Skills Are Back. Now What?

After a few days' hacking the script got a bit too long so I split it into
modules which better separate functionality and is package manager friendly.
This also helps give it an air of professionalism!

## Wait! What? You Want Me To Use This?

Why not?  Well, if you want a mature production quality static site generator,
use one of the programs above; if you want to hack and extend, Halcyon is much
simpler to understand and modify.  Perhaps it needs a bit more work but it's
pretty flexible so far. In any case I've used it to build a few websites and
everything seems reliable.

## Right, I'm Onboard! Where Do I Get Halcyon?

Clone from <https://github.com/iarthair/halcyon-ssg.git>.

## I Lied, I'm Not!

That's fine too.

## One More Thing ... Why Halcyon?

It's my place of peace after the frustration of trying to use other tools.

Also because I was adapting the [Halcyonic theme from HTML5UP][6] so I called
the original script halcyonic.sh. The name stuck in my head but Halcyonic isn't
a word.

[1]: https://jinja.palletsprojects.com/en/2.11.x/
[2]: https://pyyaml.org/
[3]: https://www.sphinx-doc.org/en/master/
[4]: https://www.mkdocs.org/
[5]: https://jekyllrb.com/
[6]: https://html5up.net/halcyonc
[7]: https://github.com/github/cmark-gfm.git
