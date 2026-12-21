# Crab Laboratory

Crab Lab is open-source science at every scale. A freeze-dried lab-in-a-box starts near $40. A solar shipping-container lab is the field scale, near $100k. Kits ship with no cold chain and an open bill of materials.

Live site: [crablaboratory.com](https://crablaboratory.com)

## Local preview

The site is one static page, `index.html`. There is no build step. Netlify publishes the repository root.

Python 3 serves a local preview:

```bash
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080).

## Checks

These commands match the GitHub Actions checks:

```bash
python3 .github/checks/check_links.py
python3 .github/checks/ste_check.py --fail-over 0.6
```

## License

MIT. Copyright 2026 Elliot Roth. See [LICENSE](LICENSE).
