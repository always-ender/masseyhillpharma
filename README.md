# Massey Hill Pharmacy website

Website for Massey Hill Pharmacy, an independent pharmacy at 1072 Southern Ave, Fayetteville, NC.
Live at [masseyhillpharmacy.health](https://masseyhillpharmacy.health).

## How it works

- `index.html`: the whole site (markup, styles and scripts). No build step.
- `img/`: photos, icons and the link-preview image.
- `CNAME`: the custom domain.

Hosted on GitHub Pages from the `main` branch (root folder). DNS is at Namecheap: four `A` records
for `@` pointing to GitHub Pages, and a `www` CNAME to `always-ender.github.io`.

## Updating

Edit the files and push to `main`. GitHub Pages publishes within a minute or two.

The holiday dates in the page's structured data (`specialOpeningHours`) are year-specific, so update
them each year.
