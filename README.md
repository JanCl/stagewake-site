# stagewake-site

Support, privacy and imprint pages of the StageWake app, served with GitHub Pages. Plain HTML and CSS, without a build step.

| Page | English | German |
| --- | --- | --- |
| Support | `/` | `/de/` |
| Privacy policy | `/privacy/` | `/de/privacy/` |
| Imprint | `/imprint/` | `/de/imprint/` |

- The app and the App Store link to these paths. Do not rename them without leaving a redirect.
- Links are relative, so the site works on `github.io` and on its own domain.
- Change both languages together, and update the date in the privacy policy.
- Pages that show a name or postal address carry `<meta name="robots" content="noindex, noarchive">` and are listed in `robots.txt`. The support pages stay findable.
- `robots.txt` only works at the root of a host, so it has no effect on `github.io/stagewake-site`. Do not block search engines in it: they have to read a page to see its `noindex`.
- Before publishing, replace every placeholder: `grep -rn 'class="todo"' --include='*.html' .`
