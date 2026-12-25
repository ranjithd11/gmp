# ACG course preview: GMP awareness

A preview of the "Awareness training on ISO 15378:2017 Current Good Manufacturing Practices (GMP)" e-learning course (SCORM 1.2, English, Hindi, Marathi and Brazilian Portuguese), published with GitHub Pages.

**Address:** https://ranjithd11.github.io/gmp/

- Open it in Chrome or Edge on a laptop, or on a phone held sideways, with the sound on.
- There is no sign-in: outside the company LMS you are a guest. Progress, the language and quiz attempts are saved **only in your own browser**; nothing is sent anywhere, and there is no report.
- This is a review copy, not the production course. The Hindi, Marathi and Portuguese voices are review stand-ins. The production package is uploaded to the company LMS.

## How it is published
The folder `public/` holds the built course. The workflow in `.github/workflows/pages.yml` publishes it to GitHub Pages on every push to `main` (Settings > Pages > Source must be "GitHub Actions").

## Updating
Build the course, run `./refresh-package.sh`, then commit and push. Viewers may need a hard refresh (Ctrl+Shift+R) because Pages caches files for about 10 minutes.
