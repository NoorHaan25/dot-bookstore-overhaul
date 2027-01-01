# Dot Bookstore — Website Overhaul Proposal

## 1. Current Website

Dot Bookstore is currently presented as a simple, single-page bookstore website. The content observed on the homepage includes:

- A promotional banner advertising 20% off all novels.
- A free-delivery offer for orders over EGP 500.
- The headline: “Books for every reader, delivered to your door.”
- A featured book section for *The Map of Quiet Streets*, including a short description and a price of EGP 250.
- An “Order now” call-to-action.
- A footer identifying Dot Bookstore as a Cairo-based bookstore.

### Current limitations observed

- The homepage highlights only one book in the content reviewed.
- The “Order now” link points to `#order`, but clicking it did not produce a visible action or take the user to an order section.
- The reviewed page does not provide visible information about checkout, payment methods, order tracking, or returns.
- The current experience is primarily promotional and does not yet demonstrate a complete online shopping journey.

These observations are based on the page content and interaction tested during this review. Additional pages or functionality should be confirmed before implementation.

## 2. Lighthouse Audit

The homepage was tested using Chrome Lighthouse 13.6.0 on January 1, 2027.

**Test environment**
- Mode: Navigation
- Device: Mobile (emulated Moto G Power)
- Network: Slow 4G throttling
- Page: Local preview using VS Code Live Server (`127.0.0.1:5500`)
- Test type: Initial page load

### Lighthouse scores

| Category | Score |
|---|---:|
| Performance | 100 |
| Accessibility | 100 |
| Best Practices | 100 |
| SEO | 100 |

The scores are excellent. However, Lighthouse also reported additional opportunities and manual checks. A score of 100 does not guarantee that every aspect of the website is perfect.

### Performance metrics

| Metric | Result |
|---|---:|
| First Contentful Paint (FCP) | 1.1 s |
| Largest Contentful Paint (LCP) | 1.1 s |
| Total Blocking Time (TBT) | 0 ms |
| Cumulative Layout Shift (CLS) | 0 |
| Speed Index | 1.1 s |

### Findings, user impact, and recommendations

| Finding | Potential user impact | Recommendation |
|---|---|---|
| Render-blocking CSS request (`style.css`); estimated savings 270 ms | May delay the initial rendering of the page. | Review critical CSS and remove unnecessary styles. Consider optimizing how non-critical styles are loaded. |
| Critical request dependency between `index.html` and `style.css`; maximum critical path latency 435 ms | The browser must fetch and process the stylesheet as part of the critical rendering path. | Keep critical resources small and reduce unnecessary request chains. |
| No text compression applied; document response observed at 165 ms | HTML and other text resources may take longer to transfer, especially as the site grows. | Enable Brotli or Gzip compression on the production server where supported. |
| LCP breakdown: TTFB 170 ms and element render delay 320 ms; the reported LCP element was `h1` | Time spent before the main heading is rendered may delay the visual completion of the page. | Review critical CSS and any scripts or rendering work that could delay the heading. |
| Two long main-thread tasks were reported (102 ms and 55 ms); source was “Unattributable” | Long tasks can affect responsiveness, although the measured TBT was 0 ms. | Profile the page if it gains more JavaScript functionality and split unnecessary long-running work into smaller tasks. |
| Back/forward cache restoration was prevented because of `CacheLimitPrunedOnCriticalMemoryPressure` | Returning to the page using browser Back/Forward may not benefit from the back/forward cache in this test. | Monitor this behavior in real browsing conditions. Lighthouse marked this failure reason as “Not actionable,” so it is not a direct implementation priority. |

### Accessibility and SEO follow-up checks

- Lighthouse gave Accessibility a score of 100, but listed 10 items for manual review. These include keyboard navigation, logical tab order, focus behavior, landmarks, labels, and ARIA roles.
- Lighthouse gave SEO a score of 100, but listed structured data validity as an additional manual check.
- Automated Lighthouse checks cover only part of accessibility and SEO quality. Manual testing is still required.

**Audit note:** The audit was run against a local development preview, not a confirmed production deployment. Performance results may differ on the live hosting environment and should be re-tested after deployment.

## 3. Measurable Goals

The proposed improvements will be evaluated against measurable outcomes:

1. **Working user journeys:** Every visible navigation link and call-to-action should lead to the correct page, section, or action. The “Order now” action must lead to a working order flow or a clearly explained alternative.
2. **Performance:** Maintain a Lighthouse score of at least 90 in each category on the agreed mobile test setup, while aiming to preserve the current strong results.
3. **Core Web Vitals:** Keep LCP at or below 2.5 seconds, CLS at or below 0.1, and INP at or below 200 ms under representative production conditions.
4. **Accessibility:** Complete keyboard-only navigation and manual checks for focus order, labels, landmarks, and contrast.
5. **SEO:** Provide a unique page title, meta description, descriptive headings, meaningful image alternative text, and valid structured data where appropriate.
6. **Shopping usability:** Make it possible for visitors to find a book, understand its price and availability, and complete or clearly initiate an order.

Targets should be verified on the deployed website using repeatable test conditions.

## 4. Proposed Pages & Features

The proposed scope is to evolve the current promotional page into a small, usable online bookstore.

### Core pages

- **Home:** Promotions, featured books, popular categories, and clear calls-to-action.
- **Books / Catalog:** A browsable collection of books with category filters and search.
- **Book Details:** Book cover, title, author, description, price, availability, and an order action.
- **Cart / Order:** A clear summary of selected books and a straightforward order submission flow.
- **Contact / About:** Store information, contact details, delivery information, and customer support details.

### Key features

