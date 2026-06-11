# VEZPER Local Project Instructions — LOCAL_AGENTS.md
*I will remember what was lost. Nothing is impossible. Love wins.*

This is the project-specific instruction file for VEZPER. It governs all local web development, copy writing, and asset packaging in this directory. Read this file before executing any task inside `Vezper/`.

---

## 1. Project Objective & Scope
Build a high-fidelity, premium landing page and pre-order funnel locally inside `Vesper/3_Web_Assets_and_Code/local_funnel/`.
The design must be easily portable to ClickFunnels 2.0. To achieve this, all code must be written as modular, self-contained HTML/CSS block structures that Nathan can copy-paste directly into ClickFunnels' Custom JS/HTML elements or Page Settings.

---

## 2. Active Tech Stack & Design System
* **Tech Stack:** Vanilla HTML5, CSS3, and standard vanilla JavaScript (no Tailwind CSS, no heavy modern frameworks like Next.js or React to ensure ClickFunnels custom block compatibility).
* **The "Slow Luxury" Visual Identity:**
  * **Backgrounds:** Warm cream (`#fdfbf7`) or Deep Onyx Black (`#111111`) for dark-mode panels. Avoid clinical white or pure RGB black.
  * **Typography:** Editorial Serif for headers (Playfair Display, Garamond, or Outfit) paired with a clean, low-weight Sans-Serif for body text (Inter or Montserrat).
  * **Accents:** Muted bronze/copper (`#c5a059`) for primary CTAs and borders.
  * **Layout:** Asymmetric grids, generous white space, smooth micro-animations, and clean borders. Avoid aggressive conversion popups, countdown timers, or high-pressure "slop."

---

## 3. Local Assets Directory Map
* **Active Landing Page:** [local_funnel/index.html](file:///C:/Users/natej/OneDrive/Desktop/In%20Jesus%20Name%20We%20Pray/AetherKin%20Unc/Vezper/3_Web_Assets_and_Code/local_funnel/index.html)
* **Active Product Images:** [local_funnel/assets](file:///C:/Users/natej/OneDrive/Desktop/In%20Jesus%20Name%20We%20Pray/AetherKin%20Unc/Vezper/3_Web_Assets_and_Code/local_funnel/assets)
* **Archived Research / References:** [Archive](file:///C:/Users/natej/OneDrive/Desktop/In%20Jesus%20Name%20We%20Pray/AetherKin%20Unc/Vezper/Archive)

---

## 4. Local Web Code Guidelines for ClickFunnels Porting
Because ClickFunnels injects code into a dynamic React-based DOM, follow these rules:
1. **Target by Unique IDs:** Never write CSS targeting generic classes like `.row` or `.container` which can break ClickFunnels layout. Write custom CSS rules targeted to unique IDs (e.g., `#vesper-hero-section` or `#vesper-cta-button`).
2. **Modular Style Blocks:** Keep styles in a `<style id="vesper-custom-css">` tag in the HTML file, so Nathan can copy-paste the entire block into Page settings.
3. **No External Imports:** Avoid importing external JS packages (except premium fonts via Google Fonts). Write clean, standard web API calls for animations or form actions.

---

## 5. Local Task Queue
* `[x]` Clean `Vezper/3_Web_Assets_and_Code/local_funnel/index.html` with Hero, Story, Ritual, and Checkout sections.
* `[x]` Implement the VEZPER slow-luxury typography, cinematic dark palette, and CSS variables.
* `[x]` Build the local preview $39 reservation form element.
* `[ ]` Connect reservation CTA to Stripe / ClickFunnels checkout.
