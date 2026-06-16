# Cassvita — WordPress Headless Integration Tasks

This document breaks down the `WORDPRESS_HEADLESS_INTEGRATION_PLAN.md` into discrete, trackable tasks. Use this as your project task tracker; update the "Status" and "Owner" columns as you progress.

Format: ID | Task | Description | Status | Owner | Est (hrs) | Dependencies

---

## Phase 0 — Prep & Backup

0.1 | Backup WP files & DB | Export database and copy `wp-content`; store backup offsite | Not Started | | 0.5 | None
0.2 | Verify Docker stack | Ensure wordpress, mysql, phpmyadmin containers running at https://localhost:9000 | Not Started | | 0.25 | 0.1
0.3 | Create project branch | Create a git branch `headless-integration` for changes | Not Started | | 0.25 | None
0.4 | Initialize Git & remote | Initialize repo (if not already), add remote, create branch `headless-integration`, commit initial docs | Not Started | | 0.5 | 0.3

---

## Phase 1 — Core Plugins & Basic Config

1.1 | Install core plugins (WP-CLI) | Install & activate WPGraphQL, WPGraphQL CORS, WPGraphQL Polylang, Polylang, JWT auth, ACF, WPGraphQL ACF, WP Webhooks | Not Started | | 1.0 | 0.2, 0.1
1.2 | Set PERMALINKS | Set permalinks to `/%postname%/` (WP-CLI or Admin) | Not Started | | 0.1 | 1.1
1.3 | Add JWT secret | Add `GRAPHQL_JWT_AUTH_SECRET_KEY` to `wp-config.php` | Not Started | | 0.25 | 1.1
1.4 | Configure WPGraphQL CORS | Allow frontend origin `http://localhost:3000` or deployed domain | Not Started | | 0.25 | 1.1
1.5 | Configure Polylang | Add EN + FR languages and basic settings | Not Started | | 0.5 | 1.1
1.6 | Commit & push Phase 1 changes | Commit plugin installs, config changes, and push to `headless-integration` branch | Not Started | | 0.25 | 1.1-1.5

---

## Phase 2 — Content Model (CPTs & ACF)

2.1 | Define CPT requirements | Finalize product, impact_story, partner, distributor_application, etc. | Not Started | | 0.5 | 1.5
2.2 | Create CPTs | Register CPTs (via plugin or theme functions) | Not Started | | 0.75 | 2.1
2.3 | Create ACF field groups | Build ACF field groups for Products, Homepage Options, Distributor form, Partners, Impact Stories | Not Started | | 2.0 | 2.2
2.4 | Configure ACF GraphQL names | Enable GraphQL names for ACF groups and fields | Not Started | | 0.25 | 2.3
2.5 | Export ACF JSON (optional) | Export ACF JSON for reproducibility and repo storage | Not Started | | 0.25 | 2.3
2.6 | Commit & push Phase 2 changes | Commit CPT registrations, ACF JSON, and push to `headless-integration` branch | Not Started | | 0.25 | 2.2-2.5

---

## Phase 3 — Media & Assets

3.1 | Inventory assets | Verify media list from `MEDIA_ASSETS_INVENTORY.csv` and map to posts/pages | Not Started | | 0.5 | 0.2
3.2 | Upload media to WP | Upload hero video + images to Media Library (manual or WP-CLI) | Not Started | | 1.5 | 3.1
3.3 | Configure Offload Media / CDN (optional) | Configure S3/Cloudflare R2 offload or Cloudflare delivery | Not Started | | 1.5 | 3.2
3.4 | Commit & push Phase 3 changes | Commit added media metadata, scripts, and documentation to git | Not Started | | 0.25 | 3.2-3.3

---

## Phase 4 — Content Migration

4.1 | Prepare migration data | Convert `TEXT_CONTENT_EXTRACTION.md` into structured JSON/CSV for scripting | Not Started | | 1.5 | 2.3, 3.1
4.2 | Manual migration (editors) | Editors create pages/products in WP Admin (EN then FR) | Not Started | | 8.0 | 4.1, 3.2
4.3 | Scripted migration (developer) | Create Node/WP-CLI script to import pages, set ACF fields, upload media, link translations | Not Started | | 6.0 | 4.1, 3.2
4.4 | Test migrated content | Verify page content, images, slugs, and translations | Not Started | | 2.0 | 4.2 or 4.3
4.5 | Commit & push Phase 4 changes | Commit migration scripts and migrated content notes to git | Not Started | | 0.25 | 4.2-4.4

---

## Phase 5 — GraphQL & Testing

5.1 | Verify GraphQL schema | Confirm CPTs and ACF fields exposed via GraphQL (`/graphql`) | Not Started | | 0.5 | 1.1, 2.4
5.2 | Create GraphQL query collection | Collect queries for homepage, products, product detail, impact, partners, blog | Not Started | | 1.0 | 5.1
5.3 | Test queries in GraphiQL | Run and validate queries/variables for EN and FR | Not Started | | 1.0 | 5.2
5.4 | Commit & push Phase 5 changes | Commit query collection and test notes to git | Not Started | | 0.25 | 5.2-5.3

---

## Phase 6 — Preview & Drafts

