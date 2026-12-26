# stagewake-site

Support and privacy pages of the StageWake app, served with GitHub Pages. Plain HTML and CSS, without a build step.

| Page | English | German |
| --- | --- | --- |
| Support | `/` | `/de/` |
| Privacy policy | `/privacy/` | `/de/privacy/` |

- The app and the App Store link to these paths. Do not rename them without leaving a redirect.
- Links are relative, so the site works on `github.io` and on its own domain.
- Change both languages together, and update the date in the privacy policy.
- Before publishing, replace every placeholder: `grep -rn 'class="todo"' --include='*.html' .`
