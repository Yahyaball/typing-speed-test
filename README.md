# Frontend Mentor - Typing Speed Test solution

![Svelte](https://img.shields.io/badge/svelte-%23f1413d.svg?style=for-the-badge&logo=svelte&logoColor=white)
![SvelteKit](https://img.shields.io/badge/sveltekit-%23f1413d.svg?style=for-the-badge&logo=svelte&logoColor=white)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-%234B3263.svg?style=for-the-badge&logo=eslint&logoColor=white)
![Frontend Mentor](https://img.shields.io/badge/Frontend_Mentor-%233F54A3.svg?style=for-the-badge&logo=frontendmentor&logoColor=white)

This is a solution to the [Typing Speed Test challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/typing-speed-test). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshots](#screenshots)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- Start a test by clicking the start button or by clicking the passage and typing
- Select a difficulty level (Easy, Medium, Hard) for passages of varying complexity
- Switch between "Timed (60s)" mode and "Passage" mode (timer counts up, no limit)
- Restart at any time to get a new random passage from the selected difficulty
- See real-time WPM, accuracy, and time stats while typing
- See visual feedback showing correct characters (green), errors (red/underlined), and cursor position
- Correct mistakes with backspace (original errors still count against accuracy)
- View results showing WPM, accuracy, and characters (correct/incorrect) after completing a test
- See a "Baseline Established!" message on their first test, setting their personal best
- See a "High Score Smashed!" celebration with confetti when beating their personal best
- Have their personal best persist across sessions via localStorage
- View the optimal layout depending on their device's screen size
- See hover and focus states for all interactive elements

### Screenshots

| Device  | Viewport | Screenshot                                       |
| ------- | -------- | ------------------------------------------------ |
| Mobile  | 375px    | ![Mobile screenshot](./screenshots/mobile.png)   |
| Tablet  | 768px    | ![Tablet screenshot](./screenshots/tablet.png)   |
| Desktop | 1440px   | ![Desktop screenshot](./screenshots/desktop.png) |

Add the screenshots above to `./screenshots/` before publishing.

### Links

- Solution URL: [GitHub repository](https://github.com/Yahyaball/typing-speed-test)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties via Tailwind CSS 4 `@theme`
- Flexbox and CSS Grid
- Mobile-first responsive design
- [Svelte 5](https://svelte.dev/) - runes (`$state`, `$derived`, `$effect`, `$bindable`, `$props.id()`)
- [SvelteKit 3](https://kit.svelte.dev/) - app framework
- [TypeScript](https://www.typescriptlang.org/) - type safety
- [Vite 8](https://vite.dev/) - build tool
- [Tailwind CSS 4](https://tailwindcss.com/) - styling and design tokens
- [@poppanator/sveltekit-svg](https://github.com/poppa/sveltekit-svg) - SVGs as components
- [ESLint](https://eslint.org/) + [Prettier](https://prettier.io/) - linting and formatting

### What I learned

#### 1. Reusable accessible dropdowns without repeating radio markup

I built `SelectButton.svelte` as the trigger (`aria-expanded`, `aria-controls`, `aria-pressed`), `RadioOption.svelte` for a single native radio input wrapped in its `<label>` (so screen readers associate the text and the click target is large), and `Dropdown.svelte` as the wrapper that owns open/selected state and renders the panel. Both difficulty and timer mode reuse the same `Dropdown` component, so the radio markup is written once, not twice.

Native `<input type="radio">` sharing a `name` gives mutual exclusion and arrow-key navigation for free — no custom `role="listbox"` keyboard handling needed.

#### 2. Svelte 5 runes for derived and reactive state

- `$derived` computes `timeLeft` (counts down in timed mode, counts up in passage mode), `difficultyLabel`/`modeLabel` for the trigger button text, and WPM/accuracy from `typed` vs `targetChars`.
- `$bindable()` on `Dropdown` lets `+page.svelte` bind to `difficulty` and `mode` while `Dropdown` owns the `open` state.
- `$props.id()` generates unique ids for `aria-controls`, the fieldset `id`, and the radio group `name` so two dropdowns never collide.

#### 3. Accessibility audit

- `aria-expanded`/`aria-controls` pair the trigger with its panel; Escape closes the panel and returns focus to the trigger; clicking outside closes it.
- Tablet segmented buttons use `role="radiogroup"` with `aria-label="Difficulty"` / `aria-label="Mode"` so screen readers know they're mutually exclusive.
- A polite `aria-live` region announces results when the test finishes.
- The typing area is a `role="region"` with `aria-label="Typing passage"` instead of an invalid `<label>` wrapping multiple controls.
- Every `SelectButton` has a visible `focus-visible` shadow matching the design system.

#### 4. Scrolling the cursor into view

An `$effect` reads `typed` as a dependency so it runs after every keystroke. It finds the `.cursor` span, computes its position inside the scrolling passage container, and sets `scrollTop` so the current line stays at the top of the visible area — without scrolling the whole page.

#### 5. localStorage persistence

`onMount` loads the best score from `localStorage` (only in the browser, never during SSR), and an `$effect` writes it back whenever `bestScore` changes in `finishTest()`. A `previousDifficulty`/`previousMode` snapshot (`untrack`) guards the initial mount so switching difficulty mid-test resets stats without stealing focus from the dropdown.

### Continued development

- **Arrow-key navigation inside dropdowns** — native radios already handle arrow keys, but confirm Escape focus-return works in all browsers.
- **Automated accessibility tests** — `vitest-axe` in CI so heading/ARIA regressions are caught without a manual screen-reader pass.
- **Screenshot tests** — Playwright at 375/768/1440 would keep the responsive layout honest.
- **Adapter choice** — `adapter-auto` locally; pin `adapter-vercel`, `adapter-netlify`, or `adapter-node` for the deploy target.
- **DRY the trigger/label lookup** — a tiny `findSelectedLabel(options, value)` helper would remove the repeated `find` in `difficultyLabel`/`modeLabel`.

### Useful resources

- [Svelte docs: runes](https://svelte.dev/docs/runes) - `$state`, `$derived`, `$effect`, `$bindable`, `$props.id()`.
- [WAI-ARIA APG: Disclosure pattern](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/) - `aria-expanded`/`aria-controls` for trigger/panel pairs.
- [MDN: HTML `<input type="radio">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/radio) - native mutual exclusion via shared `name`.
- [MDN: `aria-live`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-live) - `polite` vs `assertive` for dynamic announcements.
- [Tailwind CSS 4: `@theme`](https://tailwindcss.com/docs/theme) - custom colors/presets without a config file.
- [web.dev: Learn Accessibility](https://web.dev/learn/accessibility/introduction) - structured starting point beyond this project.

### AI Collaboration

**Tool:** [opencode](https://opencode.ai) as a paired mentor.

**How I used it:**

- **Concept coaching** — why `$derived` needs an expression not a function, when `untrack` silences a legitimate one-time snapshot, how `$effect` dependencies work in Svelte 5.
- **Debugging loops** — SSR crash from `pickPassage()` reading `difficulty` before declaration (temporal dead zone) → moved the declaration above; dropdown not opening → `bind:open` missing on `Dropdown`.
- **Audits** — full pass for bugs, accessibility, and file structure before deploy (focus steal after restart, invalid `<label>`, radiogroup roles, `aria-controls` pointing at a hidden element).
- **Verification** — every change checkpointed with `bun run check`, `bun run lint`, `bun run build`.

**What worked:**

- **One instruction → one checkpoint.** Each fix landed with a clean check before the next.
- **Learner does the typing.** Hints first ("what happens if…?"), code written by me — the sequences I wrote are the ones I can explain now.

**Rule of thumb I'd keep:** treat AI output as a _hypothesis_. `svelte-check`, `eslint`, a production build, and a real screen reader are the judges.

## Author

- Frontend Mentor - [@Yahyaball](https://www.frontendmentor.io/profile/Yahyaball)
