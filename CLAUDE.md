# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the Spark Games website - a static HTML site showcasing games and developer tools. The site uses a modular approach with separate content files loaded dynamically via JavaScript.

## THIS SITE IS BEING SHUT DOWN. Its games half already moved.

December 2026: **spark-games.co.uk is being retired.** The parts worth keeping
were moved to the **spark-apps-website** repo (`~/projects/spark-apps-website`,
https://spark-apps.co), under **`/gaming`**:

| Moved from here | Now lives at |
|---|---|
| `products.json` -> Games + Game Dev Tools categories | `lib/data/games.ts` + `app/gaming` |
| `team.json`, `careers.html` | `lib/data/team.ts` + `app/gaming/team`, `app/gaming/careers` |
| The apply modal, `assets/js/form-handler.js`, `api/send-email.js` | `app/gaming/_components/ApplyModal.tsx` + `app/api/gaming/apply` |
| `images/` and `images/Team/` | `public/imgs/gaming/` |

**Do not add anything new to this repo.** New games and Unity/Blender tools go
in the other repo's `lib/data/games.ts`; everything else goes in its
`lib/data/apps.ts`. Edits to the team, the vacancy or the application form made
here reach nobody.

**Still only here**, and lost when the domain goes unless moved too: the SaaS
Apps and Others categories (SusuFun, DailyNuggets, 3DSpriter), the About
section with its Unity WebGL 3D portfolio iframe, and the seasonal Unity Asset
Store affiliate banner.

Before the DNS is dropped, `/`, `/team.html` and `/careers.html` want
redirects to `https://spark-apps.co/gaming`, `/gaming/team` and
`/gaming/careers` so existing shares and search results still resolve. GitHub
Pages cannot 301, so that needs either meta-refresh pages here or the domain
pointed at Vercel.

## Architecture

### Content Structure
- Main entry point: `index.html`
- Product data driven by `products.json` with categories:
  - Games, Game Dev Tools, Chrome Extensions, SaaS Apps, Others
- Static content files:
  - `about-content.html` - About section
  - `team.json` - Team member data
- Shareable app pages in `apps/` folder. `apps/full-house.html` is now only a
  redirect to spark-apps.co, kept so existing shares and search results resolve.
- Content is loaded via `assets/js/load-sections.js`

### Styling
- SASS source files in `assets/sass/`
- Compiled CSS in `assets/css/main.css` and `assets/css/noscript.css`
- No build process configured - CSS appears to be pre-compiled

### Key JavaScript Files
- `assets/js/load-sections.js` - Loads content sections dynamically
- `assets/js/form-handler.js` - Handles contact form (uses Resend API)
- `assets/js/seasonal-banner.js` - Manages seasonal promotional banners
- `assets/js/ad-banner-fade.js` - Banner rotation/animation
- `assets/js/main.js` - Main site functionality

## Deployment

**Vercel**, on push to `main`. The GitHub Pages workflow was deleted and the
`CNAME` file and README DNS table are leftovers from it: the domain resolves
to Vercel now, which is what makes the 301s in `vercel.json` possible at all.
Pages could not have issued a real redirect.

`api/send-email.js` is dead. It was a Resend function and Resend is no longer
used anywhere; the live application form is `/api/gaming/apply` in the other
repo, which sends through Bottled.

## Development Commands

### Local Development
Since this is a static site with no build process:
```bash
# Serve locally with any static server, e.g.:
python -m http.server 8000
# or
npx http-server
```

### Working with SASS
The SASS files are pre-compiled. If you need to modify styles:
- Edit SASS files in `assets/sass/`
- You'll need to compile them to CSS manually (no build script exists)
- Main entry points: `assets/sass/main.scss` and `assets/sass/noscript.scss`

## Important Notes

- Resend API integration with 10MB file upload support and professional email delivery
- The site loads all content sections on page load (no routing)
- Seasonal banners are managed through `assets/js/seasonal-banner.js`
- Images for affiliate banners are in `images/AffiliateBanners/`
- The site supports both light and dark themes
## Secrets: strict rules

Non-negotiable. Added 14 Oct 2026 after a scaffold copied live keys between
projects.

- **Never commit** `.env`, `.env.local`, or any file holding a real secret.
  Verify with `git check-ignore` and `git diff --cached --name-only` before
  committing in any repo that has env files.
- **Never copy env files between projects.** Scaffolds, templates and rsync
  must exclude `.env`, `.env.local`, `.env.*.local`, `.env.vercel`. New
  projects start from `.env.example`.
- **Never print a secret value** in chat, logs, commit messages or tool
  output. Key names and at most the first 6 characters. If one is printed by
  accident, say so immediately and add it to the rotation list.
- **Never `console.log`** a token, key or connection string.
- A **sellable repo ships its history**. Removing a secret from HEAD does not
  remove it from what a buyer receives.
