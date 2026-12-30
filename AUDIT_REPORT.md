# PixelMart — Assignment 10 compliance report (2026-12-20)

Source of truth: `Assignment-10_CAT_0006.pdf`. This file is excluded from git (local only) because it describes a security problem.

**Status key**
- **VERIFIED**: tested (server automated tests, a live HTTP check, or git itself).
- **IMPLEMENTED**: code is there, but the flow was not exercised in a browser.
- **MISSING**: not there, or does not meet the requirement.
- **NOT VERIFIED**: could not be checked.

Client statuses reflect `pixelmart-client` commit count 36 plus uncommitted edits, checked in code with a clean `tsc`. The client session reports a passing build. No browser walkthrough was done.

Server tests: 267 passed, 16 failed, 18 skipped. All 16 failures existed before this work, in 7 files: `auth`, `catalog`, `commerce`, `db`, `e2e.audit`, `recommendations`, `reviews.dashboards`. The areas those files cover are only partly verified.

## Critical
1. **The current MongoDB password is public.** Commit `a3bac02` put it in `.env.example`, and the server repository is public. The file has since been cleaned, but the history still has it.
2. **Production is broken.** Keyword search (`/products?q=`) and the AI finder return 500. The production database has no indexes except `_id_`, and the deployed server is older than the code in git.

## Requirements

| # | Requirement | Status | Notes / files |
|---|---|---|---|
| 1 | Public pages (Home, Explore, Details, Become a Seller, About, Contact, Login, Register, Privacy, Terms) | VERIFIED (load) | Each returns 200 on the live site |
| 2 | Profile page | IMPLEMENTED | `app/profile` opens the dashboard profile section |
| 2 | Checkout, Success, Cancelled | IMPLEMENTED | `app/checkout/**`; guests are redirected to login (live) |
| 2 | Payment Failed page | IMPLEMENTED | `app/checkout/failed` |
| 2 | Unauthorized page | IMPLEMENTED | `app/unauthorized` |
| 2 | Not Found | VERIFIED | `app/not-found.tsx`, live 404 |
| 3 | Navbar: Home link | IMPLEMENTED | |
| 3 | Navbar: other items, role dashboard, logout | IMPLEMENTED | |
| 3 | Footer: logo, links, contact, legal, copyright | IMPLEMENTED | `components/layout/Footer.tsx` |
| 3 | Social links / new X logo | IMPLEMENTED | X logo in place; X link is a placeholder (x.com), use your real account |
| 4 | Email/password, Buyer by default, no self-granted roles | VERIFIED | Server tests |
| 4 | Password rule (6+, upper, lower) | Server VERIFIED; client IMPLEMENTED | `lib/password.ts` |
| 4 | Profile photo at registration | IMPLEMENTED | Image link field |
| 4 | Google login | NOT VERIFIED | Code exists; needs a real Google sign-in |
| 4 | Sessions survive reload; role redirects | NOT VERIFIED | `middleware.ts` checks the cookie; needs a logged-in browser test |
| 4 | Server role and ownership checks, blocked users | VERIFIED | `tests/authMiddleware.integration.test.js` |
| 5 | Hero with search and CTA | IMPLEMENTED | `components/home/Hero.tsx` |
| 5 | 6 featured products | Server VERIFIED; live MISSING | Live returns 4 until the new server is deployed |
| 5 | Trending, creators, 4+ reviews | VERIFIED (API) | Live returns 8 reviews |
| 5 | Why section + 2 extra sections | IMPLEMENTED | `app/page.tsx` |
| 5/12 | Framer Motion | IMPLEMENTED | Used in few components; section-entry animation appears in only one |
| 6 | Product details fields | IMPLEMENTED | Seller link and short description added; confirm file type shows |
| 6 | Buy Now, Add to Cart, order summary | IMPLEMENTED | `components/product/PurchaseCard.tsx`, `components/checkout/CheckoutClient.tsx` |
| 6 | Verified-purchase reviews, one each, no self-review | VERIFIED (API) | Some review tests are among the old failures |
| 7 | Dashboard sub-routes | IMPLEMENTED | Real URLs for each section, including `/seller/products/add` |
| 7 | Buyer overview, orders, reviews | API VERIFIED; UI IMPLEMENTED | |
| 7 | Buyer profile Phone and Bio | Server VERIFIED; client IMPLEMENTED | |
| 7 | Seller dashboard, sales, earnings (10/90), reviews | API VERIFIED; UI IMPLEMENTED | |
| 7 | Add Product form: short description | IMPLEMENTED | Confirm file type and size are shown |
| 7 | Seller public profile page | IMPLEMENTED | `app/sellers/[id]` |
| 7 | Admin dashboard, users, sellers, products, orders, payments, reviews | API VERIFIED; UI IMPLEMENTED | |
| 8 | Private upload, purchase, secure download | VERIFIED locally; production NOT VERIFIED | Check R2/S3 variables are set in Vercel |
| 9 | Stripe initiated and verified by backend | VERIFIED with a fake Stripe client; real test payment NOT VERIFIED | |
| 10 | AI recommendations | VERIFIED with a stubbed provider; real AI NOT VERIFIED; live MISSING (500) | Needs `AI_PROVIDER=gemini` and a Gemini key |
| 11.1 | Search, filters, sorting | VERIFIED locally; live search broken | |
| 11.2 | Pagination on 2+ pages | API VERIFIED; UI IMPLEMENTED | Explore and dashboard tables |
| 11.3 | Aggregation and indexes | Code VERIFIED; indexes not applied to production | `docs/DATABASE_INDEXES.md` |
| 11.4 | JWT and role middleware, documented | VERIFIED | `docs/AUTHENTICATION.md` |
| 12 | Loading page | IMPLEMENTED | `app/loading.tsx` |
| 12 | Error page | IMPLEMENTED | `app/error.tsx` |
| 12 | Responsive, consistent UI | NOT VERIFIED | Needs a visual pass at mobile, tablet and desktop |
| 13 | Server README | VERIFIED | Purpose, URLs, features, packages added |
| 13 | Client README | IMPLEMENTED | Live URLs, features, packages; uncommitted |
| 14 | Env variables, `.env` untracked | VERIFIED, except the leaked password | |
| 15 | 20+ client commits | VERIFIED: **36** | Two authors; a few vague messages |
| 15 | 12+ server commits | VERIFIED: **34** | Two authors |
| 16 | Route reload / direct URL | VERIFIED as guest; logged-in NOT VERIFIED | |
| 16 | CORS and production API connection | VERIFIED | Allowed origin correct; client proxy returns 200 |

