# jharvey-kcgs.github.io

Public showcase site for Jaxon Harvey's apps and projects, hosted on GitHub Pages.

Live site: https://jharvey-kcgs.github.io/

## What's here

- Home page with a short dev bio and a card for each app
- One page per app (showcase, privacy policy, support), at `/<app-slug>/`
- Store listings (App Store Connect, Google Play) point to the privacy and support pages here

## Structure

```
_config.yml          Site settings
_data/apps.yml       One entry per app; drives the home page cards and every app page
_layouts/            default.html (page shell), app.html (app page header and nav)
assets/css/          style.css
assets/apps/<slug>/  Icons and screenshots for each app
<slug>/              index.md (showcase), privacy.md, support.md
privacy.md           Privacy policy for this site
```

Built with Jekyll, which GitHub Pages builds automatically. No build step or Actions needed.

## Adding or updating an app

1. Add or edit its entry in `_data/apps.yml` (`status`: `live`, `soon` or `hidden`).
2. Put its icon and screenshots in `assets/apps/<slug>/`.
3. Create or edit `<slug>/index.md`, `privacy.md` and `support.md`, each with `layout: app` and `app: <slug>` in the front matter.
4. Commit and push. The site redeploys in about a minute.

## Notes

- The URL slugs (`/league-base/`, `/media-base/`, `/home-base/`, `/cooking-base/`) are referenced by store listings. Do not rename them.
- Roster Mania has its own project site at `/Roster-Mania/` (separate repo, under Riot review). Do not change it from here.

## Contact

JHarvey.appdeveloper@gmail.com