6.1 | Configure JWT plugin & secret | Ensure JWT configured and working for preview auth | Not Started | | 0.5 | 1.3
6.2 | Implement preview token generator (WP) | Simple WP plugin or endpoint to sign preview tokens for posts | Not Started | | 1.5 | 6.1
6.3 | Frontend preview endpoint | Implement `/api/preview` in Next.js to accept token, set preview cookies, redirect | Not Started | | 2.0 | 6.2, 10.1
6.4 | Test preview flow | Create drafts and verify preview shows draft content on frontend | Not Started | | 1.0 | 6.3
6.5 | Commit & push Phase 6 changes | Commit preview plugin and frontend preview endpoint code to git | Not Started | | 0.25 | 6.2-6.4

---

## Phase 7 — Frontend (Next.js) Integration

7.1 | Scaffold Next.js project | `npx create-next-app cassvita-frontend --typescript` and install deps | Not Started | | 0.5 | None
7.2 | Create data layer | GraphQL client (graphql-request or Apollo) and helper to call WPGraphQL | Not Started | | 1.0 | 7.1
7.3 | Implement homepage page | Build homepage using GraphQL query and layout components | Not Started | | 4.0 | 5.2, 3.2
7.4 | Implement product list & detail | Build `/products` and `/products/[slug]` with getStaticPaths/Props | Not Started | | 6.0 | 5.2, 3.2
7.5 | Implement language switcher | Wire Polylang translations into frontend router | Not Started | | 1.5 | 5.1, 7.4
7.6 | Implement preview support | Integrate preview API route and preview-mode fetching | Not Started | | 1.5 | 6.3, 7.3
7.7 | Setup environment variables | NEXT_PUBLIC_WP_GRAPHQL=https://localhost:9000/graphql | Not Started | | 0.25 | 7.1
7.8 | Commit & push Phase 7 changes | Commit frontend scaffold and implemented pages to git | Not Started | | 0.25 | 7.1-7.6

---

## Phase 8 — Webhooks, Rebuilds & Revalidation

8.1 | Configure WP webhook | Use WP Webhooks or `save_post` to POST to frontend revalidate/build hooks | Not Started | | 0.75 | 1.1
8.2 | Implement Next.js revalidate endpoint | `/api/revalidate` that accepts secret + path and calls `res.revalidate(path)` | Not Started | | 1.0 | 7.3
8.3 | Test WP → Frontend webhook flow | Publish a page and verify revalidation or rebuild triggered | Not Started | | 1.0 | 8.1, 8.2
8.4 | Commit & push Phase 8 changes | Commit webhook config and revalidate endpoint code to git | Not Started | | 0.25 | 8.1-8.3

---

## Phase 9 — Forms & Submissions

9.1 | Decide form flow | Choose between WPForms (server-side) or headless submission to WP REST API | Not Started | | 0.5 | None
9.2 | Implement distributor form endpoint | If headless: create REST endpoint to accept file uploads & create `distributor_application` posts | Not Started | | 2.5 | 9.1, 1.1
9.3 | Integrate frontend forms | Build forms in Next.js that submit to chosen endpoint (with JWT if required) | Not Started | | 2.5 | 9.2
9.4 | Test form submissions | Submit test files, confirm email notifications and stored data | Not Started | | 1.0 | 9.3
9.5 | Commit & push Phase 9 changes | Commit form endpoint and frontend form code to git | Not Started | | 0.25 | 9.2-9.4

---

## Phase 10 — Multilingual Finalization

10.1 | Verify Polylang links | Ensure translations are linked and slugs mirror EN/FR | Not Started | | 1.0 | 4.4, 5.1
10.2 | Test language-aware queries | Query GraphQL for both languages and confirm data | Not Started | | 1.0 | 5.3, 10.1
10.3 | Update frontend i18n | Ensure button text, metadata, and UI strings support EN/FR | Not Started | | 1.5 | 7.3, 7.5
10.4 | Commit & push Phase 10 changes | Commit multilingual fixes and translations to git | Not Started | | 0.25 | 10.1-10.3

---

## Phase 11 — Security, Performance & CDN

11.1 | Configure GraphQL access | Ensure read-only for anonymous users; restrict mutations | Not Started | | 0.5 | 1.1
11.2 | Configure CDN / Offload Media | Setup Offload Media or Cloudflare R2 + CDN configuration | Not Started | | 1.5 | 3.3
11.3 | Configure caching & WAF | Set caching rules and Cloudflare WAF or equivalent | Not Started | | 1.0 | 11.2
11.4 | Lighthouse performance checks | Run Lighthouse on homepage & product page, record scores | Not Started | | 1.5 | 7.3, 7.4
11.5 | Commit & push Phase 11 changes | Commit security and performance configs to git | Not Started | | 0.25 | 11.1-11.4

---

## Phase 12 — QA & Launch

12.1 | Full content QA | Verify all pages EN/FR, slugs, images, CTAs, and forms | Not Started | | 4.0 | All previous
12.2 | Staging release | Deploy frontend to staging and test end-to-end | Not Started | | 1.5 | 12.1
12.3 | Production launch | Point DNS, enable SSL, monitor traffic & errors | Not Started | | 1.0 | 12.2
12.4 | Post-launch monitoring | Check analytics, error logs, and user reports for 72 hrs | Not Started | | 2.0 | 12.3
12.5 | Commit & push Phase 12 changes | Tag release and push final production changes to git | Not Started | | 0.5 | 12.1-12.4

---

## Quick Progress Legend
- Not Started
- In Progress
- Blocked
- Done

---

## How to use
- Update the `Status` column as you progress and set `Owner` for each task.
- Use the `Est (hrs)` to plan sprints. Adjust estimates as needed.
- For scripted imports, commit scripts into a `tools/migration` folder and reference them in task notes.

---

End of tasks document.
