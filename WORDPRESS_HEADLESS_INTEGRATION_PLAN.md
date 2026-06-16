# Cassvita — WordPress Headless Integration Plan

This document is the step-by-step integration plan to build a WordPress-as-Headless CMS for the Cassvita project.

Target: Use the existing wordpress-cassvita Docker site as the CMS and expose content via WPGraphQL to a React frontend (Next.js recommended).

---

## 1. Overview & Goals
- Keep WordPress as the editorial CMS (existing plugins & editors preserved).
- Expose content via WPGraphQL (read-only for public) with Polylang for EN/FR.
- Frontend: Next.js (SSR/ISR + preview). Optionally use current Vite React app with build-time fetches.
- Implement preview/drafts, media CDN, webhooks for rebuilds, forms handling, and secure GraphQL access.

---

## 2. Prerequisites
- Docker stack running (wordpress, mysql, phpmyadmin) at https://localhost:9000
- WP admin access
- Backups ready (UpdraftPlus recommended)
- Local frontend dev domain/origin (e.g., http://localhost:3000)

---

## 3. Core Plugins to Install
Install and activate these plugins (via WP Admin UI or WP-CLI inside the WP container):

- wp-graphql
- wp-graphql-cors
- wp-graphql-polylang
- polylang
- jwt-authentication-for-wp-rest-api (for preview auth)
- advanced-custom-fields
- wp-graphql-acf
- wp-webhooks (or custom action to call build hooks)
- wp-graphql-yoast (optional if using Yoast)
- wp-offload-media (optional for CDN)

WP-CLI example (inside container):

```bash
wp plugin install wp-graphql --activate
wp plugin install wp-graphql-cors --activate
wp plugin install wp-graphql-polylang --activate
wp plugin install polylang --activate
wp plugin install jwt-authentication-for-wp-rest-api --activate
wp plugin install advanced-custom-fields --activate
wp plugin install wp-graphql-acf --activate
wp plugin install wp-webhooks --activate
```

Add JWT secret in wp-config.php:

```php
define('GRAPHQL_JWT_AUTH_SECRET_KEY','replace_with_a_strong_random_secret');
```

---

## 4. Basic WP Configuration
- Permalinks: Settings → Permalinks → Post name
  - Or WP-CLI: `wp option update permalink_structure '/%postname%/'`
- WPGraphQL: enable GraphiQL IDE and introspection during setup
- WPGraphQL CORS: allow your frontend origin (http://localhost:3000)
- Polylang: configure English and French languages

---

## 5. Content Model (CPTs & ACF Field Groups)
Create these content types and fields (ACF recommended) and expose to GraphQL via WPGraphQL ACF.

Suggested CPTs and fields:

- product (CPT)
  - hero_image (image)
  - short_desc (text)
  - features (repeater: title, description)
  - specs (group: weight, packaging)
  - related_products (relationship)
  - badge (text)

- impact_story (CPT)
  - image, quote, name, location, story

- partner (CPT)
  - logo, name, category, description, website

- homepage (use Options Page / ACF group)
  - hero_video (file)
  - hero_title, hero_subtitle
  - counters (repeater: number, label)
  - featured_products (relationship)
  - logos (gallery)
  - impact_stories (relationship)

Notes:
- Create ACF Field Groups via ACF UI and enable GraphQL names in the field group settings.
- Optionally export ACF JSON for reproducibility.

---

## 6. Media & Assets
- Upload hero video and images to Media Library (Media → Add New) or use WP-CLI:
  - `wp media import /path/to/file.jpg --porcelain`
- Configure Offload Media if you will use S3/Cloudflare R2.
- Ensure image sizes and responsive variants are available. WPGraphQL returns `sourceUrl` for media.

---

## 7. Content Migration Strategy
Two approaches: manual (editor-driven) or scripted (recommended for repeatability).

Manual:
- Editors create pages/products in WP Admin using TEXT_CONTENT_EXTRACTION.md for copy.
- Use Polylang to create FR translations and link them.

Scripted (recommended):
- Create a Node script or WP-CLI tasks to:
  - Upload media
  - Create posts/pages (wp post create or GraphQL mutations)
  - Set ACF fields via REST or WPGraphQL mutations
  - Link translations via Polylang API or WPGraphQL Polylang

WP-CLI minimal example:

```bash
wp post create --post_type=page --post_title="Home" --post_status=draft --post_name=home --post_content="$(cat home.html)"
```

---

## 8. GraphQL Examples
Homepage query (example):

```graphql
query Homepage {
  pageBy(uri: "home") {
    id
    title
    content
    acfHomepageOptions {
      heroVideo { sourceUrl }
      heroTitle
      heroSubtitle
      counters { number label }
      featuredProducts { nodes { id title slug ... } }
    }
  }
}
```

Product list example:

```graphql
query AllProducts {
  products(first: 20) {
    nodes {
      id
      title
      slug
      acfProductFields { shortDesc badge features { title description } heroImage { sourceUrl } }
    }
  }
}
```

Language-aware querying: use WPGraphQL Polylang plugin fields or set header `X-WP-GraphQL-Language` / `X-WP-GraphQL-Lang` where supported.

---

## 9. Preview & Draft Workflow
Goal: Editors click "Preview" in WP and see drafts on the headless frontend.

Steps:
1. Configure JWT auth plugin and set secret in `wp-config.php`.
2. Implement a small WP endpoint or plugin to generate signed preview tokens for a post ID.
3. Frontend (Next.js) exposes `/api/preview` which verifies the token with WPGraphQL JWT or queries WP for the draft using Authorization: Bearer <JWT>.
4. `/api/preview` sets Next.js preview cookies and redirects to the preview URL (Next.js page uses Authorization header for GraphQL requests when in preview mode).

Alternative: use cookie-based auth and REST preview endpoints.

---

## 10. Frontend Integration (Next.js recommended)
Exact steps to scaffold and connect frontend:

1. Create Next.js app:

```bash
npx create-next-app@latest cassvita-frontend --typescript
cd cassvita-frontend
npm install graphql graphql-request swr
```

2. Add environment variable:

```
NEXT_PUBLIC_WP_GRAPHQL=https://localhost:9000/graphql
```

3. Data fetching:
- Use `graphql-request` or `@apollo/client`.
- Use `getStaticProps` with `revalidate` for ISR or `getServerSideProps` for dynamic data.
- For product detail pages, implement `getStaticPaths` + `getStaticProps`.

4. Preview route:
- Create `pages/api/preview.ts` to accept preview token + path, verify token via WPGraphQL JWT, set preview cookies and redirect.

5. Build pages: `/`, `/products`, `/products/[slug]`, `/impact`, `/factories`, `/partners`, `/about`, `/contact`, `/blog`.

6. Use GraphQL queries (examples above) to populate pages.

---

## 11. Webhooks & Rebuilds
- Use WP Webhooks or a simple `save_post` action to POST to your frontend build hook (Vercel/Netlify) on publish/update.
- For Next.js on Vercel, preferred: use On-Demand Revalidation API route and call it from WP with path(s) to revalidate after publish.

Example: WP triggers POST to `https://your-frontend.com/api/revalidate?secret=XYZ` with body `{ path: '/' }`.

---

## 12. Forms & File Uploads
Options:
- Keep WPForms and accept submissions in WP (use WP admin UX), expose submission data via GraphQL or REST if needed.
- Or implement frontend forms that submit to WP REST endpoints with JWT auth for file uploads:
  - Upload file: `POST /wp-json/wp/v2/media` with `Authorization: Bearer <JWT>`
  - Create submission/post with file attachment and ACF data.

Distributor application: prefer authenticated media upload and create a custom post type `distributor_application` to store submissions.

---

## 13. Multilingual (Polylang)
- Configure Polylang languages (EN, FR).
- When creating content programmatically, create base language then add translation and link via Polylang API or WPGraphQL Polylang mutations.
- Frontend: query content by language or use translation fields returned by GraphQL plugin.

---

## 14. Security & Performance
- GraphQL: allow read-only access for anonymous users. Disable public mutations.
- Rate-limit GraphQL endpoint and protect with Cloudflare WAF if available.
- Use CDN (Offload Media) and cache static assets.
- Avoid caching GraphQL responses unless safe; instead use ISR and revalidation.
- Serve via HTTPS in production.

---

## 15. QA Checklist
- [ ] All pages migrated (EN + FR) and draft-verified
- [ ] Assets accessible and served via CDN
- [ ] Preview flow works for editors
- [ ] Forms & uploads tested end-to-end
- [ ] Slugs and redirects verified
- [ ] SEO fields present (Yoast exposed if needed)
- [ ] Performance: Lighthouse checks done
- [ ] Security checks: GraphQL access limited

---

## 16. Minimal Timeline (estimate)
- Day 0: Backups + plugin installs + GraphQL smoke tests
- Day 1: CPTs + ACF modeling + upload media
- Day 2: Content migration (manual or scripted) + Polylang linking
- Day 3: Frontend Next.js skeleton + homepage + product pages + preview
- Day 4: Forms, webhooks, CDN, QA
- Day 5: Final QA & launch

---

## 17. Deliverables I can produce next (pick one)
- WP-CLI & Node import script to migrate pages + translations from TEXT_CONTENT_EXTRACTION.md
- ACF JSON export file for the field groups described
- A Next.js starter repo scaffold (TypeScript) with homepage & product queries + preview route
- GraphQL query collection for all page types

---

## 18. Start commands (first exact steps)
1. Enter WP container (PowerShell host):

```powershell
cd "c:\Users\Bluesky\Desktop\Projects\cassvita\wordpress-cassvita"
docker-compose exec wordpress bash
```

2. Install core plugins via WP-CLI (inside container):

```bash
wp plugin install wp-graphql --activate
wp plugin install wp-graphql-cors --activate
wp plugin install wp-graphql-polylang --activate
wp plugin install polylang --activate
wp plugin install jwt-authentication-for-wp-rest-api --activate
wp plugin install advanced-custom-fields --activate
wp plugin install wp-graphql-acf --activate
wp plugin install wp-webhooks --activate
```

3. Set permalinks:

```bash
wp option update permalink_structure '/%postname%/'
```

4. Verify GraphQL endpoint: open https://localhost:9000/graphql

---

If you want, I will now produce one of the deliverables listed in section 17. Which one do you want first? (I can generate the Next.js starter scaffold with homepage + product queries.)
