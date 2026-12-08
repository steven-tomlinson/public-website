# thefirm.codes

The Firm's public website: one static page, no build step. Merging to `main` publishes it to GitHub Pages (see `.github/workflows/deploy.yml`).

- Copy matches The Firm's LinkedIn page (linkedin.com/company/the-firm-codes). Change both together.
- Offer names and prices mirror `src/data/site.ts` in steven-tomlinson/steventomlinson.dev, which is the source of truth.
- `style.css` is copied from steventomlinson.dev so the two sites look the same.

## Project network
Every project site carries the same "Projects by Steven Tomlinson" links, so the sites link to each other:

| Site | Line |
| --- | --- |
| https://steventomlinson.dev/ | Software architect, 30+ years |
| https://thefirm.codes/ | The Firm, consulting practice |
| https://pakana.net/ | Construction payments and lien waivers |
| https://lumenals.com/ | Free space game in your browser |
| https://store.lumenals.com/ | Self-hosted store platform demo |

## DNS (Namecheap)
- `@` A records: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 (GitHub Pages)
- `www` CNAME: steven-tomlinson.github.io
- Leave the MX and TXT records alone: they carry email for the domain.
