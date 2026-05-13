# Terrave Consulting Landing Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a minimal consulting-only landing page for `terrave.com.au` using the approved Terrave copy and CTA.

**Architecture:** Create one focused landing page with a hero, support line, CTA, three proof points, and short Andy bio. Keep the implementation host-agnostic until the hosting surface is confirmed; then adapt to either Shopify theme files or a static HTML/CSS page.

**Tech Stack:** Shopify Liquid/CSS if implemented in Shopify; otherwise static HTML/CSS hosted behind `terrave.com.au`.

---

## File Structure

If implementing in Shopify:

- Modify or create a Terrave-specific page template in the Shopify theme.
- Add a scoped CSS asset for the Terrave page if the current theme does not already have a suitable page-specific stylesheet.
- Do not alter the Australian Satellite Art storefront page unless the domain routing requires a separate page entry.

If implementing as static hosting:

- Create `site/index.html` as a deployable static page.
- Create `site/styles.css` for scoped presentation.
- Keep all assets local or avoid image assets for v1.

## Task 1: Confirm Hosting Surface

**Files:**
- Read: Shopify theme files if available.
- Create: no files.
- Modify: no files.

- [ ] **Step 1: Confirm where `terrave.com.au` should be hosted**

Ask Andy to choose one:

```text
Where should terrave.com.au live?
A. Shopify, as a separate minimal page/domain in the existing store
B. Static one-page site, then point terrave.com.au to it
C. Temporary GoDaddy/Google holding page using the approved copy
```

- [ ] **Step 2: Inspect the selected host**

If Shopify:

```bash
find /Users/andy/eo_art -maxdepth 4 -type f \( -name '*.liquid' -o -name '*.css' -o -name '*.json' \) | sed -n '1,160p'
```

Expected: list of theme files, including sections/templates/assets.

If static:

```bash
mkdir -p site
```

Expected: directory exists.

## Task 2: Implement The Page

**Files for static implementation:**
- Create: `site/index.html`
- Create: `site/styles.css`

**Files for Shopify implementation:**
- Create or modify: exact Shopify theme template/section after inspection.
- Create or modify: exact Shopify CSS asset after inspection.

- [ ] **Step 1: Add page content**

Use this exact copy:

```text
Terrave

Earth observation for practical decisions

Terrave uses earth observation data and geospatial intelligence to map and monitor crops, vegetation, land use, and environmental change.

Practical advice on data, validation, modelling risk, and delivery pathways for agriculture and environmental monitoring projects.

Email Andy about a project

20+ years applied experience
Remote sensing, geospatial machine learning, and operational spatial workflows.

Agriculture and environment
Crop, land-use, vegetation, and environmental monitoring project experience.

Independent technical advice
Data suitability, validation, model risk, and delivery pathways before major spend.

Led by Dr Andy Clark, a remote sensing and geospatial machine-learning specialist with applied experience across agriculture, environmental monitoring, land-use mapping, and validation-heavy spatial products.
```

- [ ] **Step 2: Add CTA link**

CTA target:

```html
mailto:andy@terrave.com.au
```

- [ ] **Step 3: Style page**

Style requirements:

```text
Background: dark charcoal / near black
Primary text: off-white
Accent: muted green
Layout: single page, minimal, professional
No prices
No Australian Satellite Art link
No decorative blobs
No generic clipart
```

## Task 3: Verify Locally

**Files:**
- Read: implemented page.
- Modify: implemented page/CSS only if verification finds issues.

- [ ] **Step 1: Open local preview**

For static implementation:

```bash
open site/index.html
```

For Shopify implementation, use the Shopify theme preview URL or local theme preview command already used in the EO art workflow.

- [ ] **Step 2: Check desktop and mobile**

Verify:

```text
Hero text fits without overlap.
CTA is visible.
Email link opens to andy@terrave.com.au.
Proof points are readable.
No Australian Satellite Art link appears.
No prices appear.
```

## Task 4: Deploy Or Connect Domain

**Files:**
- Modify DNS/hosting only after Andy confirms the host.

- [ ] **Step 1: Connect `terrave.com.au`**

If Shopify:

```text
Shopify admin -> Settings -> Domains -> Connect existing domain -> terrave.com.au
```

If static:

```text
Point terrave.com.au to the selected static host using that host's DNS instructions.
```

- [ ] **Step 2: Verify public URL**

Check:

```text
https://terrave.com.au
https://www.terrave.com.au
```

Expected: the minimal Terrave consulting page loads over HTTPS.

## Self-Review

- Spec coverage: plan covers minimal consulting-only page, approved copy, CTA, proof points, bio, and hosting decision.
- Placeholder scan: no TBD/TODO placeholders are present.
- Scope check: this is one page only; no storefront, booking flow, pricing, or Australian Satellite Art cross-link is included.
