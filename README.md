# Project e-Golf

## Introduction
This is the repository that hosts the blog for Project e-Golf. You can find
this blog at [basilfx.github.io/project-egolf](https://basilfx.github.io/project-egolf/).

## Getting started
The blog is built with [Jekyll](https://jekyllrb.com/). You need the Ruby
version listed in `.ruby-version`, and ImageMagick to resize the images. On
macOS, you can install both using [Homebrew](https://brew.sh/) and
[rbenv](https://rbenv.org/):

```sh
brew install rbenv imagemagick pkgconf
rbenv install
```

Then install the dependencies and start a local server:

```sh
rbenv exec bundle install
rbenv exec bundle exec jekyll serve
```

The blog is now available at <http://localhost:4000/project-egolf/>. The first
build takes about a minute, because all images have to be resized.

The search uses [Pagefind](https://pagefind.app/), which needs Node.js. To use
the search locally, create the search index after the blog has been built:

```sh
npx --yes pagefind@1.6.0 --site _site
```

Posts are in `_posts`, and their images are in `assets/posts`. Every push to
`main` is published automatically using GitHub Actions.

## License
The work in this repository is covered by CC BY-NC-SA 4.0. See the `LICENSE.md`
file for more information.

## Disclaimer
Use this project or information at your own risk. I cannot be held responsible
for any injuries or damages.
