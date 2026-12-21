# Mohamed Adly

Senior frontend engineer in Cairo, working remotely with teams in Saudi Arabia and Europe since 2023. I work in Vue 3, Nuxt and TypeScript, mostly on multi-tenant SaaS products in Arabic (RTL) and English.

Most of my code lives in private company repositories, so this page describes the work.

## Current work at Rasekh

### Mdarek, a multi-tenant e-learning platform

I own the frontend: a pnpm monorepo with five Nuxt 4 apps (sign-in, tenant dashboard, platform admin, a student storefront served on each customer's own domain, and a landing page) and a Vue site builder.

- Upgraded the apps to Nuxt 4, Vuetify 4, TypeScript 6 and Node 24, and checked every dashboard page with Playwright screenshot comparison.
- Built the CI pipeline in GitHub Actions. Checks run only for the apps a pull request changes, and type and lint error counts can go down but never up.
- Replaced a sign-in flow that passed the token in the URL with a server-side POST handoff, added a nonce-based Content Security Policy, and made page permissions deny by default.
- Cut first-load weight by stopping the prefetch of about 100 route files and loading 35 form drawers only when they are first opened.
- Shipped courses, exams, certificates, invoices and checkout, with MyFatoorah and Tamara payments.

### A business operations platform

A Nuxt 3 monorepo for real estate, logistics, fleet, HR and finance. The tenant dashboard has close to 300 pages, and I wrote about two thirds of the commits.

- A PDF builder that produces Arabic RTL documents in the browser.
- Mapbox maps, resumable file uploads in 512 KB chunks, and Hijri date pickers.
- Every API call goes through Nuxt server routes, so the backend address and tokens stay on the server.

## Before that

- Front-end team leader at Hectar (Riyadh), 2023 to 2024.
- Senior front-end developer at OrderKing (Austria), 2024 to 2025.
- Front-end developer at EgyProtech (Cairo), 2016 to 2023.

## Tools

Vue 3, Nuxt 3 and 4, TypeScript, Pinia, Vuetify, vee-validate, Zod, SCSS, Playwright, GitHub Actions, pnpm workspaces, Node.js.

## Learning now

Laravel and SQL, on a 12-week plan, so I can take a feature from the database to the screen.

## Contact

[LinkedIn](https://linkedin.com/in/mohamed-adly)
