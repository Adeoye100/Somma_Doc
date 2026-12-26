# Somma Documentation and Legal Reference

Standalone static HTML documentation and legal compliance site for [Somma Study Partner](https://soma-study-partner.vercel.app).

Repository: `https://github.com/Adeoye100/Somma_Doc`

## Included Sections

- `#section-overview`: Platform architecture, data boundaries, and security summary
- `#section-privacy`: Privacy Policy (Clerk auth, browser IndexedDB, client-side proctoring auto-deletion, 3-layer zero-SMS abuse protection, Community Exam Marketplace privacy)
- `#section-terms`: Terms of Service (starter exam allowance, Marketplace public license vs. Private Exams, acceptable use, Nigerian governing law)
- `#section-refund`: Refund Policy and Educational Disclaimer (Somma Wallet via Paystack and Stripe, Solla/Metro/Astro prepaid battery packs, AI accuracy boundaries)
- `#section-cookies`: Cookie and Local Storage Policy (strictly necessary Clerk cookies, exam recovery storage, Vercel Analytics)
- `#section-eula`: End User License Agreement (software license grant, restrictions, intellectual property, limitation of liability)
- `#section-changelog`: Periodic Policy Update Schedule and Changelog

## Periodic Update Checklist

1. Edit `index.html` with the revised clause text and update the effective date in the header badge and policy metadata bar.
2. Add a dated row to the `#section-changelog` table summarizing what changed and why.
3. Verify there are no broken anchors (`#section-privacy`, `#section-terms`, `#section-refund`, `#section-cookies`, `#section-eula`, `#section-changelog`) since the main Somma app deep-links directly to them.
4. Commit and push to `main`; Vercel deploys static HTML automatically with zero build step.

## Deployment

Zero build step required. Point a Vercel project directly at `Adeoye100/Somma_Doc` with Framework Preset set to **Other** and Output Directory left at `.` (project root).
