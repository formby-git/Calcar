---
name: calcar-changelog
description: Project context, design preferences, and change history for Calcar. Read at the start of a task involving code changes; append to Change History when done.
allowed-tools:
  - read
  - edit
  - grep
  - glob
triggers:
  - user
  - model
---

# Calcar Project Notes

> 1. Read this at the START of any task involving code changes.
> 2. Follow the design preferences below and the `/calcar-best-practices` skill.
> 3. Update the "Change History" section AFTER completing any significant changes.
> 4. Record deferred features via the `/calcar-future-work` skill.

---

## Project Overview
A Total Cost of Ownership (TCO) calculator for cars in the UK. Users enter a registration number to get vehicle details and cost projections.

**Tech Stack:** Astro, Tailwind CSS v4, TypeScript

---

## Design Preferences

### Visual Style
- **Color scheme:** Slate grays with blue accents (existing Tailwind palette)
- **Layout:** Clean, professional, minimal. Prefer seamless "receipt" flows between related components (e.g., VehicleCard + TCO).
- **Borders:** "Subtler" style. Use standard `border` (1px) for containers and internal dividers. Avoid `border-2` as it often feels too heavy.
- **Interactions:** Remove unnecessary hover states; only keep hover effects for important buttons and editable input fields.
- **Typography:** 
  - Standardized data values to `text-xl`.
  - Minimum font size is `text-sm` (avoid `text-xs` for accessibility).
  - Use `font-sans` (Inter) for body text and descriptive labels.
  - Sentence case preferred for long labels/body text.

### Component Guidelines
- Prefer showing full images without cropping (use `object-contain` over `object-cover`)
- Registration plates styled as yellow UK plates (`#FCD116` background, black text, mono font)
- **Currency:** Round whole-pound costs (Price, Resale, Tax, Total) to 0 decimal places. Preserve pence (2 decimals) *only* for the Monthly Cost readout.

---

## Change History

### 2025-12-21: Vehicle Card Redesign
**Request:** Redesign the vehicle card to match a reference layout with image on left and specs on right.

**Changes made to `VehicleCard.astro`:**
- Added styled registration plate display in the header
- Reorganised layout: Make/Model header, then 2-column grid (image left, specs right)
- Removed all complex hover states and transitions
- Changed image from `object-cover` to `object-contain` to prevent cropping

### 2025-12-21: Image Loading Discussion
**Note:** Current approach uses Wikipedia API to fetch car images.

**Known issues for production:**
1. Rate limits on Wikipedia API
2. Image licensing concerns (some images are fair-use only)
3. Hotlinking to Wikipedia servers

**Recommended alternatives for production:**
- Paid car image API (e.g., Imagin.studio)
- Self-hosted licensed image library
- Manufacturer press images

### 2025-12-21: Depreciation Model (Basic + Pro)
**Request:** Implement more accurate depreciation with age curve, fuel type, and brand adjustments.

**Changes made:**
- Created `depreciationCalculator.ts` with Basic (15%/year) and Pro models
- Pro model: 25% year 1, 15% year 2, 10% thereafter
- Fuel adjustments: Electric +5%, Diesel +3%, Hybrid -2%
- Brand adjustments: Porsche/Toyota/Honda/Land Rover -3%, DS/Polestar/Mitsubishi/Renault/Fiat +3%
- Added Basic/Pro toggle to Cost Calculator
- Extended ownership terms from 1-15 years

### 2025-12-26: Branding, Modes & UI Refinements
**Request:** Differentiate Standard/Pro modes, apply "Calcar" branding, and refine UI.

**Changes made:**
- **Branding:** Renamed site to "Calcar", created `Header` (non-sticky) and `Footer` (neutral). Added "More Smiles, Less Miles of Costs" tagline.
- **TCO Calculator Modes:**
  - **Standard (Default):** Simplified view. Read-only price, fixed 2-5 year button selector, hidden resale input.
  - **Pro:** Full control. Editable price/resale, 1-15 year dropdown.
  - **Default:** Always defaults to 3-year term.
