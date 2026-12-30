# World of NLP Events

- **Live site:** https://events.world-of-nlp.org/
- **Built for:** Landsiedel NLP Training
- **Role:** Solo
- **Stack / Platform:** Brilliant Directories
- **Status:** Live

*Full source code is omitted because this site runs on a hosted Brilliant Directories instance with production configuration and member data.*


## Screenshots

Main landing page with the event search card for keyword, city/ZIP, date, and category:

![World of NLP Events landing page with header navigation and event search form](screenshots/01-home.png)

Public event listing page (`/events/nlp-trainer-ausbildung-94`) showing venue, pricing, dates, banner, trainer sidebar, and share links:

![Public event detail page for NLP Trainer Ausbildung on World of NLP Events](screenshots/02-listing.png)

Upcoming events directory (`/events`) with the filter box and featured event card:

![Upcoming events directory listing with search filter card and featured seminar](screenshots/03-extra.png)

## What was the main goal?

`events.world-of-nlp.org` is a German-language directory for NLP seminars, trainings, and trainers. Visitors can search upcoming events by keyword, location, date, or category (for example `/events?category[]=NLP-Trainer`), browse trainer profiles, and contact trainers directly from an event listing.

## What I actually worked on

I handled this subdomain solo.

## Tools used and why

The site runs on Brilliant Directories, which provides built-in member profiles, event listings, search/filtering, location lookup, and hosted asset delivery (`optimizecdn.com`).

