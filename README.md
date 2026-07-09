# Eduvate Landing Page V1.0A — Static HTML Deploy Ready

This package is the simple static HTML version of the Eduvate Classroom Apps landing page.

## What is included

```text
index.html
assets/
  logos/
  screenshots/
docs/
```

No Next.js, npm, build command, or GitHub folder structure setup is required.

## How to preview

Open `index.html` directly in your browser.

If your browser blocks local images for any reason, upload the full folder to Netlify Drop or another static host and preview it there.

## How to deploy with Netlify Drop

1. Go to Netlify Drop.
2. Drag the entire `eduvate-landing-page-static-html` folder into the upload area.
3. Netlify will publish the site and give you a live URL.
4. Rename the site in Netlify settings if desired.

## How to deploy with GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html`, `assets/`, `docs/`, and `README.md`.
3. Go to repository Settings → Pages.
4. Choose deployment from the main branch root.
5. Save and wait for GitHub Pages to publish.

## How to update links

Open `index.html` and search for:

```text
teacherspayteachers.com
forms.gle
eduvateclassroomapps@gmail.com
```

Replace links as needed.

## How to update screenshots

Replace image files inside:

```text
assets/screenshots/
```

Keep the same filenames to avoid editing `index.html`.

## Current live links

- TPT Store: https://www.teacherspayteachers.com/store/eduvate-classroom-apps
- Update List: https://forms.gle/yZCrAmU6JjY2CxzQ9
- Contact: eduvateclassroomapps@gmail.com

## Why this version exists

The Next.js version is better for a larger future site, but this static HTML version is easier to deploy right now. It preserves the premium Eduvate App Lab visual style while removing the need for npm, Vercel build settings, or nested GitHub folder uploads.
