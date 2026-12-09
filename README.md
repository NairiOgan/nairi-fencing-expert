# Nairi Oganesian | Fencing Expert

Personal landing page for Nairi Oganesian, sales representative at Pro Vinyl and Aluminum Fencing. A single static page: `index.html` (inline CSS and JS, no build step) plus images in `img/`.

Live at https://nairiogan.github.io/nairi-fencing-expert/ (GitHub Pages, main branch). When a custom domain is connected, update `canonical`, `og:url` and the image URLs in `<head>` of `index.html`.

## Run locally

```sh
python3 -m http.server 8765
# open http://localhost:8765
```

## Ads and Instagram traffic

- `?type=aluminum` (also `vinyl`, `gate`, `topper`, `patio`) preselects the project type and changes the hero button.
- `?for=commercial` or `?for=contractor` preselects the client type.
- UTM tags, `fbclid` and `gclid` are saved for the session and sent with every form as a hidden `Source` field.
- Meta Pixel / GA4: paste the snippet where the comment in `<head>` says so. Lead and Contact events are already wired to `fbq()`, `gtag()` and `dataLayer`.

## Forms

Forms post to formsubmit.co. The first submission needs a one-time activation by email.

## Files

- `index.html`: the whole page
- `img/`: photos, partner logos, color renders, popup photos, article covers
- `nairi.vcf`: contact card for "Save my contact"
- `favicon.ico`, `favicon-32.png`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`: icons
