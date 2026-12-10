# Ricardo F. Ballesteros — Personal Website

A static personal portfolio website built with HTML5, CSS3, and vanilla JavaScript.

## Project Structure

- `index.html` — Single-page markup, inline mobile menu script, footer year script, and constellation canvas animation.
- `styles.css` — Global theme variables, responsive layout rules, and section styling.
- `package.json` — Project metadata and `serve` dev dependency (`yarn start` to serve locally).

## Site Sections

- **Header & Navigation**: Fixed top bar with anchor links (`#about`, `#career`, `#projects`, `#skills`) and a responsive hamburger menu (`#menu-toggle` / `#nav-menu`) for viewports `<= 768px`, paired with `scroll-padding-top: 120px` for clean anchor scrolling.
- **Hero (`#hero`)**: Full-viewport introduction layered over an interactive constellation canvas (`#node-canvas`) with a primary call-to-action button.
- **About (`#about`)**: Brief background summary and a link to open/download the resume (`RicardoBallesteros_WithProjects2026.pdf`).
- **Career (`#career`)**: Work history cards (`.job-card`) listing roles, companies, locations, dates, and highlighted responsibility keywords (`.job-key-words`), stacking cleanly on mobile.
- **Projects and Volunteering (`#projects`)**: Responsive CSS Grid (`.projects-grid`) for project and volunteering cards.
- **Skills (`#skills`)**: Three-column CSS Grid (`.skills-container`) on desktop that collapses into a centered vertical stack on mobile (`<= 768px`).
- **Footer**: Copyright line with a dynamically populated `#current-year` and social links.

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
