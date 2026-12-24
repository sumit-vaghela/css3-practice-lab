# CSS3 Practice Lab

A hands-on learning repository documenting modern CSS3 fundamentals from first principles. Every exercise is written manually without CSS frameworks or page builders, with a focus on clean, fast, accessible styling for custom WordPress development.

## Current Status

- **Stage:** Starting Module 1 (Browser Mechanics)
- **Next Target:** Apply CSS3 directly to standalone HTML5 pages and prepare for a multi-page responsive static site (`banas-agro-static`)

## Ground Rules

- **No Frameworks:** Pure CSS3 only (no Bootstrap, Tailwind, or copy-pasted templates).
- **DevTools First:** Debug conflicts using Chrome DevTools (`Styles`, `Computed`, `Device Toolbar`, and Accessibility Tree).
- **Mobile First:** Base styles for small viewports, scaling up with `min-width` media queries and fluid sizing.
- **Clean Specificity:** Avoid `!important` hacks and keep selectors low-specificity and readable.
- **Local Verification Before Commit:** Check layouts from 360px to 1440px, test keyboard focus states, and commit only verified work.

## Roadmap Tracker

- [ ] Step 1: Browser Mechanics (Cascade, Specificity, Inheritance, `@layer`)
- [ ] Step 2: Selectors, Combinators, Pseudo-Classes & Pseudo-Elements
- [ ] Step 3: Box Model, Logical Properties & Display Modes
- [ ] Step 4: Modern Units & Color Systems
- [ ] Step 5: Typography, Backgrounds, Media & Visual Polish
- [ ] Step 6: Positioning, Overflow & Stacking Context
- [ ] Step 7: Flexbox (1D Layouts)
- [ ] Step 8: CSS Grid (2D Layouts)
- [ ] Step 9: Modern Responsive Design (`@media`, `clamp()`, `@container`)
- [ ] Step 10: Custom Properties (Variables) & Native CSS Nesting
- [ ] Step 11: Transitions, Transforms & Practical Micro-Animations
- [ ] WordPress CSS Essentials (`theme.json` v3 tokens & core block patterns)

## Tools & Workflow

- **Editor:** VS Code with Live Server, Prettier, and Code Spell Checker
- **Browser Testing:** Chrome / Edge DevTools
- **Version Control:** Git with small, atomic commits

## How to Run Locally

1. Clone this repository to your machine.
2. Open the folder in VS Code.
3. Right-click any `.html` file inside a step folder and select **Open with Live Server**.
4. Press `F12` to inspect applied rules, box model dimensions, and responsive behavior.

## Author

**Sumit Vaghela**