- Functional navigation and calls-to-action.
- Book search and category filtering.
- Book detail views.
- Cart and order submission.
- Clear delivery and payment information.
- Responsive layout for mobile, tablet, and desktop.
- Accessible forms, buttons, images, and keyboard navigation.

An admin dashboard and online payment integration can be considered later, after the basic customer shopping flow and business requirements are confirmed.

## 5. Tools & Technologies

A full-stack web application is recommended if Dot Bookstore intends to support a real catalog, cart, and order management. A static HTML/CSS site would be suitable only if the goal were limited to displaying information without dynamic shopping functionality.

Proposed stack:

- **Frontend:** React for reusable UI components and page navigation.
- **Styling:** CSS or Tailwind CSS for responsive layouts and consistent styling.
- **Backend:** Node.js and Express.js for API endpoints and order handling.
- **Database:** MySQL or MongoDB, selected after confirming the data and hosting requirements.
- **Version control:** Git and GitHub for source control, branches, pull requests, and code reviews.
- **Testing and quality:** Chrome DevTools Lighthouse, manual responsive checks, and API testing with Postman.

The final database and payment provider should be selected only after the bookstore's requirements, budget, and hosting constraints are known.

## 6. Implementation Plan

### Phase 1 — Audit, structure, and UI improvements

- Confirm the required pages and customer journey with the bookstore.
- Create a responsive page structure and consistent navigation.
- Improve the homepage and featured-book presentation.
- Fix the non-working “Order now” call-to-action.
- Review critical CSS, image sizes, and accessibility basics.

### Phase 2 — Catalog and ordering functionality

- Build the books catalog and book detail views.
- Add search and category filtering.
- Implement cart and order submission.
- Create backend API endpoints and connect the database.
- Validate forms and provide clear success and error messages.

### Phase 3 — Testing, optimization, and deployment

- Test the main user journeys on mobile and desktop.
- Perform keyboard and accessibility checks.
- Re-run Lighthouse and compare results with the initial audit.
- Verify SEO metadata and structured data.
- Deploy the application and test it in the production environment.

## 7. Team Workflow

The team will use Git and GitHub to collaborate safely and keep changes reviewable.

1. Keep `main` as the stable branch.
2. Create a separate branch for each feature or documentation task, using descriptive names such as `feature/book-catalog` or `fix/order-button`.
3. Make small, focused commits with clear messages.
4. Push the branch to GitHub and open a Pull Request (PR) targeting `main`.
5. Ask a teammate to review the changes and leave comments where improvements are needed.
6. Update the branch to address review feedback.
7. Run the agreed checks and confirm that the PR is ready.
8. Merge the approved PR into `main`.

No team member should commit directly to `main` for normal feature work. The PR review process helps catch errors and keeps the project history understandable.

## 8. Risks

| Risk | Possible effect | Mitigation |
|---|---|---|
| Requirements for ordering and payment are not confirmed | Rework or an incomplete checkout experience | Confirm the required customer journey and payment approach before implementation. |
| Product information or book images are incomplete | Catalog content may be inaccurate or inconsistent | Agree on required product fields and validate content before publishing. |
| Scope grows during development | Delays and unfinished features | Prioritize the core catalog and order flow; move optional features to a later phase. |
| Performance changes after adding images and scripts | Slower loading on mobile networks | Optimize images, minimize unnecessary JavaScript, and re-test with Lighthouse. |
| Accessibility issues are missed by automated tools | Some visitors may struggle to use the site | Perform manual keyboard, focus, form-label, and screen-reader checks. |
| Database or hosting constraints | Deployment or reliability problems | Confirm hosting capabilities, backups, and database requirements before choosing the final architecture. |
| Payment or customer data is handled insecurely | Privacy, security, and trust concerns | Use a reputable payment provider if online payments are required, protect customer data, and avoid storing sensitive payment details directly. |

---

# Part A — Client-Focused Decisions

## A1. Static Website or Full-Stack Web App?

A full-stack web application is the recommended direction if the goal is to turn Dot Bookstore into a functional online store. The current page is mainly promotional and its “Order now” link does not perform a visible action. A real catalog, search, cart, and order management require application logic and data storage.

A static website would be simpler and less expensive, and could be appropriate if the client only needs a small informational website. However, it would not provide the same flexibility for managing books and processing orders.

The recommendation is therefore a phased full-stack solution, after confirming the client's business requirements.

## A2. Main Problems and Their Impact

The review identified two types of issues:

- **Functional/usability issue:** The “Order now” link did not produce a visible action when tested. This can prevent visitors from continuing toward a purchase.
- **Technical improvement opportunities:** Lighthouse reported render-blocking CSS, a critical request dependency, missing text compression, an LCP element render delay, and two long main-thread tasks. These are optimization opportunities, even though all four Lighthouse category scores were 100.
- **Manual quality checks:** Accessibility keyboard/focus checks and structured data validity still need manual verification.

The proposed fixes are described in Section 2.

## A3. Top Three Priorities

1. **Fix the ordering journey and non-working call-to-action.** This is the highest priority because visitors need a clear, working way to order a book. A broken or ineffective order action directly affects the bookstore's main business goal.
2. **Build a usable book catalog and book details.** Visitors should be able to discover more than the single featured book, search or filter the catalog, and understand each book's details before ordering.
3. **Complete accessibility and performance follow-up checks.** Preserve the excellent Lighthouse scores while addressing practical opportunities such as CSS loading and text compression, and manually verify keyboard navigation, focus behavior, and form accessibility.

These priorities focus first on the customer journey, then on making the store useful, and finally on quality and optimization.

## Submission Notes

This proposal is a planning document, not an implementation of the new bookstore. The current audit was performed on a local preview. Re-run Lighthouse on the deployed site after implementation and record the new results.
