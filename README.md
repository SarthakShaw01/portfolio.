# Sarthak Shaw portfolio

Static, mobile-first portfolio with independent page URLs. Built with plain HTML, CSS and JavaScript; no build step or third-party JavaScript dependencies are required.

## Pages

- `/` — Home
- `/about` — About
- `/skills` — Skills and category filters
- `/projects` — Project cards, filters and detail dialogs
- `/blog` — Draft writing topics; no posts are represented as published
- `/experience` — Education and independent learning activity
- `/martial-arts` — Shotokan practice and personal journey
- `/contact` — Contact details and email form

## Run locally

Serve the workspace root with a static server, for example `python -m http.server 8000`, then open `http://localhost:8000`. Python is optional; any static server works.

## Update content

- Update biography and education in `about/index.html` and `experience/index.html`.
- Edit technologies and self-reported learning statuses in `skills/index.html`.
- Update project cards in `projects/index.html` and their dialog copy in `app.js`. Add only verified features and actual repository/demo links.
- Update the martial arts page in `martial-arts/index.html`; the current page only states Shotokan since 2011 and Black Belt.
- Contact details are in `contact/index.html`. The form posts through FormSubmit to the configured Gmail address. Confirm the activation email after the first real submission before expecting delivery.
- Add a supplied profile image or project screenshots when available. No portrait or screenshot assets were supplied in this update.
- Add a real CV file and link only when supplied.

## Deployment

Push the folder to GitHub and import it into Vercel as a static site. Root-relative assets and folder-index routes work from the domain root. No environment variables are currently required.

## Interactions

- Mobile hamburger menu on every page.
- Skill and project category filters.
- Project detail dialogs.
- Contact field validation and FormSubmit email delivery.
- Pointer-responsive CSS globe and reduced-motion support.
- Dynamic footer year.

## Content notes

No unsupported job history, grades, experience metrics, competition credentials, social handles, published articles or completed project claims are included. Project cards identify concepts and experiments as such. The visual reference screenshots were used for styling direction, not placed as portfolio content.

