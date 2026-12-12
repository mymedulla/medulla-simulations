# EPOX Connected Digital Twin

A browser-based Unity demonstration of a connected rubber-processing line, created by Medulla. Explore operating conditions, inspect synthetic sensor readings and compare diagnostic scenarios through an interactive 3D interface.

[Open the EPOX demo](https://projects.mymedulla.io/epox/)

![EPOX rubber-processing line with sensor overlays, operating controls and a KPI dashboard](docs/epox-demo.png)

## The project

EPOX explores how an interactive simulation can explain relationships between equipment condition, material flow, energy use and product quality. A connected view of the production line brings the equipment, operating inputs and projected indicators into one interface.

The model uses **synthetic data and illustrative assumptions**. It is a simulation showcase; the displayed figures are not measured factory results.

## What the interface shows

- A 3D production line covering wash and preparation, creper and drive, tunnel dryer, and baling and quality assurance.
- Sensor overlays for voltage, moisture, vibration, water flow, dryer conditions and bale-scale readings.
- Operating controls for grid voltage, incoming moisture, feed command, dryer air temperature and bearing condition.
- Baseline, low-voltage, wet-feed and worn-bearing scenarios, with suggested operating interventions.
- Projected saleable output, capacity utilisation, specific electrical energy and first-pass yield, alongside a scenario comparison.

## Explore the demonstration

1. Open the demo on a laptop or desktop with WebGL 2 support and select **Launch the 3D twin**.
2. Load the **Low voltage** scenario and inspect the power-quality reading and creper capacity.
3. Select **Condition power**, then compare the projected output and electrical energy per tonne.
4. Explore the equipment inspection views and other operating scenarios.

Use a wide browser window to see the dashboard clearly. Right-drag to orbit the model and use the mouse wheel to zoom.

## Repository contents

This public portfolio contains project documentation and a demonstration screenshot. The editable Unity project and 3D source assets are held separately.

- `README.md` — project overview and demo link.
- `docs/epox-demo.png` — EPOX demonstration screenshot.

## Technology

Unity, interactive 3D visualisation and browser delivery.
