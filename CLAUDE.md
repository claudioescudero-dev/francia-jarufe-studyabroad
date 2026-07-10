# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

This is a single-page React landing site for Francia Jarufe's study/work-in-Ireland advising business, built from the "react-landing-page-template" (Create React App + react-scripts 5). Content is in Spanish.

## Commands

Package manager is Yarn (yarn.lock is present; package-lock.json also exists but yarn is the one referenced in README).

- `yarn start` — run the dev server (react-scripts start)
- `yarn build` — production build to `build/`
- `yarn test` — run tests via react-scripts test (Jest + React Testing Library); no test files currently exist in the repo
- There is no lint script; ESLint config is just `"extends": "react-app"` inherited from CRA

Deployment is automatic: `.github/workflows/deploy.yml` builds and deploys to GitHub Pages via `tanwanimohit/deploy-react-to-ghpages` on push/PR to `master`.

## Architecture

- **Single page, section-based composition**: `src/App.jsx` renders one page by stacking section components in order: `Navigation`, `Header`, `About`, `Features`, `Gallery`, `Contact`. `Services`, `Testimonials`, and `Team` components still exist under `src/components/` but are currently commented out of `App.jsx`.
- **Content/data separation**: almost all visible copy (headings, paragraphs, gallery items, service descriptions, etc.) lives in `src/data/data.json`, not in JSX. `App.jsx` loads it via `useEffect`/`useState` (`landingPageData`) and passes the relevant slice to each section as a `data` prop (e.g. `<Gallery data={landingPageData.Gallery} />`). When asked to change on-page text or list content, edit `data.json` first — most components just map over `props.data` and render a `"Loading..."` fallback until it's populated.
- **Styling is mixed, not modularized**: legacy Bootstrap-based styling comes from static files in `public/css/` (`bootstrap.css`, `style.css`, `nivo-lightbox/`) loaded globally via `public/index.html`, plus `src/App.css`/`src/index.css`. Newer components (e.g. `gallery.jsx`) instead use Tailwind-style utility class names combined with an inline `<style jsx>{...}` block scoped to that component. Don't assume one styling system applies everywhere — check the individual component.
- **Static assets**: images referenced from `data.json` resolve against `public/img/` (e.g. `img/portfolio/...`, `img/team/...`). The hero background video is imported directly as a JS module in `header.jsx` (`src/components/2386461-hd_1920_1080_24fps.mp4`) rather than referenced from `public/`.
- **Contact form**: `src/components/contact.jsx` uses `emailjs-com` to send the contact form. It currently has placeholder `"YOUR_SERVICE_ID"`, `"YOUR_TEMPLATE_ID"`, `"YOUR_PUBLIC_KEY"` — the form is not wired to a real EmailJS account yet.
- **Smooth scroll**: `App.jsx` instantiates a single `SmoothScroll` instance (from the `smooth-scroll` package) bound to all `a[href*="#"]` anchors, exported as `scroll` — this powers in-page nav links from `navigation.jsx`.
