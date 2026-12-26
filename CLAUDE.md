# Schematic Troubleshooting Lab: rules for Claude

[BRIEF.md](BRIEF.md) describes what this project is, for whom, and what is in and out of scope. Read it before you plan a change, and update it in the same change when a decision in it changes.

## Stack

- One `index.html` with HTML, CSS and JavaScript, no build step
- Tailwind loaded from its CDN. An internet connection is required, and this is the only external asset
- Responsive layout
- Dark lab theme: `#0f172a` background, `#1e293b` cards, cyan/green signal accents, red/amber fault highlights

## How to run and check

- Run: open `index.html` in a modern browser with an internet connection. There is nothing to install or build.
- Deploy: publish the repository with GitHub Pages, with `index.html` at the root of the published branch.
- There are no automated tests. Checks before finishing a change:
  - No errors in the browser console (the Tailwind CDN's production warning is expected)
  - All four tabs work at phone width (about 375 px) and at desktop width
  - Every slider, button and toggle updates its schematic and values correctly
  - Both resistor styles display correctly in every schematic
  - Both views (schematic and components) display correctly in every drawing, and resistor colour bands match the value shown
  - Every puzzle's correct answer, explanation and highlighted component agree and are electrically sound
  - Each puzzle accepts one answer, and using the hint halves its point
  - A reload restores the resistor style, the view and the quiz in progress, without allowing a second try or removing a used hint
  - Restart and Shuffle reset the score and progress correctly
  - In the sandbox, every component can be dragged from the list, dropped, moved, wired and deleted, with mouse and touch, and a reload restores the drawing
  - In the sandbox, every setting of the selected component updates the drawing, an invalid one is explained and not saved, and a reload restores them
  - In the sandbox, turning the power on shows the right flow, voltages and warnings, also after a switch is operated or the drawing is changed, and turning it off removes them
  - Every component type's details page opens from the list, and the browser's Back button returns to the sandbox

## Conventions

- Keep each change small and focused, and leave the project working after it.
- Match the style of the code around you; prefer the simplest code that works.
- Add or update tests with the code they test.
- Don't build what BRIEF.md puts out of scope, and don't settle its open questions on your own: ask.
- Keep the README's setup steps true when you change how to run the project.

## Before you finish

Run the checks under "How to run and check" and fix what they report. Say in your summary which ones you ran.
