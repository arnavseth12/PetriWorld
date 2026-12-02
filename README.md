# Petri World

# Petri World

<p align="center">
  <img src="assets/screenshots/homepage.png" alt="Petri World Homepage" width="900">
</p>

**An interactive virtual microscopy laboratory for exploring a simulated amoeba culture.**

Petri World is a browser-based educational simulation that lets you observe a simplified amoeba culture over simulated time. Amoebae move by extending pseudopods, respond to nearby food through a simplified chemotaxis model, engulf prey, digest food, grow, and reproduce through simulated binary fission.

The project is designed to make cell behavior and population-level changes easier to explore visually. It is an illustrative model, not a replacement for microscope observations or a calibrated biological prediction tool.

## Features

### Microscope view

- Canvas-based bright-field view of a simulated culture.
- Pan by dragging the slide.
- Zoom with the mouse wheel or the zoom controls; use **Fit slide** to return to the full view.
- Click an amoeba to select it and inspect its current state.
- Pinch to zoom on touch devices that support pointer events.

### Simulation controls

- Pause and resume the simulation.
- Advance the model by one simulated minute.
- Choose among four time-lapse rates: 1 minute/second, 5 minutes/second, 30 minutes/second, or 3 hours/second.
- Adjust the simulated temperature from 12 °C to 25 °C.
- Start a new slide using the currently selected culture preset.

### Culture management

- Add an amoeba, an algae particle, or a swimming prey cell.
- Choose a starting culture:
  - **Sparse** — a smaller starting prey population.
  - **Balanced** — the default starting culture.
  - **Feeding** — a larger starting prey population.
  - **Crowded** — more starting amoebae and prey.
- Adjust the food replenishment rate from 0% to 200%.
- Show or hide prey and optionally display amoeba movement trails.

### Cell inspection and observations

- Select an amoeba to inspect its generation, modeled state, body diameter, age, relative mass, food vacuoles, active pseudopods, sensing range, and extension speed.
- Focus the view on the selected cell or clear the selection.
- View recent simulation events, including feeding, prey escape, starvation, and completed cell division.
- Monitor amoeba and prey counts, divisions, escaped prey, starvation events, and the latest generation.
- View population history on a logarithmic chart and compare the mean and standard deviation of modeled traits across the current population.

### Data export

Export the current simulation's population history, current population summary, and recorded events as a CSV file named `petri-world-observations.csv`.

## Getting started

Petri World is a single-file web application and does not require a build step or package installation.

1. Download or clone this repository.
2. Open `Petri_World_Classic.html` in a current desktop or mobile web browser.
3. The balanced culture starts automatically. Use the controls to change the simulation.

For GitHub Pages, you can rename `Petri_World_Classic.html` to `index.html` and enable Pages for the repository. Once published, add the Pages URL to the repository's **About** section so visitors can open the simulator directly.

## How to use it

1. Start with the **Balanced** preset or select another starting culture.
2. Let the simulation run, or pause it and use **Step +1 min** to advance one modeled minute at a time.
3. Adjust time-lapse speed and temperature to explore how the model changes.
4. Click an amoeba in the microscope view to inspect its modeled properties. Use **Focus selected** to center the view on it.
5. Add prey or amoebae to change the culture, or adjust the food replenishment rate.
6. Enable **Track cell paths** to display movement trails.
7. Export a CSV to examine the population history and event log outside the application.

## Model overview

The simulation represents several processes in simplified form:

- **Movement:** Amoebae extend and retract pseudopods. Their modeled movement combines recent heading and a response to the local distribution of prey.
- **Food detection:** A simplified chemotaxis calculation estimates the direction of nearby food. It is not a complete biochemical model of amoeba sensing.
- **Feeding:** Pseudopod arms surround prey. The model then represents compression, engulfment, and digestion using staged actions and timers.
- **Growth:** Digested food contributes to an amoeba's modeled mass. Metabolic cost and starvation are simplified.
- **Cell division:** An amoeba can enter a modeled division process after reaching a mass and age threshold. The process represents binary fission and produces a daughter cell.
- **Trait inheritance:** Daughter cells inherit six modeled traits with small random changes. These traits affect pseudopod activity, movement, sensing, and modeled energy cost.
- **Prey:** The culture includes stationary algae particles and moving prey cells. Prey replenishment is controlled by the food-rate setting.

The population chart records population snapshots over simulated time. The traits table compares the initial trait values with the mean and standard deviation across the living amoebae.

## Scientific scope and limitations

Petri World is an educational visualization of selected amoeba-like behaviors. It does not simulate every cellular process, and it is not intended to provide experimentally accurate predictions for a real culture.

In particular:

- Cell shapes, pseudopod motion, prey behavior, and chemotaxis are approximations designed for visualization.
- Digestion, growth, starvation, and reproduction use simplified rules and timers.
- The temperature-dependent cell-cycle calculation is a model assumption; it should not be treated as a measured prediction for an individual amoeba.
- Population outcomes depend on randomized starting positions, traits, and events. Repeated runs can produce different results.
- The displayed sizes and rates are modeled values, not measurements from a microscope or a user's biological sample.

Use the simulation to explore how changing assumptions and conditions can affect a modeled culture. Do not cite its outputs as experimental observations.

## Technology

- HTML
- CSS
- JavaScript
- HTML Canvas 2D API
- Browser animation and pointer events

There are no JavaScript framework or package dependencies. The simulator runs locally in a browser.

## Contributing

Bug reports, accessibility improvements, interface refinements, and well-explained changes to the simulation are welcome. When reporting a problem, include the browser and operating system, the steps to reproduce it, and whether it happens with a particular culture preset or simulation setting.

For changes to biological behavior, explain the model assumption being changed and distinguish references to published observations from values chosen for the simulation. Please avoid presenting illustrative model outputs as experimentally validated results.

## License

The supplied HTML file does not specify a license. Before publishing the project for reuse or redistribution, choose an appropriate license, add its text in a `LICENSE` file, and update this section. Until then, do not assume the project is licensed for reuse.

---

**Petri World** — a virtual environment for observing, exploring, and questioning a simplified model of amoeba behavior.
