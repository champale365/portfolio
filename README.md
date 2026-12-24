# davidvshih.com

Static portfolio site, served by GitHub Pages from the root of `main`. No build step.

## Layout

- `index.html`: the whole site. Copy, styles and the starlings are all in here. Edit it directly.
- `media/`: every picture, film and font the site uses. `share.jpg` is the preview shown when the link is shared.
- Folders such as `jeep/` and `sony-alpha-camera/`: redirects from old addresses.
- `archive/2026-gold/`: source of the previous site. `img/` holds its images.

## Go back to the previous site

The previous site is saved on the `gold-site` branch.

    git checkout main
    git checkout gold-site -- .
    git commit -m "Restore the gold site"
    git push
