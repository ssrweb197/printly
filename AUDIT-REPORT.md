# Printly source audit

Date: 1 December 2026
Repository: https://github.com/ssrweb197/printly
Branch reviewed: main
Review type: source-code and content consistency review

## Changes prepared in this PR

- Corrected homepage social title and metadata so the resource count is consistent.
- Updated About and FAQ copy to distinguish the eight downloadable PDF files from the three browser-printable resources.
- Replaced the price sort options with alphabetical sorting because every item displayed in the catalogue is currently free.

## Findings from the source review

### 1. Resource inventory was inconsistent
The homepage displays 11 resources: eight downloadable PDFs in the `downloads/` folder and three browser-printable HTML resources (2027 calendar, Kids Printable Worksheets, and Little Learners Activity Workbook). However, the homepage metadata said 12 in some places and 10 in its Twitter title; About and FAQ said eight total. The revised copy clarifies the two resource types and the total of 11.

### 2. Catalogue sorting did not match the offer
All catalogue cards have `data-price="0"` and are labelled FREE, but the sort selector offered price low-to-high and high-to-low. The current implementation therefore could not meaningfully distinguish items. This PR changes the selector to Name A–Z / Z–A and implements those sort modes.

### 3. Legacy product data remains in app.js
The `products` array contains only four entries with non-zero prices, while the homepage catalogue shows 11 free resources. The current homepage does not expose matching `.preview-btn` controls, so this legacy data does not appear to drive the visible catalogue today. It should be reconciled or removed if the modal preview feature is reintroduced.

### 4. AdSense and consent need a live configuration check
The homepage includes the AdSense loader for publisher `pub-8708174869828941`; `ads.txt` contains a matching DIRECT record. The privacy page describes advertising cookies and says consent choices will be presented where required. This source review did not verify a live consent-management platform, the publisher's AdSense account status, or the live `ads.txt` response. Those require account/live-site checks.

### 5. Technical and content limitations
- The print guide's PDF checker depends on PDF.js from a third-party CDN. Its success therefore depends on that library being reachable; the page provides a fallback message.
- The kids workbook generates its 20 pages in browser-side JavaScript. Its print output should be manually checked in mobile and desktop browsers before relying on it for production print layouts.
- The 2027 calendar generates month grids using JavaScript Date objects. A source read confirms the generation approach, but visual print fidelity was not certified here.
- The repository contains eight downloadable PDFs; PDF content, pagination, accessibility and print output were not fully inspected in this source pass.

## Verification scope

Reviewed repository root inventory, `index.html`, `app.js`, `styles.css` (inventory only), `about.html`, `faq.html`, `privacy.html`, `terms.html`, `contact.html`, `disclaimer.html`, `print-guide.html`, `sitemap.xml`, `robots.txt`, `ads.txt`, and the three browser-printable pages.

This is a source review, not a full browser QA or AdSense approval assessment. Mobile rendering, live download delivery, all PDF page contents, live deployment parity, Search Console indexing and account-level AdSense eligibility remain unverified. No production deployment was made.
