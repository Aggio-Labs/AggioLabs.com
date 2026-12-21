# The Conventions of AggioLabs.com

The rules of this repository only, each with its reason. The rules every
repository of Aggio Labs follows (Git, Files, Markdown, HTML, CSS, Credits) are
in <https://github.com/Aggio-Labs/.github/tree/main/conventions>, and are not
repeated here.

## Pages Without a Build

- The website is what `Site` holds: HTML and CSS written by hand, with no
  framework, no script and no build. Opening `Site` with any web server shows
  the website as it is published.

*Why: a few pages of text and links need nothing more, and nothing has to be
kept up to date for them to go on working.*

## Two Languages, One Page

- The French page is `Site/index.html`, the English one `Site/en/index.html`.
  A change of one is made in the other in the same commit: same parts, same
  order, same links (but for a guide that has a page in each language).

*Why: a visitor who changes language finds the same thing.*

## What Is Said of an Application

- Its state and what it does come from its own README, never announced here
  before it is true there. An application still changing says so beside its
  name, not only on the page it links to.
- An application that runs in the browser links to its address; one that does
  not links to its latest release, its guide and its code.

*Why: the README is written by who works on the application; a promise made
here and not kept there misleads the visitor.*

## The Pictures

- The logos are copies of the brand kit (`assets/brand` of
  `Aggio-Labs/.github`), never redrawn here: `ordito.svg` is its logo in white,
  since it stands on the orange of Ordito. `favicon.svg`, `trama.svg`,
  `aggiobubbles.svg` and `aggioassistant.svg` are drawn by hand here.

*Why: a logo changed in the brand kit is copied again, and stays the same
everywhere.*
