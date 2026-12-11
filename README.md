# Ricardo F. Ballesteros — Personal Website

A static personal portfolio website built with HTML5, CSS3, and vanilla JavaScript.

## Setup & Local Development

### Prerequisites

- [Node.js](https://nodejs.org/)
- [Yarn](https://yarnpkg.com/)

### Run Locally

1. Install dependencies:
   ```bash
   yarn install
   ```
2. Start the local static server (`serve`):
   ```bash
   yarn start
   ```
   Then open the local URL printed in the terminal in your browser.

## Project Structure

- `index.html` — Single-page markup, inline mobile menu script, footer year script, and constellation canvas animation.
- `styles.css` — Global theme variables, responsive layout rules, and section styling.
- `images/` — SVG company logos (`G10X-logo.svg`, `xceptance_logo.svg`) used in the Career section.
- `package.json` — Project metadata and `serve` dev dependency (`yarn start` to serve locally).

## Site Sections

- **Header & Navigation**: Fixed top bar with anchor links (`#about`, `#career`, `#projects`, `#skills`).
  - *Special features*: Responsive hamburger menu (`#menu-toggle` / `#nav-menu`) with `aria-expanded` state updates for viewports `<= 768px`, auto-closing on link click, and `scroll-padding-top: 120px` for clean anchor scrolling.
- **Hero (`#hero`)**: Full-viewport introduction with a primary call-to-action button.
  - *Special features*: Interactive 2D `<canvas>` constellation dots background (`#node-canvas`) with cursor-proximity connecting lines and `prefers-reduced-motion: reduce` support (see [Constellation Background](#constellation-background-node-canvas) below).
- **About (`#about`)**: Brief background summary.
  - *Special features*: Direct link to open/download the resume PDF (`RicardoBallesteros_WithProjects2026.pdf`).
- **Career (`#career`)**: Work history cards (`.job-card`) listing roles, companies, locations, and dates.
  - *Special features*:
    - Highlighted responsibility keywords (`.job-key-words`).
    - Clickable `h4.company` headings linking to each company's website (`https://www.g10x.com/` for G10X, Inc. and `https://www.xceptance.com/en/` for Xceptance Software Technologies Inc.) with `target="_blank" rel="noopener noreferrer"`.
    - Clickable `.company-logo-link` SVG badges inside `.job-links-sources` (`company-logo-link--g10x` wrapping `./images/G10X-logo.svg` at `height: 60px`; `company-logo-link--xceptance` wrapping `./images/xceptance_logo.svg` at `height: 28px; max-width: 160px;`) with bordered badge styling and hover lift/highlight.
    - Responsive `.job-details` layout: on desktop (`> 768px`), uses flex layout with `.job-responsibilities` (`75%`) and `.job-links-sources` (`25%`, right-aligned under `.job-length`); on mobile (`<= 768px`), resets `.job-details` to `display: block` and stacks `.job-links-sources` left-aligned below `.job-responsibilities`.
- **Projects and Volunteering (`#projects`)**: Showcase of projects and volunteering experience.
  - *Special features*:
    - Responsive CSS Grid (`.projects-grid`) layout for project cards.
    - Styled `.project-card` containers with rounded corners, elevation shadow, and a hover lift transition (`translateY(-6px)`).
    - `.project-details` typography hierarchy featuring a primary-colored (`var(--primary-color)`) `h3` title, bold dark subtitle (`p:first-of-type`), and muted description text (`var(--light-text)`).
- **Skills (`#skills`)**: Categorized technical skills across six groups: *Programming Languages*, *Automation*, *QA Practices*, *AI*, *CI/CD*, and *Other Technologies*.
  - *Special features*: Three-column CSS Grid (`.skills-container`) on desktop that collapses into a centered single-column stack on mobile (`<= 768px`).
- **Footer**: Copyright line and social links (GitHub, LinkedIn).
  - *Special features*: Dynamically populated copyright year (`#current-year`) via inline JavaScript.

## Constellation Background (`#node-canvas`)

The `#hero` section renders a lightweight, interactive 2D `<canvas>` constellation behind the hero content:

1. **Layering & Sizing**:
   - `#hero` is `position: relative; overflow: hidden;`, `#node-canvas` (`aria-hidden="true"`) fills it at `z-index: 1` with `pointer-events: none;`, and `#hero .container` sits above at `z-index: 2`.
   - `resizeCanvas()` matches the canvas dimensions to `#hero` (`clientWidth` × `clientHeight`) and spawns up to `55` nodes (`Math.min(55, Math.floor((width * height) / 18000))`) with random positions, velocities, and radii (`1.5`–`3.5` px). The canvas re-initializes on window `resize`.
2. **Animation & Connections (`drawFrame`)**:
   - On each `requestAnimationFrame` tick, `drawFrame(true)` clears the canvas, updates each node's position, and bounces nodes off the canvas boundaries.
   - Nodes are drawn in `rgba(74, 107, 255, 0.45)`.
   - Any two nodes within `130` px are connected with a line whose opacity scales with proximity (`(1 - dist / 130) * 0.22`).
3. **Cursor Interaction**:
   - `mousemove` and `mouseleave` listeners on `#hero` track the pointer position relative to the hero bounds and draw connecting lines to nodes within `160` px (`(1 - mDist / 160) * 0.38`).
4. **Reduced Motion (`prefers-reduced-motion: reduce`)**:
   - `window.matchMedia('(prefers-reduced-motion: reduce)')` is checked on load and on media-query changes. When reduced motion is enabled, any active `requestAnimationFrame` loop is cancelled and `drawFrame(false)` renders a single static frame of nodes and connections (re-rendered statically on `resize`) without continuous animation or cursor tracking.