- **UI Polish:**
  - **Pro Styling:** Amber border/shadow and "Cost Calculator Pro" title when active.
  - **Pro Insights:** Dedicated animated section for depreciation modifiers.
  - **Cost Display:** Promoted "Monthly Cost" to primary view (`text-xl`).
  - **Animations:** Smooth transitions for mode switching and section expansion.

### 2025-12-26: Accurate UK VED Calculator
**Request:** Implement accurate UK VED 2024/25 rules including first-year rates, standard rates, and expensive car supplement.

**Changes made:**
- Added `originalListPrice` field to Car interface and all car data.
- Updated `VehicleCard.astro` to display Original List Price.
- Rewrote `taxCalculator.ts` with:
  - **First-Year Rates:** CO₂-based banding (£10-£5,490) for new vehicles.
  - **Standard Rate:** £195/year for post-2017 cars.
  - **Expensive Car Supplement:** +£425/year for years 2-6 if list price > £40k.
  - **Pre-2017 Logic:** Different CO₂ bands for older vehicles.
- Updated `TCOCalculator.astro` to use `calculateTotalVED()` for accurate multi-year calculations.

### 2025-12-31: VED Refactor & 2025 Rules
**Request:** Refactor VED calculation to fully support 2025 Budget rules (specifically EV supplement threshold) and correct vehicle age tracking.

**Changes made:**
- **Vehicle Age Logic**: Fixed bug where supplement relied on ownership duration. Now correctly calculates supplement based on the vehicle's actual age (Years 2-6 of its life).
- **EV Supplement Threshold**: Implemented new £50,000 threshold for Expensive Car Supplement for EVs registered on/after 1 April 2025 (Standard threshold remains £40,000).
- **Refactoring**: Simplified `calculateTotalVED` signature, removing `isNewPurchase` argument in favor of inferring age from `yearOfManufacture`.

### 2025-12-26: Calculator UI Refactor
**Request:** Simplify calculator by unifying Standard/Pro modes into a single UI.

**Changes made:**
- **Unified UI**: All inputs always visible and editable.
- **Depreciation Toggle**: Clean toggle switch that only changes depreciation model (no UI changes).
- **Term Selector**: Quick buttons (2-5 years) + "Custom" option that reveals full dropdown.
- **Removed**: Separate depreciation mode styling, visibility toggling, read-only states.
- **Kept**: Depreciation Factors section.

### 2025-12-29: Enhanced Landing Page
**Request**: Improve landing experience with abstract background, centered registration form, and smooth transition to content.

**Changes made:**
- **Landing Layout**:
  - Implemented initial full-screen centered view for the registration form.
  - Added "Neon Gradient Mesh Fusion" abstract background with dark overlay.
  - Implemented smooth transition animation: background fades out, content moves to top, and calculator reveals on lookup.
- **Visuals**:
  - Hero text starts white (for dark background) and transitions to dark slate (for light calculator view).
  - Background image combines neon light trails with fluid gradient mesh.
- **Refinement**:
  - Removed static margins from `RegistrationForm` to allow layout flexibility.
  - Added `data-state` attributes to `index.astro` to manage transitions.

### 2026-01-03: Depreciation Model Unification
**Request:** Unify the depreciation models into a single, more accurate standard.

**Changes made:**
- **Removed**: Legacy depreciation models and split calculation functions.
- **Renamed**: `calculateProResidual` → `calculateResidualFactor` (now the sole implementation).
- **UI**: Removed model toggle from `TCOCalculator.astro`. Depreciation modifiers now always visible.
- **Consumers**: Updated `MarketMetadata.astro` to use simplified API.

### 2026-01-04: Subtler Brutalist Revamp & UI Flow
**Request:** Align all components to a lighter "subtler" theme and improve the financial analysis flow.

**Changes made:**
- **Theme Standardization:**
  - Downgraded borders from `2px` to `1px` across all main components.
  - Standardized data values to `text-xl` (previously mixed `xl`/`2xl`).
  - Standardized small text to `text-sm` and switched body text to sans-serif (`Inter`) for readability.
- **TCO & Flow Revamp:**
  - Merged `VehicleCard` and `TCOCalculator` into a seamless vertical stack (removed gaps and top border).
  - Visual distinction for inputs: Added `bg-gray-50` and hover effects to indicate editability.
  - Balanced cost results: Placed Monthly and Total costs in a 2-column grid with equal font weights.
  - Currency precision: Removed pence from all values except "Monthly Cost".
