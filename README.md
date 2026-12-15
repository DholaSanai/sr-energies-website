# SR Energies website

Static site (index.html + images/) served by GitHub Pages at https://srenergies.pk.
Every push to `main` goes live automatically within a minute or two.

To change the site, edit `index.html` or replace files in `images/`, then commit and push.
`CNAME` holds the custom domain; don't delete it.

## SEO

- Page title, description, Open Graph/Twitter tags and the LocalBusiness schema (JSON-LD) live in the `<head>` of `index.html`. If the phone number, address or services change, update them there too.
- `sitemap.xml` and `robots.txt` sit at the site root. Bump `<lastmod>` in `sitemap.xml` after big content changes.
