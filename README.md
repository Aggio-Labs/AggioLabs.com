# AggioLabs.com

The main website of [Aggio Labs](https://github.com/Aggio-Labs), at
<https://aggiolabs.com>: what Aggio Labs is, and the links to its applications
(Ordito, Trama, AggioBubbles, AggioCad, AggioAssistant), in French and in
English.

## Try It

The pages are served as they are, with nothing to build. With Python 3:

```sh
python3 -m http.server --directory Site
```

Then open the address it shows.

## Publish It

Each push to `main` publishes `Site` on GitHub Pages
(`.github/workflows/pages.yml`). It is set up once:

1. In Settings, Pages: the source is **GitHub Actions**, the custom domain
   `aggiolabs.com`, with **Enforce HTTPS**.
2. At the registrar of the domain, the records of
   [GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)
   for `aggiolabs.com`, and a `CNAME` of `www` to `aggio-labs.github.io`.

## Credits

| What | By | What it is used for |
| --- | --- | --- |
| [GitHub Pages](https://docs.github.com/en/pages) and [GitHub Actions](https://docs.github.com/en/actions) | GitHub | Host the website and publish it |
| [Space Grotesk](https://github.com/floriankarsten/space-grotesk) | Florian Karsten, SIL Open Font License 1.1 ([text](Site/fonts/OFL.txt)) | The font of the website and of Aggio Labs |

Aggio Labs is not affiliated with these companies or projects, nor with the
makers of the software its applications work with; their names and marks belong
to their owners.

## Licence

This website is free software, under the
[GNU General Public License v3](LICENSE).

## The Folders

| Folder or file | What it holds |
| --- | --- |
| `Site` | The website: the French page, the English one in `en`, the style sheet, the pictures and the font |
| `Conventions` | The rules of this repository |
| `AGENTS.md` | What an AI model reads first in this repository |
| `.github` | The workflows and the settings of the linters |
