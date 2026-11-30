# X Network Ltd website

Public site for [xnetworkltd.co.uk](https://xnetworkltd.co.uk), served from the `main` branch on GitHub Pages. Keep the `CNAME` file (`xnetworkltd.co.uk`).

This preview branch (`finish-jetwash-30nov`) is **not live**. Do not merge to `main` until Dave signs off.

## What this branch adds

- Missing service images for groundworks, site labourers, traffic management and site support trades (the live site pointed at `.webp` / `.jpg` files that were not in the repo).
- Jet Washing as a service, with a black and gold image, a services / home / We are section, and a Book option that preselects it (`book.html?service=jet-washing`).
- Accreditations page and three short blog pieces, folded in from a local draft that had not been pushed. Blog copy is written to house style (no client names, sites, crew numbers or real job photos).
- Copyright notice in the footer: © 2026 X Network Ltd / David Waugh (Company No. 17245671). LICENSE, NOTICE and OWNERSHIP.md included.
- Booking form is unchanged: mailto to xnetworkltd@gmail.com.

## Preview locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000/

## To publish (only after Dave approves — do not do this yet)

1. Dave signs off the preview screenshots and wording.
2. Merge this branch to `main` only after that sign-off. GitHub Pages serves `main`.
3. After it is live, check the home, services, We are, Book, accreditations and blog pages on desktop and mobile.
