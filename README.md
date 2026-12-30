# Haynie's Corner Arts District

The website for **Haynie's Corner Arts District** in Evansville, Indiana: a downtown neighborhood of restaurants, shops, galleries and year-round events. Visitors can find businesses and events, and people can sign up to volunteer, sponsor or get in touch.

**Live site: [hayniescorner.com](https://hayniescorner.com)**

![Home page with the Haynie's Corner logo over a crowd at the Alhambra Theatre](docs/screenshots/home.jpg)

## Contents

- [Screenshots](#screenshots)
- [Pages](#pages)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [Editing content](#editing-content)
- [Event scripts](#event-scripts)
- [Project structure](#project-structure)
- [API routes](#api-routes)
- [Scripts](#scripts)
- [Deployment](#deployment)

## Screenshots

| Businesses | Yearly events |
| --- | --- |
| ![Business listing with photos](docs/screenshots/businesses.jpg) | ![Events in the Corner section](docs/screenshots/events.jpg) |

| Arts | About |
| --- | --- |
| ![Arts page](docs/screenshots/arts.jpg) | ![About page with neighborhood history](docs/screenshots/about.jpg) |

<img src="docs/screenshots/mobile.jpg" alt="Home page on a phone" width="260">

## Pages

| Page | What it is for |
| --- | --- |
| `/` | Welcome, yearly events and business categories |
| `/arts` | Support for artists, vendors and performers |
| `/businesses` | Businesses grouped by type, such as food and drink, shopping and services |
| `/events` | Upcoming events |
| `/about` | History of the neighborhood and of George Haynie |
| `/hcada` | The Haynie's Corner Arts District Association |
| `/volunteer` | Volunteer sign-up form |
| `/sponsorship` | Sponsorship form |
| `/contact` | Contact details and form |
| `/ff-map` | The First Friday map PDF |
| `/studio` | Sanity Studio, where editors change the content |

## Features

- **Editor-friendly:** the main pages are edited in Sanity Studio, built into the site at `/studio`.
- **A color for each section**, with angled panels and artwork drawn as SVG.
- **Contact, volunteer and sponsorship forms** sent through Gmail.
- **Error alerts:** if a form fails, the site can email the developer.
- **On-demand refresh:** a protected address updates one page without a full rebuild.
- **Works on phones, tablets and computers.**

## Tech stack

- [Next.js 16](https://nextjs.org/) (App Router), [React 19](https://react.dev/) and [TypeScript](https://www.typescriptlang.org/)
- [Sanity 6](https://www.sanity.io/) for content
- [Tailwind CSS 4](https://tailwindcss.com/), Sass and styled-components
- Google Maps
- Nodemailer with Gmail sign-in (OAuth 2) for email

## Getting started

You need Node.js 24.19.0 (the version in `.nvmrc`) and access to the Sanity project.

```bash
git clone https://github.com/scwambach/hayniescorner.git
cd hayniescorner
nvm use
npm install
```

Make a `.env.local` file with the settings below, then run:

```bash
npm run dev
```

- Website: <http://localhost:3000>
- Sanity Studio: <http://localhost:3000/studio>

## Environment variables

Never commit real values.

| Name | Used for |
| --- | --- |
| `NEXT_PUBLIC_SANITY_PROJECT_ID`, `NEXT_PUBLIC_SANITY_DATASET` | Sanity project and dataset for the Studio |
| `NEXT_PUBLIC_SANITY_API_VERSION` | Sanity API version (optional) |
| `SANITY_ID`, `SANITY_DATASET` | The same project and dataset, read by the website |
| `SANITY_API_READ_TOKEN` | Reading content for live preview |
| `SITE_URL` | The site's own address |
| `GOOGLE_MAP_API_KEY` | Google Maps |
| `GMAIL_CLIENT_ID`, `GMAIL_CLIENT_SECRET`, `GMAIL_REDIRECT_URI`, `GMAIL_REFRESH_TOKEN` | Sending email from the forms |
| `VALIDATION_TOKEN` | Secret for the page refresh address |
| `SANITY_WRITE_TOKEN` or `SANITY_TOKEN` | Only for the event scripts |

## Editing content

Sign in at `/studio`. Content is sorted into:

- **Pages:** the words and pictures on each page
- **Businesses:** listings and their types
- **Events:** one entry per event
- **Resources:** people, features, icon items, heading blocks and the SVG library
- **Global Settings:** site settings, navigation and social links

## Event scripts

The `scripts` folder has helpers for adding many events to Sanity at once. These change **live content**, so check the dataset first.

| File | What it does |
| --- | --- |
| `createEventInteractive.ts` | Asks questions, shows a preview, then adds one event |
| `createEvents.ts` | Adds a list of events written in the file |
| `create2026Events.ts` / `check2026Events.ts` | Add / check the 2026 calendar |
| `removeDuplicateEvents.ts` | Finds and removes repeated events |
| `checkToken.js` | Checks that your token works |

```bash
export SANITY_WRITE_TOKEN="your-token"
npx ts-node scripts/createEventInteractive.ts
```

More detail is in [scripts/README.md](scripts/README.md).

## Project structure

```
app/
├── (site)/         # Public pages
├── (studio)/       # Sanity Studio
└── api/            # Email, error alert and refresh routes
components/
├── blocks/         # Page sections
├── global/         # Header, footer, background
├── modules/        # Buttons, inputs, images, map, video
└── svg/            # Logos and shapes
queries/            # Sanity queries, one per page
sanity/             # Studio setup and content types
scripts/            # Event helpers
styles/             # Sass and Tailwind styles
utils/              # Helpers
```

## API routes

| Route | Method | What it does |
| --- | --- | --- |
| `/api/mailer` | POST | Sends a form by email |
| `/api/errorAlert` | POST | Tells the developer that a form failed |
| `/api/revalidate?secret=…&path=/events` | GET or POST | Refreshes one page; needs `VALIDATION_TOKEN` |

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Run the site while working |
| `npm run build` / `npm start` | Build for production / run that build |
| `npm run lint` | ESLint |

This project has no automated tests yet, so run `npm run lint` and `npm run build` before you push.

## Deployment

The live site runs on Vercel at [hayniescorner.com](https://hayniescorner.com). Set the environment variables there as well.

## Credits

Site design by [Sprout Design](https://www.sproutyourdesign.com). Built by [Scott Wambach](https://github.com/scwambach).

Related site: [Front Porch Fest](https://frontporchfestevv.com).
