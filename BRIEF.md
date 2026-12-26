# Schematic Troubleshooting Lab
A single-file, responsive web app in English that teaches beginners to read and troubleshoot circuit schematics by breaking them into subcircuits.

## Users & purpose
The main learner is a beginner who knows voltage, current, resistance and Ohm's law. They learn to read schematics and diagnose faults, one building block at a time.

## Core features
Four tabs. All schematics are crisp, labeled inline SVGs with standard symbols (`R1`, `C1`, `Q1`, `VIN`, `VOUT`, `GND`). An in-app switch changes the resistor symbol between IEC box (default) and US zigzag, and applies to every schematic.

A second switch, **View**, changes every drawing between the schematic (default) and a component view, where the same circuit shows rendered parts: resistors with the colour bands of their value, capacitors, push buttons, MOSFETs and chips. Wires, terminals, labels, flow and fault highlights stay the same. Supplies, grounds and net labels are not parts, so they keep their symbols.

### 1. Subcircuits (interactive lessons)
1. Voltage divider
2. Pull-up and pull-down resistors
3. Decoupling capacitor
4. RC low-pass filter
5. Switching MOSFET (N-channel and P-channel)

Each has an SVG schematic, short notes (*Function*, *Where it's found*, *Failure modes*) and one live interactive control, for example `R1`/`R2` sliders that calculate `VOUT`, a switch button for pull-up/down, or an `EN` toggle for the MOSFET. Current or signal flow is animated or highlighted on interaction.

### 2. Troubleshooting puzzles (quiz)
- 8–10 realistic scenarios based on the subcircuits
- Each has an SVG schematic, a symptom or measurement (e.g. "VIN = 12V, VOUT = 0V, R2 to GND = 0.2 Ω. Likely fault?"), 4 multiple-choice options and a **Hint** button
- Every reading is numbered, and the same number marks where it was taken on the schematic. Selecting a reading shows both meter probes, or the direction of the current
- One try per puzzle. A correct answer scores 1 point, or 0.5 if the hint was used. A wrong answer scores 0
- On answer: immediate explanation, the faulty component highlighted on the SVG, and the score/progress bar updated
- **Restart** and **Shuffle** buttons

### 3. Block Thinking cheat sheet
A compact table of common net labels and pins (`EN`, `FB`, `VCC`/`VDD`, `GND`/`VSS`, `BST`, `SW`, `PWR_GOOD`, `I2C_SDA`/`SCL`, `RST#`) with the expected troubleshooting measurements.

### 4. Sandbox
- A list of component types: resistor, potentiometer, capacitor, electrolytic capacitor, inductor, diode, LED, fuse, switch, changeover switch, NPN and PNP transistor, N-channel and P-channel MOSFET, supply, ground, net label, chip, op-amp and 555 timer
- Components are dragged from the list and dropped on a canvas, where they snap to a grid. They can be moved, rotated (two-terminal parts and the potentiometer; those whose ends differ turn all four ways), wired terminal to terminal, and deleted
- The selected component can be configured: every component's name, the value of a resistor, potentiometer, capacitor, inductor, fuse or supply, the part number of a diode, transistor or chip, the colour of an LED, and the position of a switch. Parts need unique names; supplies, grounds and net labels may share one, because the same name means the same net
- **Power on** shows the steady DC state of the drawn circuit: flow animated on wires and components, the voltage at each net label, and the voltages and current of the selected component or wire. Components show their state in both views: an LED lights up in its colour, brighter with more current, and a blown fuse shows a gap. It follows changes to the drawing while the power is on
- It uses the configured values and names: symbols with the same name are one net, and every ground is 0 V. While the power is on, pressing a switch operates it. MOSFETs turn on at a 2 V gate threshold and have a body diode, capacitors are fully charged, and the chip is a simple buffer (`OUT` follows `IN`). Inductors are wires, and a potentiometer is set to the middle. Diodes drop 0.7 V, and LEDs 2 V or 3 V by colour. NPN and PNP transistors have a gain of 100. The outputs of the op-amp and the 555 reach their supplies. A 555 that oscillates has no steady state, which is explained. Changes over time are not simulated
- A short circuit shuts the supply down and highlights its path in red. A fuse rated up to 1 A blows before the supply shuts down, and is replaced when the circuit changes. A floating gate or chip input gives a warning
- Each component type has a details page (`#component-<type>`): how to read its symbol, where it's used, how to test it and its failure modes. It shows the symbol and the rendered component side by side

## Data & storage
- No backend. Content lives inside the file
- The browser's `localStorage` keeps the resistor style, the view, the quiz in progress (puzzle order, current puzzle, answers, hints used, score), and the sandbox drawing (with its settings; the power starts off), so a reload resumes where the learner left off
- **Restart** and **Shuffle** replace the saved quiz with a fresh one
- If saved data is missing, unreadable or storage is blocked, the app starts fresh and still works

## Platform & stack
- One `index.html` with HTML, CSS and JavaScript, no build step
- Tailwind loaded from its CDN. An internet connection is required, and this is the only external asset
- Responsive layout
- Dark lab theme: `#0f172a` background, `#1e293b` cards, cyan/green signal accents, red/amber fault highlights

## Auth & accounts
None. No login or user accounts.

## Deployment & hosting
GitHub Pages, serving `index.html` as a static site.

## Out of scope
Only user accounts and a backend.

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

## Open questions
None.
