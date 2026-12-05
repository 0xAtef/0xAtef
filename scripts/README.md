# README maintenance

Edit `README.md` directly. The text, tool badges (shields.io), certificates and links are plain Markdown. The only
images in `assets/` are the contribution skyline, in dark and light, wide and mobile.

## Refresh the skyline

With Node.js 18 or newer:

```sh
node scripts/profile.mjs
```

This reads the public GitHub contribution calendar and updates five files: `assets/contributions.json` and
`assets/contribution-skyline-{dark,light}.svg`, `assets/contribution-skyline-mobile-{dark,light}.svg`. The local
command needs no token or packages. The skyline shows the snapshot date.

The workflow in `.github/workflows/update-skyline.yml` runs every Monday at 04:23 UTC. It checks the script, fetches
fresh data, and commits only those five files when they change. You can also run it from **Actions → Update
contribution skyline → Run workflow**. It uses the built-in `GITHUB_TOKEN` with `contents: write`; no custom secret is
needed.

To regenerate the images from the saved data without fetching GitHub:

```sh
node scripts/profile.mjs --offline
```

The snapshot covers 365 days ending on the refresh date. Counts come from GitHub's calendar labels. An incomplete
calendar causes the refresh to stop before writing files.