- **Visual Polish:**
  - Softened internal dividers in `VehicleCard` to light grey.
  - Removed square brackets from "Reset Data" links.
  - Simplified "Total Ownership Cost" label to "Total Cost".

**Guidelines Updated:**
- Reorganized documentation into the `/calcar-best-practices` and `/calcar-future-work` skills.

### 2026-01-04: Internal Depreciation Curves Page
**Request:** Add an internal-only page to view all generated depreciation curves, secured by a basic PIN.

**Changes made:**
- **New Page**: Created `src/pages/curves.astro` to display all 160+ depreciation curves.
- **Security**: Added client-side PIN protection (PIN: 1234).
- **Features**:
  - Filterable table (by make/fuel).
  - Client-side sorting (A-Z, High-Low, Low-High).
  - Visualization of "global", "diesel", "petrol", etc. rates.

### 2026-06-21: Phase 1 Dependency Upgrades
**Request:** Check project for outdated deps and upgrade, ensuring Cloudflare hosting compatibility.

**Changes made:**
- **astro** 6.1.8 → 6.4.8 (minor)
- **@astrojs/cloudflare** 13.1.10 → 13.7.0 — adds immutable `Cache-Control` for `/_astro/*` via generated `_headers` file (perf win, no output-structure change)
- **tailwindcss** / **@tailwindcss/vite** 4.2.2 → 4.3.1 (minor)
- **@astrojs/check** 0.9.8 → 0.9.9 (patch)
- **@types/node** 25.6.0 → 26.0.0
- **csv-parse** 6.2.1 → 7.0.0 — scripts-only; none of the v7-renamed options (`relax`→`relax_quotes`, `skip_records_with_*`, etc.) are used, so no code changes needed
- **Deferred to Phase 2:** TypeScript 5.9.3 → 6.0.3 (breaking default changes — `types: []` default, `rootDir` default — need tsconfig review)
- **Deferred indefinitely:** Astro 7 / adapter 14 / Vite 8 (still alpha/beta, would break the custom `bundle-worker` esbuild step)
- **Verification:** `npm run build` green, `_worker.js` bundles at 653.4 KB, `dist/server/entry.mjs` + `dist/client/_worker.js` structure unchanged, scripts typecheck clean against csv-parse v7.
- **Security:** 8 transitive vulns remain (esbuild Windows-only dev server, yaml in language-server) — all dev-only, not exploitable in Cloudflare runtime; `npm audit fix --force` would require breaking downgrades (Astro 5.x, check 0.9.2).

### 2026-12-06: Phase 2 Dependency Upgrades (Astro 7)
**Request:** Upgrade all deps to latest, including majors, and clear `npm audit`.

**Changes made:**
- **astro** 6.4.8 → 7.4.14 (major) and **@astrojs/cloudflare** 13.7.0 → 14.4.10 (major). Fixes the critical `astro` advisory; `npm audit` now reports 0 vulnerabilities (was 24).
- **typescript** 5.9.3 → 6.0.3 (major). TypeScript 7 is blocked: `@astrojs/check` peers on `^5 || ^6`.
- **tailwindcss** / **@tailwindcss/vite** 4.3.1 → 4.3.5, **chart.js** 4.5.1 → 4.6.2, **csv-parse** 7.0.0 → 7.0.3, **@astrojs/check** 0.9.9 → 0.9.12, **@types/node** 26.0.0 → 26.6.11.
- **Astro 7 compiler is stricter:** HTML comments (`<!-- -->`) inside `{expr ? (...) : (...)}` branches are now a compile error (use `{/* */}` inside an element instead). It also rejects malformed markup, which exposed a duplicated `<div id="market-data-missing"` opening tag in `MarketMetadata.astro`.
- **Verification:** `npm run build` green; adapter v14 still emits `dist/server/entry.mjs`, so the custom `bundle-worker` step works unchanged (`_worker.js` 492.9 KB). `astro preview` (workerd) serves `/`, `/curves` and `/analyse/gb/<reg>` correctly. The only `astro check` error (`cloudflare:workers` types) was already there before this upgrade.
