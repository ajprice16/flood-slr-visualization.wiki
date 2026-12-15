# User Guide

This page explains every control in the interactive map and what each one does.

---

## First time here? Read this once

The tool answers a single question: *if seas rise by amount X, which coastlines fall under
water and how many people live there?*

You change three things in the control panel on the left:

1. **Climate scenario** — how much greenhouse gas the world emits (very low / intermediate / high / very high)
2. **Projection year** — how far in the future you are asking about (2030 to 2150)
3. **Projection range** — how cautious vs. pessimistic you want the estimate (low / median / high)

The blue overlay on the map is the land that ends up under water at those settings. The
projections do not yet account for whether the land itself is sinking or rising, so sinking
coasts may flood sooner than shown. The readout card below the controls tells you the sea level rise at the
center of the map and roughly how many people live in the flooded area today.

If you want a guided tour through five flood-vulnerable places, click **Start Story** in the
top-right corner of the map. See [Story Mode](Story-Mode) for details.

For the scientific assumptions and what the model does and does not represent, see
[Data Sources](Data-Sources#what-this-model-does-and-does-not-represent).

---

## Interface Overview

The application has three top-level views:

1. **Landing Page** — disclaimer and links, shown each time the site loads.
2. **Interactive Map** — the main exploration tool, with the control panel and readout on the left.
3. **Story Mode** — guided city narratives in a panel on the left (controls hidden).

![Annotated interface overview](images/ui-overview-annotated.png)

---

## Landing Page

![Landing page](images/landing-page-full.png)

- Read the disclaimer. It explains that projections are scientific estimates, not certified
  engineering assessments.
- Tick **"I acknowledge and accept the disclaimer"**.
- Click **Proceed to Interactive Map**.

The disclaimer is not remembered — reloading the page shows it again.

---

## Control Panel

### Climate Scenario

![Climate scenario cards, SSP2-4.5 selected](images/sidebar-scenario-dropdown.png)

Pick one of four Shared Socioeconomic Pathways. Each card shows the scenario code and its
IPCC AR6 best-estimate warming by 2100; hover a card to see its descriptor.

| Card | Descriptor | Emissions trajectory |
|------|------------|---------------------|
| **SSP1-2.6** (~1.8 °C) | Very Low | Strong mitigation; warming well below 2 °C |
| **SSP2-4.5** (~2.7 °C) | Intermediate | Moderate action; current policy trajectory (default) |
| **SSP3-7.0** (~3.6 °C) | High | Fragmented action; growing emissions |
| **SSP5-8.5** (~4.4 °C) | Very High | Fossil-fuel intensive development |

Changing the scenario immediately updates the sea level value and redraws the flood overlay.

---

### Projection Year

![Projection year slider at 2100](images/sidebar-year-slider.png)

Drag the slider from **2030** to **2150** in 10-year steps. The selected year is shown at the
top right of the section. Earlier years show less flooding under every scenario.

---

### Projection Range

![Projection range buttons, Median selected](images/sidebar-percentile.png)

Chooses which part of the spread of model projections to use (hover the **ℹ** icon for a
reminder):

| Button | Meaning |
|--------|---------|
| **Low (5th)** | 5th percentile — low end of the projections |
| **Median (50th)** | Central estimate (default) |
| **High (95th)** | 95th percentile — high end of the projections |

The 95th percentile reflects outcomes where ice-sheet dynamics accelerate beyond current
median models.

---

### Advanced — Flood Spread & Water Mask

Click **Advanced — flood spread & water mask** to reveal two expert settings.

#### Flood Spread Mode

![Flood spread modes: None vs Boundary](images/connectivity-compare.png)

Controls which below-threshold elevation pixels are colored as flooded. In the comparison
above, **None** also colors inland quarries and lakes that sit below the threshold but have no
path to the sea; **Boundary** leaves them out.

| Mode | Behaviour |
|------|-----------|
| **Boundary** (default) | Only pixels connected to the tile edge — removes isolated inland depressions |
| **None** | All below-threshold pixels, including disconnected basins |
| **3x3 Mosaic** | Expands the render to the 3×3 tile neighborhood so flooding can propagate across tile seams before cropping to the requested tile |

**When to use each:**

- **Boundary** is best for realistic coastal inundation (ocean reaches land via the coast).
- **None** is useful for seeing every low-lying area, regardless of ocean connectivity.
- **3x3 Mosaic** is helpful at tile boundaries where connectivity appears to be cut off.

#### Water Mask

| Option | Description |
|--------|-------------|
| **None** (default) | No permanent-water filtering |
| **Raster (if configured)** | Suppresses the flood overlay on pixels already classified as open water — requires a water mask raster to be configured server-side (`WATER_MASK_RASTER`) |

---

### Region and Analysis

Below the advanced section the panel lists the current map bounds (longitude, latitude, zoom).
The analysis re-runs automatically shortly after you pan, zoom, or change a setting.

Click **Run Analysis for Current View** to re-query the backend immediately; it cancels any
request still in flight. While a request is running the button reads **Analyzing…** and is
disabled.

> **Note:** If the view spans more than 40° of latitude or longitude, analysis is skipped and
> the panel shows *"View is too broad. Zoom in to analyze flooding."*

---

### Exposure Over Time

![Exposure over time chart](images/sidebar-population-trend.png)

Click **Show trend over time** to open a bar chart of estimated population affected in the
current view for every decade from 2030 to 2150, under the selected scenario and projection
range. The bar for the selected year is highlighted, and its value is shown above the chart.
Hover a bar to see the exact number. Click **Hide trend** to close it.

---

## Readout

![Control panel and readout](images/sidebar-effective-slr.png)

The readout card sits below the control panel once the backend has answered.

### Sea Level Rise at Center

![Sea level rise readout](images/sidebar-effective-slr-detail.png)

- **Sea level rise** — the water level (meters) at the map center: the IPCC AR6 projection,
  plus land motion when the **Land Motion** switch is on.
- **Source line** — whether the *regional* dataset or the *global mean* fallback was used, the
  selected percentile, and "incl. land motion (GNSS + GIA)", "incl. land motion (GIA)" or
  "excl. land motion". Under the switch, a note says which source applies at the map center, plus
  any caveat: land motion over 0.5 m, uplift near melting ice, or an earthquake zone where GNSS
  stations were left out.

### Region Stats

![Region stats in the readout](images/sidebar-stats.png)

After the backend analyzes the current view, the readout adds:

| Stat | Meaning |
|------|---------|
| **Est. population affected** | Sum of WorldPop 2020 population in flooded pixels |
| **Flood area** | Percentage of valid elevation pixels in the view below the threshold |
| **Elevation** | Min–max elevation (meters) across the view |
| **Tiles** | Number of 1°×1° DEM tiles that intersect the view |

---

## Sharing a View

Click **Share** (top-right) to open a dialog with a link and a QR code for the current view.
Click **Copy** to copy the link. Anyone opening it lands on the same location, zoom, scenario,
year, projection range, flood spread mode, and water mask.

The browser address bar is kept in sync as you explore, so you can also bookmark or copy the
URL directly, e.g. `?s=ssp245&y=2100&p=50&c=boundary&w=none&lat=25.76&lon=-80.20&z=11.00`.

---

## Map Canvas

### Basemap

The map uses the **Esri World Imagery** satellite tile layer with **Esri Boundaries & Places**
label overlay. Both are loaded from Esri's public ArcGIS REST tile services.

### Flood Overlay

Semi-transparent blue pixels mark areas the backend identifies as below the projected sea
level. The overlay is a live raster tile layer — every tile request passes the current
scenario, year, percentile, flood spread mode, and water mask as query parameters. The
**Flood Risk** legend in the bottom-right corner shows the overlay color.

Tiles are cached server-side (LRU in-memory + optional Redis, plus the gateway's tile cache)
so repeated views of the same area are fast.

### City Markers

![City markers with Miami popup](images/map-city-markers.png)

Red pin markers are placed at the five story locations. Click any marker to open a popup
with a short description of the place's flood risk context.

### Developer Status Overlay

When running the Vite dev server (`npm run dev`), a small overlay in the top-left corner of
the map shows the analysis state and last request timing:

```
Analyzing…    Tiles: 4
Last: 312ms (status 200)
```

Green text = successful response; red text = error. It is not shown in production builds.

---

## Start Story Button

Click **Start Story** (top-right) to enter [Story Mode](Story-Mode). The control panel is
hidden and a story panel appears on the left.

Click **Exit Story** (or the **×** on the story panel) to return to the interactive map. The
scenario, year, and projection range of the last story you viewed stay selected.

---

## Mobile Layout

On screens narrower than 768 px the controls move into a bottom sheet, the sea level and
exposure values appear in a compact chip at the top-left of the map, and **Start Story** sits
at the top of the sheet.

---

## Attribution

The bottom-left of the map lists all data source attributions with links:
Esri, DiluviumDEM, IPCC AR6 WG1, WorldPop, and MapLibre GL JS.