Optional features (wishlist, comparison, coupons, seller verification, update notices) are not required and were not audited.

## Fixed during this audit (server, uncommitted)
- Featured products top up to the requested count.
- Password rule matches the PDF on both sign-up routes.
- `shortDescription` on products.
- `GET /api/v1/creators/:id` and `GET /api/v1/products?seller=`.
- Buyer `phone` and `bio`.
- Keyword search no longer needs the text index.
- Server README sections.

## Security actions (in this order)
1. Rotate the MongoDB Atlas database user's password, then update `.env` and Vercel.
2. Review Atlas access logs and users for anything unfamiliar. Restrict network access where possible.
3. Because the database was exposed, also rotate `JWT_ACCESS_SECRET` and `BETTER_AUTH_SECRET`.
4. Optionally rewrite git history to remove the password. Rotation is what actually protects you.
5. Demo accounts share a password that is in the public repo, and the live navbar offers buyer and seller demo logins. Make sure the production admin does **not** use it.

## Submission checklist
- [ ] Rotate the password and secrets
- [ ] Replace the placeholder X link in the footer
- [ ] Commit both repositories and push
- [ ] Set Vercel variables: database, auth, Google, Stripe test keys and webhook secret, storage, `AI_PROVIDER`, `AI_API_KEY`, `CLIENT_ORIGIN`
- [ ] Deploy server, then client
- [ ] Run `npm run db:indexes` against production (needs your approval)
- [ ] Live test: register, Google login, reload private routes, search, AI finder, test-card purchase, download
- [ ] Admin email and a strong admin password ready for submission
- [ ] Live link and both repository links
