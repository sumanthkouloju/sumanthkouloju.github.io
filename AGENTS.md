# Instructions for AI coding agents (Antigravity, Claude, others)

Read this file before changing anything in this repository.

## What this is

The personal portfolio of Sumanth Kouloju, Digital Marketing & SEO Specialist, Hyderabad.

- Live site: https://sumanthkouloju.github.io/
- Hosting: GitHub Pages, free, deployed from the `main` branch, root folder.
- Every commit to `main` redeploys the live site within about a minute. There is no build step.
- Check the deploy under the repository's Actions tab ("pages build and deployment").

## How the site is built

- The whole site is one file: `index.html`. Styles, schema and content are all inside it.
- No frameworks, no build tools, no external scripts. Keep it that way.
- Design: styled like a Google search results page (search bar, featured result, results list, "People also ask", knowledge panel on the right).
- It supports light and dark mode through CSS variables in `:root` and must stay readable on phones.
- Images, if added, go in an `images/` folder and are referenced with relative paths, with descriptive alt text.

## Facts that must not change

Use these exactly. Do not round, inflate or reword the numbers.

- Headline result: organic traffic grew from ~9,800 to ~323,500 monthly visits at 98thPercentile (Semrush-verified), with 1,100+ keywords in Google's top 3.
- 98thPercentile: Remote, Jul 2023 – Mar 2026. Digital Marketing Intern, then SEO Executive after 4 months, then Digital Marketing Associate.
- Akshaya Patra Foundation: Digital Marketing & SEO Specialist, Hyderabad, May 2026 – Oct 2026.
- Total experience: about 3 years.
- Education: MBA in FinTech & Information Technology, Manipal University Jaipur (Sep 2026); BBA in Marketing, Avinash College of Commerce (Jun 2023).
- Certifications: Gen AI for Business (18-hour workshop), Deloitte Touche Tohmatsu India LLP, Aug 2026; SEO Masterclass with AI SEO: Beginner to Advanced, Coursera, Jul 2026.
- Contact: sumanthkouloju44@gmail.com, https://www.linkedin.com/in/sumanth-kouloju-524b15248/, https://github.com/sumanthkouloju

## Rules when updating

1. When content changes, update every place it appears: the visible text, the JSON-LD schema in `<head>` (Person and FAQPage), the meta description and Open Graph tags.
2. "People also ask" answers on the page must match the FAQPage schema word for word.
3. Keep the canonical URL as https://sumanthkouloju.github.io/ unless a custom domain is added.
4. If a custom domain is connected later (for example sumanthrockley.com), add a `CNAME` file and update the canonical, og:url and schema URLs to match.
5. Never add phone numbers, home address, ID numbers or other private details. This repository is public.
6. After committing, open the live site and confirm the change shows.
7. Keep this file up to date whenever the setup changes.
