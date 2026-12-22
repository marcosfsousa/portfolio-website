# marcossousa.de

Dies ist der Quellcode von [marcossousa.de](https://marcossousa.de), der Website von Marcos Sousa, selbstständiger Software- und KI-Entwickler.

This is the source of my website. I am Marcos Sousa, a freelance software and AI developer in Buttenwiesen, near Augsburg in Germany. The site explains what I can do for small and medium-sized companies and shows my projects.

If you want to know what I offer, start with [the website](https://marcossousa.de). If you want to see how I work, read on.

## How it is built

I build and maintain this site with [Claude Code](https://claude.com/claude-code), an AI coding tool. I set the rules and decide what goes live.

- **Rules:** [CLAUDE.md](CLAUDE.md) holds the standing rules for the site. Claude Code reads them in every session.
- **Reasons:** [docs/DECISIONS.md](docs/DECISIONS.md) records why the design and markup are the way they are.
- **Work:** Normally, a piece of work starts as an issue with clear acceptance criteria. The change then comes as a pull request with a preview, and a separate Claude Code review is posted on it before I approve the merge. Not every pull request has all three.
- **Live check:** After a deploy, the pages served on marcossousa.de are checked, not just the files in this repo.

A small example: [issue #36](https://github.com/marcosfsousa/portfolio-website/issues/36) asks for a clearer navigation, and [pull request #38](https://github.com/marcosfsousa/portfolio-website/pull/38) contains the change and its review.

## Main technical choices

- **Plain HTML and CSS, no build step.** A site this small gains nothing from a site generator.
- **No tracking scripts and no cookies.** Visits are only counted on the server, by the host, Netlify.
- **No external fonts, scripts or embeds.** Pages load nothing from other services. The one form, on the checklist page, sends data to Brevo only when it is submitted.
- **System fonts.** There is nothing to download, and the site follows the light or dark setting of your device.
- **Basic technical SEO.** Descriptions, canonical addresses, a sitemap and structured data, all written by hand in the HTML or as plain files.
- **Only `site/` is published.** Notes and rules stay in the repo and are not served on the website.

## Repo map

| Path | Content |
| -- | -- |
| `site/` | The website: one folder per page, one stylesheet |
| `docs/DECISIONS.md` | Design and markup decisions, with reasons |
| `CLAUDE.md` | Standing rules for the site |
| `netlify.toml` | Hosting settings and redirects |

To view the site locally, you need Python 3. Run this in the repo folder:

```
python -m http.server 8000 --directory site
```

Then open http://localhost:8000. On macOS or Linux, the command may be `python3`. Redirects such as `/karte` only work on Netlify. The form on `/ki-check/` is live even in the local copy, so please do not submit it.

## Contact

[marcossousa.de](https://marcossousa.de) or [marcos@marcossousa.de](mailto:marcos@marcossousa.de)
