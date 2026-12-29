# Liam Gamache · D1srupt3d

This repo serves a single static page at [pub.d1srupt3d.dev](https://pub.d1srupt3d.dev) publishing my PGP public key.

## Verify

```
87AE 6904 63DE 69CF D129  6961 086E 2A2C F6CD 0CD5
```

## Import

```bash
curl -fsS https://pub.d1srupt3d.dev/key.asc | gpg --import
```

## Use

```bash
# Encrypt a message to me
gpg --encrypt --armor --recipient liam@gamache.dev message.txt

# Verify a signature from me
gpg --verify file.sig file
```

## Contact

<liam@gamache.dev>

## Site assets

Edit search and social metadata in `index.html`. The Open Graph and X cards
share the 1200 × 630 JPEG at `og-image.jpg`. The PNG icons use the D1 mark
from `favicon.svg`, and `site.webmanifest` lists the home-screen icons.
When adding or renaming a public file, update the staging list in
`.github/workflows/pages.yml` so GitHub Pages serves it.

---

Only public keys live here.
