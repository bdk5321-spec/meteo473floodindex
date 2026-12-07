# meteo473 Flash Flood Index
# **Purpose**
Use for Emergency Alert Services and People in Risk of Flash Flooding/
**Methods**: See 'script.js/index.html'
-----------------------------------------------
# **What does this Index tell you?**
This is a flash flooding index we developed that relies on multiple data points to create a map of potential flash flooding locations.
-----------------------------------------------
**The 5 variables we decided to settle on for this FFTI (Flash flooding threat index) were:**

-*Total precipitation*\
-*Precipitable water*\
-*Water Runoff*\
-*Soil Moisture*\
-*Convective Available Potential Energy*

--------------------------------------------------
**We used the formula *(0.30C_tp+0.30C_pwat+0.20C_watr+0.10C_soilw+0.10C_cape)* where c is a 0-1 contribution and all 5 C's values add up to a total of 1.**

-The most important variables **(*Total precipitation* and *Precipitable water*)** are weighted at 0.30 for its importance in the equation, since they are large contributors for flooding.\
-***Water Runoff*** are weighted at 0.20 due to being important but not heavily recorded in GFS data.\
-***Soil Moisture*** and ***Convective Available Potential Energy*** are weighted the least because though they are important to the data, they have the least amount of impact to the flooding happening.

-----------------------------------------------------
**Why combine these fields?**\
No single field is enough.
High PWAT, for example, is common in summer months, without actual flooding occuring. 
Flash flooding needs heavy rain rates **(*tp*)** + deep moisture **(*PWAT*)** + a land surface that sheds water **(*water runoff, soil moisture*)** + instability to keep rain rates high **(*CAPE*)**.\
A weighted sum of normalized ingredients shows where several of these line up.

This index is hypothetically intended for NWS forecasters, county emergency managers and highway/road crews. If they need a quick screening map 6–48 hours ahead showing where the flash-flood ingredients overlap, our index could potentially be helpful to decide where to message a Flood Watch, pre-position high-water rescue teams, or stage barricades for roads that wash out. The FFTI points to areas for a closer look. 

**It is not a warning, and it does not replace Flash Flood Guidance or radar.**
----------------------------------------------------
# **Website Links and Files** 
The link to the Flash Flood Index is linked below:/
**https://www.meteo.psu.edu/meteo473/fa26/group6/**

**The raw files are:**/
**Index**/
[index.html](https://github.com/user-attachments/files/35985697/index.html)

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>FFTI · Flash Flood Threat Index</title>
  <meta name="description" content="Flash Flood Threat Index (FFTI): a screening map showing where flash-flood ingredients overlap across the lower 48 United States.">

  <!-- Leaflet draws the interactive map; no background tiles, so no keys anywhere -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/leaflet@1.9.4/dist/leaflet.css">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css?v=11">
</head>
<body>

  <!-- ===== Top navigation: buttons that click through every section ===== -->
  <header class="topbar">
    <a href="#tool" class="brand">
      <span class="brand-mark" aria-hidden="true"></span>
      <span>FFTI</span>
    </a>
    <button class="menu-toggle" aria-label="Open menu" aria-expanded="false">☰</button>
    <nav class="nav" aria-label="Sections">
      <button class="nav-btn nav-cta" data-target="tool">FFTI Map</button>
      <button class="nav-btn" data-target="about">What is FFTI?</button>
      <button class="nav-btn" data-target="ingredients">Ingredients</button>
      <button class="nav-btn" data-target="method">Method</button>
      <button class="nav-btn" data-target="limits">Limitations</button>
    </nav>
  </header>

  <main>

    <!-- ===== BANNER ===== -->
    <section id="home" class="hero hero-compact">
      <div class="hero-inner">
        <p class="eyebrow">Meteo 473 · Group 6 · Penn State</p>
        <h1>Flash Flood Threat Index</h1>
        <p class="lede">
          Where do the ingredients for flash flooding line up? Pick any date and any area in the lower 48, or jump to a past
          flash flood, and run the index on NOAA GFS data. How it works is explained below the map.
        </p>
        <div class="hero-scale" aria-hidden="true">
          <span>0 Low</span>
          <div class="scale-bar"></div>
          <span>100 Extreme</span>
        </div>
      </div>
    </section>

    <!-- ===== TOOL ===== -->
    <section id="tool" class="section section-tint">
      <div class="container wide">
        <p class="tool-hint">
          Pick a date, valid time and area, then press <strong>Run FFTI</strong>. Click anywhere on the map for that point's breakdown.
        </p>

        <div class="tool-layout">
          <!-- Controls -->
          <aside class="panel controls">
            <div class="field">
              <label for="dateInput">Date (UTC)</label>
              <div class="date-row">
                <button class="icon-btn" id="prevDay" aria-label="Previous day">‹</button>
                <input type="date" id="dateInput">
                <button class="icon-btn" id="nextDay" aria-label="Next day">›</button>
              </div>
              <input type="range" id="dateSlider" aria-label="Date slider">
              <div class="range-labels"><span id="dateMinLabel"></span><span id="dateMaxLabel"></span></div>
            </div>

            <div class="field">
              <label for="hourSlider">Valid time: <output id="hourOut">00Z</output></label>
              <input type="range" id="hourSlider" min="0" max="23" step="1" value="0">
              <div class="seg" id="stepBtns" aria-label="GFS 6-hour steps">
                <button data-h="0">00Z</button>
                <button data-h="6">06Z</button>
                <button data-h="12">12Z</button>
                <button data-h="18">18Z</button>
              </div>
              <p class="hint">Rain is totaled over the 6 h ending at this time.</p>
            </div>

            <div class="field">
              <label for="regionSelect">Area</label>
              <select id="regionSelect"></select>
            </div>

            <div class="field">
              <label for="resSlider">Grid spacing: <output id="resOut">1.5°</output></label>
              <input type="range" id="resSlider" min="0.25" max="2" step="0.25" value="1.5">
              <p class="hint" id="pointCount"></p>
            </div>

            <button class="btn btn-primary btn-block" id="runBtn">Run FFTI</button>
            <div class="field event-field">
              <label for="eventSelect">Or jump to a past flash flood</label>
              <select id="eventSelect">
                <option value="">Choose an event…</option>
              </select>
            </div>

            <div class="progress" id="progress" hidden>
              <div class="progress-bar"><span id="progressFill"></span></div>
              <p class="hint" id="progressText">Loading…</p>
            </div>
            <p class="status" id="status" role="status"></p>
          </aside>

          <!-- Map -->
          <div class="map-wrap" style="position:relative;min-height:480px;">
            <div id="map" aria-label="FFTI map" style="position:absolute;inset:0;"></div>
            <div class="map-legend" id="mapLegend"></div>
            <div class="map-opacity">
              <label for="opacitySlider">Layer opacity</label>
              <input type="range" id="opacitySlider" min="0.1" max="1" step="0.05" value="0.75">
            </div>
          </div>

          <!-- Results -->
          <aside class="panel results">
            <h3>Run summary</h3>
            <div class="stat-row">
              <div class="stat"><span class="stat-num" id="statMax">–</span><span class="stat-lbl">Max FFTI</span></div>
              <div class="stat"><span class="stat-num" id="statHigh">–</span><span class="stat-lbl">Cells ≥ 60</span></div>
              <div class="stat"><span class="stat-num" id="statCells">–</span><span class="stat-lbl">Land cells</span></div>
            </div>

            <h4>Top hotspots</h4>
            <ol class="hotspots" id="hotspots"><li class="muted">Run the index to see hotspots.</li></ol>

            <h4>Point breakdown</h4>
            <div id="pointPanel" class="point-panel">
              <p class="muted">Click the map to get the index at an exact location.</p>
            </div>

            <button class="btn btn-ghost btn-block small-btn" id="csvBtn" disabled>Download grid as CSV</button>
          </aside>
        </div>
        <button class="next-btn" data-target="about">How the FFTI works ↓</button>
      </div>
    </section>

    <!-- ===== ABOUT ===== -->
    <section id="about" class="section prose">
      <div class="container">
        <h2>What is the FFTI?</h2>
        <p>
          The Flash Flood Threat Index (FFTI) combines five GFS weather and land-surface fields into one score from
          0 to 100. Each field is turned into a 0–1 contribution, weighted by how strongly it drives flash flooding,
          summed, and multiplied by 100. A score of 0 means none of the ingredients are present; 100 means every
          ingredient is at or above its flash-flood threshold at the same place and time.
        </p>
        <p>
          <strong>Why combine fields?</strong> No single field is enough on its own. High precipitable water, for example,
          is common in summer without any flooding. Flash flooding needs heavy rain rates, deep moisture, a land surface
          that sheds water, and instability to keep the rain rates high. The index highlights places where several of
          these ingredients overlap.
        </p>
        <p>
          <strong>Why add instead of multiply?</strong> Our first version multiplied the raw fields, so a single zero
          (for example, CAPE&nbsp;=&nbsp;0) wiped out the threat even under extreme rain. Now each ingredient adds its own
          share. Rain and moisture together make up 60% of the score, so a place can't reach "High" without them.
        </p>

        <h3>Who it's for</h3>
        <ul>
          <li><strong>NWS forecasters</strong>: where to look closer before issuing a Flood Watch</li>
          <li><strong>County emergency managers</strong>: where to pre-position high-water rescue teams</li>
          <li><strong>Highway and road crews</strong>: where to stage barricades for roads that wash out</li>
        </ul>
        <p>The FFTI is designed as a screening tool 6–48 hours ahead.</p>
        <button class="next-btn" data-target="ingredients">Next: the five ingredients ›</button>
      </div>
    </section>

    <!-- ===== INGREDIENTS ===== -->
    <section id="ingredients" class="section prose">
      <div class="container">
        <h2>The five ingredients</h2>

        <div class="ingredient-grid">
          <div class="ingredient">
            <h3>Total precipitation</h3>
            <p>
              Rain in the 6 hours ending at the valid time. This is the direct cause: rain falling faster than the ground can
              absorb it. It gets full credit at 2.0 in or more per 6 h, about the Northeast 6-h Flash Flood Guidance after a wet June.
            </p>
          </div>
          <div class="ingredient">
            <h3>Precipitable water</h3>
            <p>
              The total water vapor in the air column, which is the moisture supply that makes rain efficient. It gets full
              credit at 1.75 in or more. On its own it can cause false alarms, since high precipitable water is common in summer.
            </p>
          </div>
          <div class="ingredient">
            <h3>Water runoff</h3>
            <p>
              How much rain the land surface sheds instead of soaking up. It gets full credit at 1.0 in or more per 6 h.
              Runoff is important, but it isn't heavily recorded in GFS output.
            </p>
          </div>
          <div class="ingredient">
            <h3>Soil moisture</h3>
            <p>
              How saturated the ground already is. The scaling is U-shaped: both saturated soil and baked, water-repellent soil
              raise runoff. It matters, but it has less direct impact than the rain itself.
            </p>
          </div>
          <div class="ingredient">
            <h3>CAPE (Convective Available Potential Energy)</h3>
            <p>
              Instability that supports high rain rates in embedded convection. It gets full credit at 250 J/kg or more and is
              a supporting ingredient.
            </p>
          </div>
        </div>
        <button class="next-btn" data-target="method">Next: how the index is calculated ›</button>
      </div>
    </section>

    <!-- ===== METHOD ===== -->
    <section id="method" class="section prose">
      <div class="container">
        <h2>How the index is calculated</h2>

        <p class="formula formula-box" role="math" aria-label="FFTI equals 100 times the sum of 0.30 C t p, 0.30 C p w a t, 0.20 C w a t r, 0.10 C s o i l w and 0.10 C c a p e">
          FFTI = 100 ( 0.30 C<sub>tp</sub> + 0.30 C<sub>pwat</sub> + 0.20 C<sub>watr</sub> + 0.10 C<sub>soilw</sub> + 0.10 C<sub>cape</sub> )
        </p>
        <p>
          Each C is a 0–1 contribution and the weights sum to 1, so the FFTI runs from 0 to 100.
          It is calculated at every grid point for the chosen valid time.
        </p>

        <div class="table-wrap">
          <table class="norm-table">
            <thead>
              <tr><th>Variable</th><th>Weight</th><th>Field used</th><th>Normalization to a 0–1 contribution</th></tr>
            </thead>
            <tbody id="normTableBody">
              <!-- filled in by the script from the same thresholds the calculation uses -->
            </tbody>
          </table>
        </div>

        <h3>Severity scale</h3>
        <ul class="legend-list" id="methodLegend"><!-- filled in by the script --></ul>

        <h3>How the website gets its data</h3>
        <p>
          In MS2 we read GFS fields from saved NetCDF files downloaded with Herbie. To work for any date and any place, this
          website instead pulls the same NOAA GFS model (global run, no high-resolution blending) into your browser from
          Open-Meteo, a free service that needs no API key. Nothing is stored on this site. Rain is summed over the 6 hours
          ending at the valid time (the same as differencing the accumulated <em>tp</em>). PWAT, CAPE and 0–10&nbsp;cm soil
          moisture are taken at the valid time.
        </p>
        <p>
          Open-Meteo doesn't serve the GFS runoff field (<em>watr</em>), so the site estimates 6-h runoff with the
          SCS curve-number method from the 6-h rain and how wet the soil was beforehand
          (CN&nbsp;60 for dry soil, CN&nbsp;92 for saturated soil). The MS2 runoff thresholds are then applied unchanged.
        </p>
        <p>
          The index is calculated at grid points and then blended smoothly between them on the map. Click any spot for the
          exact value at that location.
        </p>
        <button class="next-btn" data-target="limits">Next: limitations ›</button>
      </div>
    </section>

    <!-- ===== LIMITATIONS ===== -->
    <section id="limits" class="section prose">
      <div class="container">
        <h2>What the FFTI is (and isn't)</h2>
        <p>
          <strong>The FFTI points to areas that deserve a closer look. It is not a warning.</strong>
          It does not replace Flash Flood Guidance, radar, or official National Weather Service products.
          For current warnings, see <a href="https://www.weather.gov" target="_blank" rel="noopener">weather.gov</a>.
        </p>

        <h3>How it did on our case</h3>
        <p>
          Against the July 9–11, 2023 Northeast flash flood, 70% of the cells scoring 60 or higher in the Jul 9 12Z GFS run fell inside
          the area where flash flooding was observed, as did 90% in the Jul 10 00Z run. The Jul 9 run flagged northern New Jersey
          and the lower Hudson Valley about 12 hours before the Flash Flood Emergency. The index found the worst spots well but made
          the event look smaller than it really was.
        </p>

        <h3>Model resolution</h3>
        <p>The 0.25° GFS can't resolve terrain-focused or storm-scale rain, and GFS often misplaces convective rain or underestimates extreme totals. A 6-h total also hides short bursts.</p>

        <h3>Thresholds from one case</h3>
        <p>The thresholds come from forecasting rules of thumb and the July 2023 Northeast case, not a calibration against many flood reports. Terrain slope, urban surfaces and local Flash Flood Guidance aren't included.</p>

        <h3>Rain counted twice</h3>
        <p>Runoff is driven by the same model rain as <em>tp</em>, so a GFS rain error affects both. CAPE's low threshold also lets most of the summer domain score 1.0, so it doesn't discriminate much.</p>
        <button class="next-btn" data-target="tool">Back to the map ↑</button>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container footer-inner">
      <p><strong>FFTI</strong> · Group 6 (Bennett Kavalow Huie &amp; Merlin Libent) · Meteo 473, The Pennsylvania State University</p>
      <p class="muted small">
        Model data: NOAA Global Forecast System (GFS), served by <a href="https://open-meteo.com" target="_blank" rel="noopener">Open-Meteo</a> (CC BY 4.0, no key required).
        State borders from the U.S. Census Bureau via us-atlas. For educational use only. · Version 11
      </p>
    </div>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/leaflet@1.9.4/dist/leaflet.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/topojson-client@3/dist/topojson-client.min.js"></script>
  <script src="script.js?v=10"></script>
  <script>
    // If script.js never ran, say so on the page instead of showing a blank map
    window.addEventListener("load", function () {
      if (!window.FFTIREADY) {
        var el = document.getElementById("status");
        if (el) { el.textContent = "script.js didn't load. Make sure script.js is in the same folder as index.html."; el.className = "status error"; }
      }
    });
  </script>
</body>
</html>
---------------------------------------------------------
**Script**/
[script.js](https://github.com/user-attachments/files/35986179/script.js)
/* =========================================================
   FFTI · Flash Flood Threat Index · client-side engine
   ---------------------------------------------------------
   Port of Group 6's MS2 calculate_index() to JavaScript.
   Everything runs in the visitor's browser:
   1. build a lat/lon grid over the chosen area of the lower 48
   2. download NOAA GFS fields for that grid from Open-Meteo
      (free, no API key, no sign-up)
   3. turn each field into a 0–1 contribution with the MS2 rules
   4. FFTI = 100 (0.30 Ctp + 0.30 Cpwat + 0.20 Cwatr + 0.10 Csoilw + 0.10 Ccape)
   5. draw the map with the MS1 blue risk colormap
   No data files are hosted on the site.
   ========================================================= */
"use strict";

if (typeof L === "undefined") {
  // Leaflet (the map library) didn't load, so nothing else can run
  document.addEventListener("DOMContentLoaded", () => {
    const el = document.getElementById("status");
    if (el) { el.textContent = "The map library (Leaflet) didn't load. Check your internet connection or whether the server blocks cdn.jsdelivr.net."; el.classList.add("error"); }
  });
  throw new Error("Leaflet not loaded");
}

/* ---------- Configuration ---------- */

// Both endpoints are keyless.
const API = {
  forecast: "https://api.open-meteo.com/v1/forecast",
  historical: "https://historical-forecast-api.open-meteo.com/v1/forecast"
};
// Pure NOAA GFS (no RRFS/HRRR blending), same model as our MS1/MS2 Herbie downloads.
// "gfs_seamless" is only a fallback in case a field isn't served for gfs_global.
const MODELS = ["gfs_global", "gfs_seamless"];

// Local name -> Open-Meteo hourly variable name
const FIELDS = {
  precip: "precipitation",                          // mm in the preceding hour
  cape: "cape",                                     // J/kg
  pwat: "total_column_integrated_water_vapour",     // kg/m² (= mm)
  soil: "soil_moisture_0_to_10cm"                   // m³/m³, GFS 0–0.1 m layer (same as MS2 SOILW)
};

const STEPHOURS = 6;              // MS2 thresholds are per 6-h GFS step
const MMPERIN = 25.4;

const WEIGHTS = { tp: 0.30, pwat: 0.30, watr: 0.20, soilw: 0.10, cape: 0.10 };

/* MS2 normalization rules (calculate_index in MS2.ipynb), one function per input.
   Each takes the physical value and returns a 0–1 contribution. NaN/missing -> 0. */
const NORMALIZE = {
  tp(inches) {                       // 6-h precipitation, in
    if (!(inches >= 0.5)) return 0;
    if (inches < 1.0) return ((inches - 0.5) / 0.5) * 0.5;
    if (inches < 2.0) return 0.5 + ((inches - 1.0) / 1.0) * 0.4;
    return 1;
  },
  pwat(inches) {                     // precipitable water, in
    if (!(inches >= 1.0)) return 0;
    if (inches < 1.3) return ((inches - 1.0) / 0.3) * 0.5;
    if (inches < 1.75) return 0.5 + ((inches - 1.3) / 0.44) * 0.4;
    return 1;
  },
  watr(inches) {                     // 6-h runoff, in: linear 0 -> 1 over 0–1.0 in
    if (!(inches > 0)) return 0;
    return Math.min(inches / 1.0, 1);
  },
  soilw(frac) {                      // volumetric fraction, U-shaped
    if (!(frac >= 0)) return 0;
    if (frac < 0.05) return 1;
    if (frac < 0.3) return 1 - (frac - 0.05) / 0.3;
    if (frac < 0.45) return 0.5 + (frac - 0.3) / 0.3;
    return 1;
  },
  cape(jkg) {                        // J/kg
    if (!(jkg >= 200)) return 0;
    if (jkg < 250) return ((jkg - 200) / 49) * 0.99;
    return 1;
  }
};

const INPUTS = {
  tp:    { label: "Total precipitation", unit: "in / 6 h", digits: 2,
           field: "Precipitation summed over the 6 h ending at the valid time",
           rule: "0 below 0.5 in · 0→0.5 from 0.5–1.0 in · 0.5→0.9 from 1.0–2.0 in · 1.0 at ≥ 2.0 in" },
  pwat:  { label: "Precipitable water", unit: "in", digits: 2,
           field: "Total-column water vapour at the valid time",
           rule: "0 below 1.0 in · 0→0.5 from 1.0–1.3 in · 0.5→0.9 from 1.3–1.75 in · 1.0 at ≥ 1.75 in" },
  watr:  { label: "Water runoff", unit: "in / 6 h", digits: 2,
           field: "6-h runoff, estimated from rain and soil wetness (SCS curve number)",
           rule: "Linear 0→1 from 0–1.0 in · 1.0 at ≥ 1.0 in" },
  soilw: { label: "Soil moisture", unit: "m³/m³", digits: 2,
           field: "GFS volumetric soil moisture, 0–10 cm (same layer as MS2), at the valid time",
           rule: "U-shaped: 1.0 below 0.05 (dry, water-repellent) · falls to ~0.17 at 0.30 · 0.5→1.0 from 0.30–0.45 · 1.0 at ≥ 0.45 (saturated)" },
  cape:  { label: "CAPE", unit: "J/kg", digits: 0,
           field: "Convective available potential energy at the valid time",
           rule: "0 below 200 J/kg · 0→0.99 from 200–250 J/kg · 1.0 at ≥ 250 J/kg" }
};

// Runoff estimate: curve number from soil wetness (dry -> saturated)
const CNDRY = 60;
const CNWET = 92;

// MS2 categories (0–100 scale)
const LEVELS = [
  { min: 0,  max: 29,  name: "Low",      meaning: "Moisture and/or heavy rain missing", color: "#C2D6FF", text: "#002369" },
  { min: 30, max: 59,  name: "Elevated", meaning: "Some ingredients overlap; flooding possible in vulnerable terrain or with training storms", color: "#8BAFF7", text: "#002369" },
  { min: 60, max: 79,  name: "High",     meaning: "Heavy rain rate, deep moisture and runoff overlap; flash flooding likely where storms repeat", color: "#1756CF", text: "#ffffff" },
  { min: 80, max: 100, name: "Extreme",  meaning: "Nearly every ingredient maxed out at once", color: "#002369", text: "#ffffff" }
];
// MS1 custom risk colormap (#E8F1FF = little risk -> #001238 = life-threatening)
const RAMP = ["#E8F1FF", "#C2D6FF", "#8BAFF7", "#477FED", "#1756CF", "#083EA6", "#002369", "#001238"];

// Past flash-flood events visitors can jump to (approximate peak valid times, UTC).
// Bounds are [south, west, north, east].
const EVENTS = [
  { name: "Jul 10, 2023 · Hudson Valley / Northeast (our MS2 case)", date: "2023-07-10", hour: 0,  b: [38.5, -80.0, 45.5, -69.5] },
  { name: "Jul 11, 2024 · Vermont (remnants of Beryl)",               date: "2024-07-11", hour: 6,  b: [40.5, -78.5, 46.5, -69.5] },
  { name: "Jul 28, 2022 · Eastern Kentucky",                          date: "2022-07-28", hour: 12, b: [35.0, -88.0, 40.5, -78.5] },
  { name: "Jul 26, 2022 · St. Louis",                                 date: "2022-07-26", hour: 12, b: [35.5, -95.0, 42.0, -85.5] },
  { name: "Apr 13, 2023 · Fort Lauderdale",                           date: "2023-04-13", hour: 0,  b: [24.5, -83.5, 30.0, -78.5] },
  { name: "Sep 27, 2024 · Western North Carolina (Helene)",           date: "2024-09-27", hour: 12, b: [32.0, -86.0, 38.5, -77.0] },
  { name: "Jul 4, 2025 · Texas Hill Country",                         date: "2025-07-04", hour: 12, b: [27.5, -102.5, 33.5, -94.5] }
];

// [south, west, north, east]
const REGIONS = {
  lower48:   { name: "Lower 48 (entire CONUS)",  b: [24.5, -125.0, 49.5, -66.5] },
  northeast: { name: "Northeast",                b: [35.0, -88.0, 46.0, -68.0] },
  pa:        { name: "Pennsylvania",             b: [39.6, -80.6, 42.4, -74.6] },
  southeast: { name: "Southeast",                b: [24.5, -92.0, 37.0, -75.0] },
  midwest:   { name: "Midwest / Great Lakes",    b: [36.0, -98.0, 49.5, -80.0] },
  splains:   { name: "Southern Plains",          b: [25.5, -107.0, 37.2, -93.0] },
  nplains:   { name: "Northern Plains",          b: [40.0, -112.0, 49.2, -95.0] },
  southwest: { name: "Southwest / Four Corners", b: [31.0, -120.0, 42.0, -102.0] },
  westcoast: { name: "West Coast",               b: [32.3, -125.0, 49.2, -114.0] },
  view:      { name: "Current map view",         b: null },
  event:     { name: "Event area",               b: null }
};

// Simplified outline of the lower 48 [lon, lat]: drops ocean, Canada and Mexico cells
const CONUS = [
  [-124.7,48.4],[-123.2,49.0],[-95.2,49.0],[-94.8,49.3],[-89.6,48.0],[-84.5,46.5],[-82.5,45.0],
  [-82.4,43.0],[-79.0,43.3],[-76.5,44.2],[-75.0,45.0],[-71.5,45.0],[-70.0,46.7],[-69.2,47.4],
  [-67.8,47.1],[-67.0,44.8],[-70.0,43.6],[-70.6,42.6],[-70.0,41.7],[-71.9,41.3],[-73.9,40.5],
  [-74.0,39.6],[-75.0,38.8],[-75.9,37.0],[-75.5,35.2],[-76.8,34.6],[-78.5,33.8],[-80.8,32.1],
  [-81.4,30.4],[-80.1,26.9],[-80.4,25.2],[-81.2,25.2],[-81.8,26.6],[-82.8,27.9],[-83.0,29.1],
  [-84.3,29.9],[-86.5,30.4],[-89.4,30.2],[-89.2,29.0],[-90.6,29.1],[-93.8,29.7],[-95.0,29.2],
  [-97.2,27.6],[-97.2,25.9],[-99.1,26.4],[-99.5,27.5],[-101.4,29.8],[-103.0,29.0],[-104.5,29.6],
  [-106.5,31.8],[-108.2,31.8],[-111.0,31.3],[-114.8,32.5],[-117.1,32.5],[-118.5,34.0],
  [-120.6,34.6],[-121.9,36.6],[-122.5,37.8],[-123.8,39.8],[-124.4,42.0],[-124.0,44.5],
  [-124.1,46.3],[-124.7,48.4]
];

const MINDATE = "2022-01-01";     // GFS archive in Open-Meteo starts around here
const FORECASTDAYS = 14;          // how far ahead the date slider goes
const CHUNK = 50;                 // locations per request
const PARALLEL = 3;               // simultaneous requests
const MAXPOINTS = 1500;

/* ---------- State ---------- */

const state = {
  date: null,
  hour: 0,
  region: "lower48",
  res: 1.5,
  cells: [],
  runDate: null,
  runRes: null,
  point: null,
  cache: new Map(),
  abort: null
};

let map, renderer, fieldOverlay = null, roughLand = null, statesGeo = null;

/* ---------- Small helpers ---------- */

const $ = (id) => document.getElementById(id);
const clamp01 = (x) => Math.max(0, Math.min(1, x));
const round = (x, n = 2) => Math.round(x * 10 ** n) / 10 ** n;
const hh = (h) => String(h).padStart(2, "0");
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

function todayUTC() { return new Date().toISOString().slice(0, 10); }
function addDays(iso, n) {
  const d = new Date(iso + "T00:00:00Z");
  d.setUTCDate(d.getUTCDate() + n);
  return d.toISOString().slice(0, 10);
}
function daysBetween(a, b) {
  return Math.round((new Date(b + "T00:00:00Z") - new Date(a + "T00:00:00Z")) / 86400000);
}
function levelFor(v) {
  let lvl = LEVELS[0];
  for (const l of LEVELS) if (Math.round(v) >= l.min) lvl = l;
  return lvl;
}
function hexToRgb(h) { const n = parseInt(h.slice(1), 16); return [(n >> 16) & 255, (n >> 8) & 255, n & 255]; }
const RAMPRGB = RAMP.map(hexToRgb);
function rampRGB(v) {
  const t = clamp01(v / 100) * (RAMPRGB.length - 1);
  const i = Math.min(Math.floor(t), RAMPRGB.length - 2);
  const f = t - i;
  return RAMPRGB[i].map((a, k) => Math.round(a + (RAMPRGB[i + 1][k] - a) * f));
}
function colorFor(v) {
  const t = clamp01(v / 100) * (RAMPRGB.length - 1);
  const i = Math.min(Math.floor(t), RAMPRGB.length - 2);
  const f = t - i;
  const c = RAMPRGB[i].map((a, k) => Math.round(a + (RAMPRGB[i + 1][k] - a) * f));
  return `rgb(${c[0]},${c[1]},${c[2]})`;
}
function fmtLatLon(lat, lon) {
  return `${Math.abs(lat).toFixed(2)}°${lat >= 0 ? "N" : "S"}, ${Math.abs(lon).toFixed(2)}°${lon >= 0 ? "E" : "W"}`;
}
function insideConus(lon, lat) {
  let inside = false;
  for (let i = 0, j = CONUS.length - 1; i < CONUS.length; j = i++) {
    const [xi, yi] = CONUS[i], [xj, yj] = CONUS[j];
    if ((yi > lat) !== (yj > lat) && lon < ((xj - xi) * (lat - yi)) / (yj - yi) + xi) inside = !inside;
  }
  return inside;
}
function setStatus(msg, isError = false) {
  const el = $("status");
  el.textContent = msg;
  el.classList.toggle("error", isError);
}

/* ---------- Grid ---------- */

function regionBounds() {
  if (state.region === "event" && state.eventBounds) return state.eventBounds;
  if (state.region === "view" && map) {
    const b = map.getBounds();
    return [b.getSouth(), b.getWest(), b.getNorth(), b.getEast()];
  }
  return (REGIONS[state.region] || REGIONS.lower48).b;
}

function buildGrid(res) {
  const [s, w, n, e] = regionBounds();
  const pts = [];
  const lat0 = Math.ceil((s - res / 2) / res) * res + res / 2;
  const lon0 = Math.ceil((w - res / 2) / res) * res + res / 2;
  for (let lat = lat0; lat <= n; lat += res) {
    for (let lon = lon0; lon <= e; lon += res) {
      const la = round(lat, 3), lo = round(lon, 3);
      const h = res / 2;
      const near = insideConus(lo, la) || insideConus(lo - h, la) || insideConus(lo + h, la) ||
                   insideConus(lo, la - h) || insideConus(lo, la + h);
      if (near) pts.push({ lat: la, lon: lo });
    }
  }
  return pts;
}

function updatePointCount() {
  const n = buildGrid(state.res).length;
  const el = $("pointCount");
  el.textContent = `${n.toLocaleString()} grid points` + (n > MAXPOINTS ? `: too many, use wider spacing or a smaller area` : "");
  el.style.color = n > MAXPOINTS ? "#b3261e" : "";
  return n;
}

/* ---------- Data download (keyless) ---------- */

function endpointsFor(date) {
  const ago = daysBetween(date, todayUTC());   // positive = past
  return ago <= 60 ? [API.forecast, API.historical] : [API.historical, API.forecast];
}

function buildUrl(base, model, pts, date) {
  const p = new URLSearchParams({
    latitude: pts.map((q) => q.lat).join(","),
    longitude: pts.map((q) => q.lon).join(","),
    hourly: Object.values(FIELDS).join(","),
    models: model,
    start_date: addDays(date, -1),
    end_date: date,
    timezone: "GMT",
    cell_selection: "land"
  });
  return `${base}?${p.toString()}`;
}

async function fetchJson(url, signal) {
  for (let attempt = 0; attempt < 4; attempt++) {
    const r = await fetch(url, { signal });
    if (r.status === 429) {
      setStatus(`Data server is busy. Retrying in ${5 * (attempt + 1)} s…`);
      await sleep(5000 * (attempt + 1));
      continue;
    }
    const body = await r.json().catch(() => null);
    if (!r.ok || !body || body.error) throw new Error((body && body.reason) || `the data server answered HTTP ${r.status}`);
    return body;
  }
  throw new Error("Too many requests right now. Wait a minute and try again.");
}

function unpack(obj) {
  const h = obj.hourly || {};
  const out = { times: h.time || [] };
  for (const [k, name] of Object.entries(FIELDS)) out[k] = h[name] || [];
  return out;
}

async function fetchPoints(pts, date, signal, onProgress) {
  const key = (q) => `${date}|${q.lat}|${q.lon}`;
  const need = pts.filter((q) => !state.cache.has(key(q)));
  const chunks = [];
  for (let i = 0; i < need.length; i += CHUNK) chunks.push(need.slice(i, i + CHUNK));

  let done = pts.length - need.length;
  onProgress(done, pts.length);
  const endpoints = endpointsFor(date);

  async function runChunk(chunk) {
    let lastErr;
    for (const model of MODELS) {
      for (const base of endpoints) {
        try {
          const body = await fetchJson(buildUrl(base, model, chunk, date), signal);
          const list = Array.isArray(body) ? body : [body];
          chunk.forEach((q, i) => state.cache.set(key(q), { ...unpack(list[i] || {}), model }));
          done += chunk.length;
          onProgress(done, pts.length);
          return;
        } catch (err) {
          if (err.name === "AbortError") throw err;
          lastErr = err;
        }
      }
    }
    throw lastErr;
  }

  let next = 0;
  const workers = Array.from({ length: Math.min(PARALLEL, chunks.length) }, async () => {
    while (next < chunks.length) await runChunk(chunks[next++]);
  });
  await Promise.all(workers);
  return pts.map((q) => ({ ...q, data: state.cache.get(key(q)) }));
}

/* ---------- FFTI calculation (MS2 calculate_index) ---------- */

function validIndex(data, date, hour) {
  const i = data.times.indexOf(`${date}T${hh(hour)}:00`);
  return i >= 0 ? i : 24 + hour;
}

function soilAt(data, i) {
  const v = data.soil[i];
  return v != null && isFinite(v) ? v : null;
}

function runoffMm(pmm, soilw) {
  const wet = soilw == null ? 0.5 : clamp01((soilw - 0.10) / (0.45 - 0.10));
  const cn = CNDRY + (CNWET - CNDRY) * wet;
  const S = 25400 / cn - 254;
  const Ia = 0.2 * S;
  return pmm > Ia ? (pmm - Ia) ** 2 / (pmm - Ia + S) : 0;
}

function computeFFTI(data, date, hour) {
  if (!data || !data.times.length) return null;
  const end = validIndex(data, date, hour);
  const start = Math.max(0, end - STEPHOURS + 1);
  const missing = [];

  let tpmm = 0, anyP = false;
  for (let i = start; i <= end; i++) {
    const p = data.precip[i];
    if (p != null) { tpmm += p; anyP = true; }
  }
  if (!anyP) missing.push("tp");

  const pwatmm = data.pwat[end] ?? null;
  const cape = data.cape[end] ?? null;
  const soilw = soilAt(data, end);
  if (pwatmm == null) missing.push("pwat");
  if (cape == null) missing.push("cape");
  if (soilw == null) missing.push("soilw");

  const soilBefore = soilAt(data, Math.max(0, start - 1)) ?? soilw;
  const watrmm = anyP ? runoffMm(tpmm, soilBefore) : null;

  const raw = {
    tp: anyP ? tpmm / MMPERIN : null,
    pwat: pwatmm != null ? pwatmm / MMPERIN : null,
    watr: watrmm != null ? watrmm / MMPERIN : null,
    soilw,
    cape
  };

  const C = {};
  let sum = 0;
  for (const k of Object.keys(WEIGHTS)) {
    C[k] = raw[k] == null ? 0 : NORMALIZE[k](raw[k]);
    sum += WEIGHTS[k] * C[k];
  }
  // Every grid point is already inside the lower-48 outline, so count it as long as any field came back
  const land = anyP || pwatmm != null || cape != null || soilw != null;
  return { ffti: 100 * sum, C, raw, missing, land };
}

/* ---------- Map ---------- */

function initMap() {
  // Give the map box a real height even if the stylesheet fails to load
  const box = $("map");
  if (box.getBoundingClientRect().height < 50) {
    box.style.position = "relative";
    box.style.height = "520px";
  }

  renderer = L.canvas({ padding: 0.3 });
  // Blank map: no background tile service at all, so nothing can ask for a key.
  map = L.map("map", { zoomSnap: 0.25, preferCanvas: true, renderer, attributionControl: false, maxZoom: 10, minZoom: 3 })
    .fitBounds([[24.5, -125], [49.5, -66.5]]);

  // Layers, bottom to top: plain land shape, smooth FFTI field, state borders
  map.createPane("land").style.zIndex = 350;
  map.createPane("borders").style.zIndex = 450;
  map.getPane("borders").style.pointerEvents = "none";

  // Plain US land shape drawn from the outline in this file (always works, even offline)
  roughLand = L.polygon(CONUS.map(([lon, lat]) => [lat, lon]), {
    pane: "land", interactive: false, stroke: true, color: "#9fb3c8", weight: 1, fillColor: "#ffffff", fillOpacity: 1
  }).addTo(map);

  addStateOutlines();
  map.on("click", (e) => queryPoint(e.latlng.lat, e.latlng.lng));
  map.on("moveend", () => { if (state.region === "view") updatePointCount(); });

  // Re-measure once layout settles (fonts, CSS)
  setTimeout(() => map.invalidateSize(), 300);
  window.addEventListener("resize", () => map.invalidateSize());
}

// US state borders from the public us-atlas dataset (Census boundaries), drawn on top of the index
async function addStateOutlines() {
  if (!window.topojson) return;
  try {
    const r = await fetch("https://cdn.jsdelivr.net/npm/us-atlas@3/states-10m.json");
    const us = await r.json();
    const states = topojson.feature(us, us.objects.states);
    // Keep only the lower 48 + DC (drop Alaska, Hawaii and territories)
    const skip = new Set(["02", "15", "60", "66", "69", "72", "78"]);
    statesGeo = { type: "FeatureCollection", features: states.features.filter((f) => !skip.has(String(f.id).padStart(2, "0"))) };

    // Real land shape replaces the rough outline
    L.geoJSON(statesGeo, {
      pane: "land", interactive: false,
      style: { stroke: false, fillColor: "#ffffff", fillOpacity: 1 }
    }).addTo(map);
    if (roughLand) { map.removeLayer(roughLand); roughLand = null; }
    if (state.cells.length) drawCells();   // re-trim an existing map to the real coastlines

    L.geoJSON(statesGeo, {
      pane: "borders",
      renderer: L.svg({ pane: "borders" }),
      interactive: false,
      style: { color: "#33475b", weight: 0.8, opacity: 0.7, fill: false }
    }).addTo(map);
  } catch (err) {
    // Outlines are optional; the index still draws without them
  }
}

/* ---------- Smooth field ----------
   The index is calculated at grid points, then blended (bilinear interpolation)
   into an image drawn under the state borders and trimmed to the lower-48 outline. */

const FIELDWIDTH = 900;                 // image width in pixels
const mercY = (lat) => Math.log(Math.tan(Math.PI / 4 + (lat * Math.PI) / 360));
const unMercY = (y) => (Math.atan(Math.sinh(y)) * 180) / Math.PI;

function drawCells() {
  // Index the cells on their regular grid
  const res = state.runRes;
  const lats = state.cells.map((c) => c.lat), lons = state.cells.map((c) => c.lon);
  const lat0 = Math.min(...lats), lon0 = Math.min(...lons);
  const nlat = Math.round((Math.max(...lats) - lat0) / res) + 1;
  const nlon = Math.round((Math.max(...lons) - lon0) / res) + 1;
  const grid = Array.from({ length: nlat }, () => new Array(nlon).fill(null));
  for (const c of state.cells) grid[Math.round((c.lat - lat0) / res)][Math.round((c.lon - lon0) / res)] = c;

  // Image covers the grid plus half a cell on each side
  const s = lat0 - res / 2, n = lat0 + (nlat - 1) * res + res / 2;
  const w = lon0 - res / 2, e = lon0 + (nlon - 1) * res + res / 2;
  const W = FIELDWIDTH;
  const spanX = ((e - w) * Math.PI) / 180;
  const H = Math.max(20, Math.round((W * (mercY(n) - mercY(s))) / spanX));

  // Which pixels are on lower-48 land (computed once per run)
  const pixLat = new Float64Array(H), pixLon = new Float64Array(W);
  for (let x = 0; x < W; x++) pixLon[x] = w + ((x + 0.5) / W) * (e - w);
  for (let y = 0; y < H; y++) pixLat[y] = unMercY(mercY(n) - ((y + 0.5) / H) * (mercY(n) - mercY(s)));
  const mask = landMask(W, H, s, n, w, e, pixLat, pixLon);

  state.field = { grid, lat0, lon0, nlat, nlon, res, W, H, mask, pixLat, pixLon, bounds: [[s, w], [n, e]] };
  restyleCells();
}

// Land mask: real state shapes if they've loaded, otherwise the rough outline in this file
function landMask(W, H, s, n, w, e, pixLat, pixLon) {
  const mask = new Uint8Array(W * H);
  if (statesGeo) {
    const c = document.createElement("canvas");
    c.width = W; c.height = H;
    const ctx = c.getContext("2d");
    const px = (lon) => ((lon - w) / (e - w)) * W;
    const py = (lat) => ((mercY(n) - mercY(lat)) / (mercY(n) - mercY(s))) * H;
    ctx.fillStyle = "#000";
    for (const f of statesGeo.features) {
      const g = f.geometry;
      const polys = g.type === "Polygon" ? [g.coordinates] : g.coordinates;
      for (const poly of polys) {
        ctx.beginPath();
        for (const ring of poly) {
          ring.forEach(([lon, lat], i) => (i ? ctx.lineTo(px(lon), py(lat)) : ctx.moveTo(px(lon), py(lat))));
          ctx.closePath();
        }
        ctx.fill("evenodd");
      }
    }
    const a = ctx.getImageData(0, 0, W, H).data;
    for (let k = 0; k < W * H; k++) mask[k] = a[4 * k + 3] > 0 ? 1 : 0;
  } else {
    for (let y = 0; y < H; y++) for (let x = 0; x < W; x++) mask[y * W + x] = insideConus(pixLon[x], pixLat[y]) ? 1 : 0;
  }
  return mask;
}

// A map layer that shows a <canvas> stretched over a lat/lon box.
// (Like an image overlay, but drawn directly, so no image URLs are needed.)
const CanvasOverlay = L.ImageOverlay.extend({
  _initImage() {
    const el = (this._image = this._url);
    L.DomUtil.addClass(el, "leaflet-image-layer");
    if (this._zoomAnimated) L.DomUtil.addClass(el, "leaflet-zoom-animated");
    el.onselectstart = L.Util.falseFn;
    el.onmousemove = L.Util.falseFn;
    el.style.imageRendering = "auto";
    if (this.options.zIndex != null) this._updateZIndex();
  }
});
const fieldCanvas = document.createElement("canvas");

function renderField() {
  const f = state.field;
  if (!f) return;
  const { grid, lat0, lon0, nlat, nlon, res, W, H, mask, pixLat, pixLon } = f;

  // Grid of index values (NaN where there is no data)
  const val = grid.map((row) => row.map((c) => (c && c.result && c.result.land ? c.result.ffti : NaN)));

  const canvas = fieldCanvas;
  canvas.width = W; canvas.height = H;
  const ctx = canvas.getContext("2d");
  const img = ctx.createImageData(W, H);

  for (let y = 0; y < H; y++) {
    const fi = Math.min(Math.max((pixLat[y] - lat0) / res, 0), nlat - 1);
    const i0 = Math.floor(fi), i1 = Math.min(i0 + 1, nlat - 1), ty = fi - i0;
    for (let x = 0; x < W; x++) {
      const k = y * W + x;
      if (!mask[k]) continue;
      const fj = Math.min(Math.max((pixLon[x] - lon0) / res, 0), nlon - 1);
      const j0 = Math.floor(fj), j1 = Math.min(j0 + 1, nlon - 1), tx = fj - j0;
      // Bilinear blend of the four surrounding grid points, skipping any without data
      let sum = 0, wsum = 0;
      const corners = [[i0, j0, (1 - ty) * (1 - tx)], [i0, j1, (1 - ty) * tx], [i1, j0, ty * (1 - tx)], [i1, j1, ty * tx]];
      for (const [a, b, wt] of corners) {
        const v = val[a][b];
        if (!Number.isNaN(v) && wt > 0) { sum += v * wt; wsum += wt; }
      }
      if (wsum === 0) continue;
      const rgb = rampRGB(sum / wsum);
      img.data[4 * k] = rgb[0]; img.data[4 * k + 1] = rgb[1]; img.data[4 * k + 2] = rgb[2];
      img.data[4 * k + 3] = 255;
    }
  }
  ctx.putImageData(img, 0, 0);

  const op = parseFloat($("opacitySlider").value);
  if (fieldOverlay) {
    fieldOverlay.setBounds(L.latLngBounds(f.bounds));
    fieldOverlay.setOpacity(op);
  } else {
    fieldOverlay = new CanvasOverlay(canvas, f.bounds, { opacity: op, interactive: false }).addTo(map);
  }
}

function restyleCells() {
  for (const c of state.cells) c.result = computeFFTI(c.data, state.runDate, state.hour);
  renderField();
  updateSummary();
}

/* ---------- Results panels ---------- */

function updateSummary() {
  const valid = state.cells.filter((c) => c.result && c.result.land);
  if (!valid.length) return;
  const sorted = [...valid].sort((a, b) => b.result.ffti - a.result.ffti);
  $("statMax").textContent = Math.round(sorted[0].result.ffti);
  $("statHigh").textContent = valid.filter((c) => c.result.ffti >= 60).length;
  $("statCells").textContent = valid.length;

  const list = $("hotspots");
  list.innerHTML = "";
  sorted.slice(0, 5).forEach((c) => {
    const lvl = levelFor(c.result.ffti);
    const li = document.createElement("li");
    const btn = document.createElement("button");
    btn.textContent = `${fmtLatLon(c.lat, c.lon)}: ${Math.round(c.result.ffti)} (${lvl.name})`;
    btn.addEventListener("click", () => {
      map.flyTo([c.lat, c.lon], Math.max(map.getZoom(), 7));
      queryPoint(c.lat, c.lon);
    });
    li.appendChild(btn);
    list.appendChild(li);
  });

  const missing = new Set(valid.flatMap((c) => c.result.missing));
  if (missing.size) {
    setStatus(`Note: ${[...missing].map((k) => INPUTS[k].label).join(", ")} unavailable for some cells, counted as 0.`);
  }
  $("csvBtn").disabled = false;
}

function renderPoint() {
  const p = state.point;
  const panel = $("pointPanel");
  if (!p) return;
  const r = computeFFTI(p.data, p.date, state.hour);
  if (!r) { panel.innerHTML = `<p class="muted">No data at this location.</p>`; return; }
  const lvl = levelFor(r.ffti);

  const rows = Object.keys(WEIGHTS).map((k) => {
    const raw = r.raw[k];
    const rawTxt = raw == null ? "n/a" : `${raw.toFixed(INPUTS[k].digits)} ${INPUTS[k].unit}`;
    const pts = 100 * WEIGHTS[k] * r.C[k];
    return `
      <div class="contrib">
        <div class="contrib-top"><span>${INPUTS[k].label}</span><span>${rawTxt}</span></div>
        <div class="contrib-bar"><span style="width:${(r.C[k] * 100).toFixed(0)}%"></span></div>
        <div class="contrib-top muted small"><span>C = ${r.C[k].toFixed(2)}</span><span>× ${WEIGHTS[k].toFixed(2)} → ${pts.toFixed(1)} pts</span></div>
      </div>`;
  }).join("");

  panel.innerHTML = `
    <p class="muted small">${fmtLatLon(p.lat, p.lon)} · valid ${p.date} ${hh(state.hour)}Z · 6-h step</p>
    <div class="point-head">
      <span class="point-score">${Math.round(r.ffti)}</span>
      <span class="badge" style="background:${lvl.color};color:${lvl.text}">${lvl.name}</span>
    </div>
    <p class="muted small">${lvl.meaning}</p>
    ${rows}
    ${r.land ? "" : `<p class="muted small">No GFS data came back for this point.</p>`}`;

  if (p.marker) p.marker.setLatLng([p.lat, p.lon]);
  else p.marker = L.circleMarker([p.lat, p.lon], { radius: 7, color: "#001238", weight: 2, fillColor: "#fff", fillOpacity: 1 }).addTo(map);
  p.marker.bindTooltip(`FFTI ${Math.round(r.ffti)} · ${lvl.name}`).openTooltip();
}

async function queryPoint(lat, lon) {
  const date = state.runDate || state.date;
  const pt = { lat: round(lat, 3), lon: round(lon, 3) };
  $("pointPanel").innerHTML = `<p class="muted">Loading ${fmtLatLon(pt.lat, pt.lon)}…</p>`;
  try {
    const [res] = await fetchPoints([pt], date, undefined, () => {});
    const oldMarker = state.point && state.point.marker;
    state.point = { ...pt, date, data: res.data, marker: oldMarker };
    renderPoint();
  } catch (err) {
    $("pointPanel").innerHTML = `<p class="status error">Couldn't load this point: ${err.message}</p>`;
  }
}

/* ---------- Run ---------- */

async function run() {
  const n = updatePointCount();
  if (n === 0) { setStatus("No lower-48 land points in this area. Try another area.", true); return; }
  if (n > MAXPOINTS) { setStatus(`That's ${n} points. Increase the grid spacing or choose a smaller area.`, true); return; }
  if (daysBetween(todayUTC(), state.date) > 15) { setStatus("GFS forecasts only go about 16 days ahead. Pick an earlier date.", true); return; }
  if (state.date < MINDATE) { setStatus(`The archive starts around ${MINDATE}. Pick a later date.`, true); return; }

  if (state.abort) state.abort.abort();
  state.abort = new AbortController();

  const pts = buildGrid(state.res);
  $("runBtn").disabled = true;
  $("progress").hidden = false;
  setStatus("");

  try {
    const cells = await fetchPoints(pts, state.date, state.abort.signal, (d, total) => {
      $("progressFill").style.width = `${(100 * d) / total}%`;
      $("progressText").textContent = `Downloading GFS data: ${d} / ${total} points`;
    });
    state.cells = cells;
    state.runDate = state.date;
    state.runRes = state.res;
    map.invalidateSize();
    setStatus(`Done: valid ${state.runDate} ${hh(state.hour)}Z. Drag the valid-time slider to step through the day.`);
    drawCells();
    if (state.region !== "view") {
      const [s, w, nn, e] = regionBounds();
      map.fitBounds([[s, w], [nn, e]]);
    }
    if (state.point) queryPoint(state.point.lat, state.point.lon);
  } catch (err) {
    if (err.name !== "AbortError") {
      setStatus(`Couldn't load GFS data: ${err.message}`, true);
      $("hotspots").innerHTML = `<li class="muted">No data loaded. See the message under the Run button.</li>`;
    }
  } finally {
    $("runBtn").disabled = false;
    $("progress").hidden = true;
  }
}

function downloadCsv() {
  const keys = Object.keys(WEIGHTS);
  const head = ["lat", "lon", ...keys.map((k) => `${k} (${INPUTS[k].unit})`), ...keys.map((k) => `C${k}`), "FFTI", "category"];
  const lines = [head.join(",")];
  for (const c of state.cells) {
    const r = c.result;
    if (!r || !r.land) continue;
    lines.push([
      c.lat, c.lon,
      ...keys.map((k) => (r.raw[k] == null ? "" : round(r.raw[k], 3))),
      ...keys.map((k) => round(r.C[k], 3)),
      round(r.ffti, 1), levelFor(r.ffti).name
    ].join(","));
  }
  const blob = new Blob([lines.join("\n")], { type: "text/csv" });
  const a = document.createElement("a");
  a.href = URL.createObjectURL(blob);
  a.download = `ffti-${state.runDate}-${hh(state.hour)}z.csv`;
  a.click();
  URL.revokeObjectURL(a.href);
}

/* ---------- Controls ---------- */

function setDate(iso) {
  const max = addDays(todayUTC(), FORECASTDAYS);
  if (iso < MINDATE) iso = MINDATE;
  if (iso > max) iso = max;
  state.date = iso;
  $("dateInput").value = iso;
  $("dateSlider").value = daysBetween(MINDATE, iso);
}

function setHour(h) {
  state.hour = h;
  $("hourSlider").value = h;
  $("hourOut").textContent = `${hh(h)}Z`;
}

function setRes(r) {
  state.res = r;
  $("resSlider").value = r;
  $("resOut").textContent = `${r.toFixed(2).replace(/0$/, "")}°`;
  updatePointCount();
}

function refreshFromCache() {
  if (state.cells.length) {
    setStatus(`Showing valid ${state.runDate} ${hh(state.hour)}Z`);
    restyleCells();
  }
  if (state.point) renderPoint();
}

function initControls() {
  const max = addDays(todayUTC(), FORECASTDAYS);
  const ds = $("dateSlider");
  ds.min = 0;
  ds.max = daysBetween(MINDATE, max);
  $("dateMinLabel").textContent = MINDATE;
  $("dateMaxLabel").textContent = max;
  $("dateInput").min = MINDATE;
  $("dateInput").max = max;

  const sel = $("regionSelect");
  for (const [k, r] of Object.entries(REGIONS)) sel.add(new Option(r.name, k));
  sel.value = state.region;
  sel.options[sel.options.length - 1].hidden = true;   // "Event area" only shows when an event is picked

  const ev = $("eventSelect");
  EVENTS.forEach((e, i) => ev.add(new Option(e.name, String(i))));

  setDate(todayUTC());
  setHour(Math.floor(new Date().getUTCHours() / 6) * 6);
  setRes(state.res);

  $("dateInput").addEventListener("change", (e) => e.target.value && setDate(e.target.value));
  ds.addEventListener("input", (e) => setDate(addDays(MINDATE, +e.target.value)));
  $("prevDay").addEventListener("click", () => setDate(addDays(state.date, -1)));
  $("nextDay").addEventListener("click", () => setDate(addDays(state.date, 1)));

  $("hourSlider").addEventListener("input", (e) => { setHour(+e.target.value); refreshFromCache(); });
  document.querySelectorAll("#stepBtns button").forEach((b) =>
    b.addEventListener("click", () => { setHour(+b.dataset.h); refreshFromCache(); }));

  sel.addEventListener("change", (e) => { state.region = e.target.value; ev.value = ""; updatePointCount(); });
  $("resSlider").addEventListener("input", (e) => setRes(+e.target.value));
  $("opacitySlider").addEventListener("input", (e) => { if (fieldOverlay) fieldOverlay.setOpacity(+e.target.value); });

  $("runBtn").addEventListener("click", run);
  $("csvBtn").addEventListener("click", downloadCsv);

  // Jump to a past flash-flood event: sets date, time and area, then runs
  ev.addEventListener("change", () => {
    const e = EVENTS[+ev.value];
    if (!e) return;
    setDate(e.date);
    setHour(e.hour);
    state.eventBounds = e.b;
    state.region = "event";
    sel.options[sel.options.length - 1].hidden = false;
    sel.value = "event";
    setRes(0.5);
    run();
  });
}

/* ---------- Content generated from the config ---------- */

function fillMethodContent() {
  $("normTableBody").innerHTML = Object.keys(WEIGHTS).map((k) => {
    const s = INPUTS[k];
    return `<tr><td><strong>${s.label}</strong></td><td>${WEIGHTS[k].toFixed(2)}</td><td>${s.field}</td><td>${s.rule}</td></tr>`;
  }).join("");

  $("methodLegend").innerHTML = LEVELS.map((l) =>
    `<li><span class="swatch" style="background:${l.color}"></span><span><strong>${l.min}–${l.max} ${l.name}</strong><br><span class="muted small">${l.meaning}</span></span></li>`).join("");

  $("mapLegend").innerHTML = `
    <strong>FFTI (0–100)</strong>
    <div class="legend-bar"></div>
    <div class="legend-ticks"><span>0</span><span>30</span><span>60</span><span>80</span><span>100</span></div>
    <div class="legend-ticks legend-names"><span>Low</span><span>Elevated</span><span>High</span><span>Extreme</span></div>`;
}

/* ---------- Navigation ---------- */

function initNav() {
  const nav = document.querySelector(".nav");
  const toggle = document.querySelector(".menu-toggle");

  document.querySelectorAll("[data-target]").forEach((btn) =>
    btn.addEventListener("click", () => {
      document.getElementById(btn.dataset.target).scrollIntoView({ behavior: "smooth" });
      nav.classList.remove("open");
      toggle.setAttribute("aria-expanded", "false");
    }));

  toggle.addEventListener("click", () => {
    const open = nav.classList.toggle("open");
    toggle.setAttribute("aria-expanded", String(open));
  });

  const navBtns = document.querySelectorAll(".nav-btn");
  const io = new IntersectionObserver((entries) => {
    entries.forEach((en) => {
      if (en.isIntersecting) navBtns.forEach((b) => b.classList.toggle("active", b.dataset.target === en.target.id));
    });
  }, { rootMargin: "-45% 0px -50% 0px" });
  document.querySelectorAll("main section").forEach((s) => io.observe(s));

}

/* ---------- Start ---------- */

// Show any script error under the Run button so problems are visible without the browser console
window.addEventListener("error", (e) => {
  const el = document.getElementById("status");
  if (el) { el.textContent = `Page error: ${e.message}`; el.classList.add("error"); }
});
window.addEventListener("unhandledrejection", (e) => {
  const el = document.getElementById("status");
  if (el) { el.textContent = `Page error: ${e.reason && e.reason.message ? e.reason.message : e.reason}`; el.classList.add("error"); }
});

function start() {
  window.FFTIREADY = true;
  fillMethodContent();
  initNav();
  initMap();
  initControls();
}
if (document.readyState === "loading") document.addEventListener("DOMContentLoaded", start);
else start();
---------------------------------------------
**Style**/
[styles.css](https://github.com/user-attachments/files/35986335/styles.css)
/* =========================================================
   FFTI · Flash Flood Threat Index · stylesheet
   ========================================================= */

:root {
  /* FFTI blue severity scale: our MS1 custom risk colormap
     (#E8F1FF = little risk, #001238 = life-threatening flash floods) */
  --ffti-0: #E8F1FF;
  --ffti-1: #C2D6FF;   /* Low      0–29   */
  --ffti-2: #8BAFF7;   /* Elevated 30–59  */
  --ffti-3: #477FED;
  --ffti-4: #1756CF;   /* High     60–79  */
  --ffti-5: #083EA6;
  --ffti-6: #002369;   /* Extreme  80–100 */
  --ffti-7: #001238;

  --ink: #0f1d2e;
  --ink-soft: #46586d;
  --muted: #6b7d91;
  --line: #dbe5ef;
  --bg: #ffffff;
  --bg-tint: #f3f8fc;
  --accent: #1756CF;
  --accent-dark: #002369;
  --radius: 14px;
  --shadow: 0 6px 24px rgba(10, 42, 94, 0.08);
  --topbar-h: 64px;

  /* Hero background: faint rain streaks. Swap in your own photo here, e.g.
     --hero-image: url("images/storm.jpg");                       */
  --hero-image: repeating-linear-gradient(110deg, rgba(255,255,255,0.06) 0 2px, transparent 2px 22px);
}

*,
*::before,
*::after { box-sizing: border-box; }

html { scroll-behavior: smooth; scroll-padding-top: var(--topbar-h); }

body {
  margin: 0;
  font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  color: var(--ink);
  background: var(--bg);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}

h1, h2, h3, h4 { line-height: 1.2; margin: 0 0 0.6em; }
h2 { font-size: clamp(1.7rem, 3vw, 2.4rem); font-weight: 800; letter-spacing: -0.02em; }
h3 { font-size: 1.1rem; font-weight: 700; }
h4 { font-size: 0.85rem; text-transform: uppercase; letter-spacing: 0.08em; color: var(--muted); margin-top: 1.4em; }
p  { margin: 0 0 1em; }
a  { color: var(--accent); }

.muted  { color: var(--muted); }
.small  { font-size: 0.85rem; }
.center { text-align: center; }

/* ---------- Buttons ---------- */
button { font: inherit; cursor: pointer; }

.btn {
  display: inline-flex; align-items: center; justify-content: center; gap: 0.5em;
  padding: 0.8em 1.5em;
  border-radius: 999px;
  border: 2px solid transparent;
  font-weight: 600;
  transition: transform 0.15s ease, background 0.2s ease, box-shadow 0.2s ease;
}
.btn:hover  { transform: translateY(-1px); }
.btn:active { transform: translateY(0); }
.btn:disabled { opacity: 0.5; cursor: not-allowed; transform: none; }
.btn-primary { background: var(--accent); color: #fff; box-shadow: 0 4px 14px rgba(31, 109, 179, 0.35); }
.btn-primary:hover { background: var(--accent-dark); }
.btn-ghost { background: transparent; color: var(--accent); border-color: currentColor; }
.hero .btn-ghost { color: #fff; }
.btn-block { width: 100%; }
.small-btn { padding: 0.55em 1em; font-size: 0.88rem; margin-top: 0.6rem; }

.next-btn {
  display: block;
  margin: 3rem auto 0;
  background: none;
  border: none;
  color: var(--accent);
  font-weight: 600;
  padding: 0.6em 1em;
  border-radius: 8px;
}
.next-btn:hover { background: rgba(31, 109, 179, 0.08); }

/* ---------- Top bar ---------- */
.topbar {
  position: sticky; top: 0; z-index: 1000;
  height: var(--topbar-h);
  display: flex; align-items: center; justify-content: space-between;
  padding: 0 clamp(1rem, 4vw, 2.5rem);
  background: rgba(255, 255, 255, 0.92);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--line);
}
.brand {
  display: flex; align-items: center; gap: 0.6rem;
  font-weight: 800; font-size: 1.2rem; letter-spacing: 0.04em;
  color: var(--accent-dark); text-decoration: none;
}
.brand-mark {
  width: 26px; height: 26px; border-radius: 50% 50% 50% 0;
  transform: rotate(-45deg);
  background: linear-gradient(135deg, var(--ffti-2), var(--ffti-6));
}
.nav { display: flex; gap: 0.25rem; }
.nav-btn {
  background: none; border: none;
  padding: 0.5em 0.9em; border-radius: 999px;
  color: var(--ink-soft); font-weight: 500; font-size: 0.93rem;
  transition: background 0.2s, color 0.2s;
}
.nav-btn:hover { background: var(--bg-tint); color: var(--ink); }
.nav-btn.active { background: var(--ffti-0); color: var(--accent-dark); font-weight: 600; }
.nav-btn.nav-cta { background: var(--accent); color: #fff; }
.nav-btn.nav-cta:hover,
.nav-btn.nav-cta.active { background: var(--accent-dark); color: #fff; }
.menu-toggle { display: none; background: none; border: none; font-size: 1.5rem; color: var(--ink); }


/* ---------- Hero ---------- */
.hero {
  min-height: calc(100vh - var(--topbar-h));
  display: flex; align-items: center;
  padding: 4rem clamp(1.25rem, 6vw, 5rem);
  color: #fff;
  background-image:
    radial-gradient(ellipse at 20% 0%, rgba(94, 164, 218, 0.55), transparent 55%),
    radial-gradient(ellipse at 90% 100%, rgba(0, 18, 56, 0.9), transparent 60%),
    var(--hero-image),
    linear-gradient(160deg, #0d3a8c 0%, #002369 55%, #001238 100%);
  background-size: cover, cover, auto, cover;
  background-position: center;
}
.hero-inner { max-width: 760px; }
.hero h1 {
  font-size: clamp(2.4rem, 6vw, 4.2rem);
  font-weight: 800; letter-spacing: -0.03em;
  margin-bottom: 0.3em;
}
.hero .eyebrow { color: var(--ffti-1); }
.lede { font-size: clamp(1.05rem, 1.6vw, 1.25rem); color: rgba(255, 255, 255, 0.86); max-width: 620px; }
.hero-actions { display: flex; gap: 1rem; flex-wrap: wrap; margin: 2rem 0 3rem; }
.hero-scale { display: flex; align-items: center; gap: 0.8rem; font-size: 0.8rem; color: rgba(255,255,255,0.75); max-width: 420px; }
.scale-bar,
.legend-bar {
  flex: 1; height: 10px; border-radius: 999px;
  background: linear-gradient(90deg, var(--ffti-0), var(--ffti-1), var(--ffti-2), var(--ffti-3),
                                     var(--ffti-4), var(--ffti-5), var(--ffti-6), var(--ffti-7));
}

/* ---------- Sections ---------- */
.section { padding: clamp(4rem, 9vw, 7rem) clamp(1.25rem, 5vw, 3rem); }
.section-tint { background: var(--bg-tint); }
.container { max-width: 1040px; margin: 0 auto; }
.container.wide { max-width: 1400px; }
.eyebrow {
  font-size: 0.8rem; font-weight: 700;
  letter-spacing: 0.14em; text-transform: uppercase;
  color: var(--accent); margin-bottom: 0.6rem;
}
.section-lede { color: var(--ink-soft); max-width: 760px; margin-bottom: 2rem; }



/* ---------- Method ---------- */
.formula {
  font-family: "Cambria Math", "STIX Two Math", Georgia, serif;
  font-size: clamp(1.05rem, 2.3vw, 1.6rem);
  text-align: center;
  background: #fff;
  border: 1px solid var(--line);
  border-left: 5px solid var(--accent);
  border-radius: var(--radius);
  padding: 1.6rem 1rem;
  margin: 1.5rem 0 0.8rem;
  overflow-x: auto;
  white-space: nowrap;
  box-shadow: var(--shadow);
}
.formula sub { font-size: 0.6em; font-style: italic; }
.table-wrap { overflow-x: auto; margin: 2rem 0; }
.norm-table { width: 100%; border-collapse: collapse; font-size: 0.93rem; background: #fff; border-radius: var(--radius); overflow: hidden; }
.norm-table th, .norm-table td { padding: 0.8rem 1rem; text-align: left; border-bottom: 1px solid var(--line); }
.norm-table th { background: var(--ffti-0); color: var(--accent-dark); font-weight: 600; }
.legend-list { list-style: none; padding: 0; margin: 0; }
.legend-list li { display: flex; align-items: flex-start; gap: 0.7rem; margin-bottom: 0.8rem; font-size: 0.93rem; line-height: 1.4; }
.legend-list .swatch { margin-top: 0.15rem; }
.swatch { width: 26px; height: 16px; border-radius: 4px; border: 1px solid rgba(0,0,0,0.08); flex-shrink: 0; }

/* ---------- Tool ---------- */
.tool-layout {
  display: grid;
  grid-template-columns: 280px 1fr 310px;
  gap: 1.25rem;
  align-items: stretch;
}
.panel {
  background: #fff;
  border: 1px solid var(--line);
  border-radius: var(--radius);
  padding: 1.3rem;
  box-shadow: var(--shadow);
}
.field { margin-bottom: 1.3rem; }
.field label { display: block; font-weight: 600; font-size: 0.88rem; margin-bottom: 0.45rem; }
.field output { color: var(--accent); font-weight: 700; }
input[type="range"] { width: 100%; accent-color: var(--accent); }
input[type="date"],
select {
  width: 100%;
  padding: 0.55em 0.7em;
  border: 1px solid var(--line);
  border-radius: 8px;
  font: inherit; color: var(--ink);
  background: #fff;
}
input[type="date"]:focus,
select:focus { outline: 2px solid var(--ffti-2); outline-offset: 1px; }
.date-row { display: flex; gap: 0.4rem; margin-bottom: 0.5rem; }
.icon-btn {
  width: 38px; flex-shrink: 0;
  border: 1px solid var(--line); border-radius: 8px;
  background: #fff; color: var(--accent); font-size: 1.2rem;
}
.icon-btn:hover { background: var(--ffti-0); }
.range-labels { display: flex; justify-content: space-between; font-size: 0.75rem; color: var(--muted); }
.hint { font-size: 0.8rem; color: var(--muted); margin: 0.4rem 0 0; }

.seg { display: flex; border: 1px solid var(--line); border-radius: 8px; overflow: hidden; }
.seg button { flex: 1; background: #fff; border: none; padding: 0.5em; color: var(--ink-soft); font-weight: 500; }
.seg button + button { border-left: 1px solid var(--line); }
.seg button:hover { background: var(--ffti-0); color: var(--accent-dark); }
.seg button.active { background: var(--accent); color: #fff; }
#stepBtns { margin-top: 0.6rem; }
#stepBtns button { padding: 0.4em; font-size: 0.85rem; }


.progress { margin-top: 1rem; }
.progress-bar { height: 8px; background: var(--ffti-0); border-radius: 999px; overflow: hidden; }
.progress-bar span { display: block; height: 100%; width: 0; background: var(--accent); transition: width 0.2s; }
.status { font-size: 0.85rem; margin: 0.8rem 0 0; color: var(--ink-soft); }
.status.error { color: #b3261e; }

.map-wrap { position: relative; min-height: 560px; border-radius: var(--radius); overflow: hidden; box-shadow: var(--shadow); border: 1px solid var(--line); }
#map { position: absolute; inset: 0; background: #dbe7f3; }
.map-legend,
.map-opacity {
  position: absolute; z-index: 500;
  background: rgba(255, 255, 255, 0.94);
  border-radius: 10px;
  padding: 0.6rem 0.8rem;
  box-shadow: 0 2px 10px rgba(0,0,0,0.12);
  font-size: 0.78rem;
}
.map-legend { left: 12px; bottom: 12px; min-width: 220px; }
.map-legend .legend-bar { height: 12px; margin: 0.3rem 0; }
.map-legend .legend-ticks { display: flex; justify-content: space-between; color: var(--ink-soft); }
.map-legend .legend-names { font-weight: 600; color: var(--accent-dark); margin-top: 0.1rem; }
.map-opacity { right: 12px; bottom: 12px; width: 160px; }
.map-opacity label { font-weight: 600; display: block; margin-bottom: 0.2rem; }

.stat-row { display: grid; grid-template-columns: repeat(3, 1fr); gap: 0.5rem; }
.stat { background: var(--bg-tint); border-radius: 10px; padding: 0.7rem 0.4rem; text-align: center; }
.stat-num { display: block; font-size: 1.35rem; font-weight: 800; color: var(--accent-dark); }
.stat-lbl { font-size: 0.72rem; color: var(--muted); }
.hotspots { padding-left: 1.2rem; margin: 0; font-size: 0.88rem; }
.hotspots li { margin-bottom: 0.35rem; }
.hotspots button { background: none; border: none; padding: 0; color: var(--accent); text-align: left; }
.hotspots button:hover { text-decoration: underline; }

.point-panel { font-size: 0.88rem; }
.point-head { display: flex; align-items: center; gap: 0.7rem; margin-bottom: 0.6rem; }
.badge { padding: 0.25em 0.7em; border-radius: 999px; font-weight: 700; font-size: 0.8rem; }
.point-score { font-size: 1.6rem; font-weight: 800; }
.contrib { margin-bottom: 0.45rem; }
.contrib-top { display: flex; justify-content: space-between; gap: 0.5rem; }
.contrib-bar { height: 6px; background: var(--ffti-0); border-radius: 999px; overflow: hidden; margin-top: 0.15rem; }
.contrib-bar span { display: block; height: 100%; background: var(--accent); }

/* Leaflet popup polish */
.leaflet-container { font-family: inherit; }

/* ---------- Footer ---------- */
.footer { background: var(--accent-dark); color: rgba(255,255,255,0.85); padding: 2.5rem clamp(1.25rem, 5vw, 3rem); }
.footer a { color: var(--ffti-1); }
.footer .muted { color: rgba(255,255,255,0.6); }
.footer-inner p { margin: 0.3rem 0; }

/* ---------- Responsive ---------- */
@media (max-width: 1200px) {
  .tool-layout { grid-template-columns: 280px 1fr; }
  .results { grid-column: 1 / -1; }
}

@media (max-width: 900px) {
  .menu-toggle { display: block; }
  .nav {
    position: absolute; top: var(--topbar-h); left: 0; right: 0;
    flex-direction: column; gap: 0;
    background: #fff; border-bottom: 1px solid var(--line);
    padding: 0.5rem 1rem 1rem;
    display: none;
  }
  .nav.open { display: flex; }
  .nav-btn { text-align: left; padding: 0.8em 1em; }
  .tool-layout { grid-template-columns: 1fr; }
  .map-wrap { min-height: 440px; }
}

@media (max-width: 520px) {
  .hero { padding-top: 3rem; }
  .map-legend { min-width: 0; right: 12px; bottom: 70px; }
  .map-opacity { left: 12px; right: 12px; width: auto; }
}

@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
  * { transition: none !important; }
}

/* ---------- Map-first layout: compact banner above the map ---------- */
.hero-compact {
  min-height: 0;
  padding: clamp(2.2rem, 5vw, 3.5rem) clamp(1.25rem, 5vw, 3rem) clamp(2rem, 4vw, 3rem);
}
.hero-compact .hero-inner { max-width: 1400px; margin: 0 auto; width: 100%; }
.hero-compact h1 { font-size: clamp(2rem, 4.5vw, 3rem); }
.hero-compact .lede { max-width: 760px; margin-bottom: 1.4rem; }
#tool { padding-top: clamp(2rem, 4vw, 3rem); }
.tool-hint { color: var(--ink-soft); margin: 0 0 1.25rem; font-size: 0.95rem; }

.event-field { margin-top: 1rem; margin-bottom: 0; }

/* ---------- Classic layout for the explanation sections ---------- */
.prose { padding: 3rem clamp(1.25rem, 5vw, 3rem); border-top: 1px solid var(--line); background: #fff; }
.prose .container { max-width: 820px; }
.prose h2 { font-size: 1.8rem; margin-bottom: 0.8em; }
.prose h3 { font-size: 1.15rem; margin: 1.6em 0 0.4em; }
.prose p, .prose li { color: var(--ink); font-size: 1rem; }
.prose ul { padding-left: 1.4em; margin: 0 0 1em; }
.prose li { margin-bottom: 0.4em; }
.prose .formula {
  font-family: "Cambria Math", "STIX Two Math", Georgia, serif;
  font-size: clamp(1.05rem, 2.2vw, 1.4rem);
  text-align: center;
  background: none; border: none; box-shadow: none; padding: 0.5rem 0;
  margin: 1rem 0; overflow-x: auto; white-space: nowrap;
}
.prose .norm-table { border: 1px solid var(--line); border-radius: 0; }
.prose .norm-table th { background: #f2f5f8; color: var(--ink); }
.prose .legend-list li { margin-bottom: 0.5rem; }
.prose .next-btn { margin: 2rem 0 0; padding: 0; text-align: left; }
.panel, .map-wrap { box-shadow: none; border-radius: 8px; }

/* ---------- Version 11 additions ---------- */

/* Flood photo behind the map area (file: flood.jpg, same folder as index.html) */
#tool {
  background:
    linear-gradient(rgba(0, 18, 56, 0.45), rgba(0, 18, 56, 0.45)),
    url("nc-storm-surge-2b-ap.jpg") center / cover no-repeat;
}
#tool .tool-hint { color: #fff; text-shadow: 0 1px 3px rgba(0, 0, 0, 0.6); }
#tool .tool-hint strong { color: #fff; }
#tool > .container > .next-btn { color: #fff; text-shadow: 0 1px 3px rgba(0, 0, 0, 0.6); }
#tool > .container > .next-btn:hover { background: rgba(255, 255, 255, 0.15); }

/* The formula, larger and in its own box */
.prose#method .container { max-width: 980px; }
.prose .formula.formula-box {
  font-size: clamp(1.15rem, 2.4vw, 1.65rem);
  white-space: normal;
  line-height: 1.7;
  background: var(--bg-tint);
  border: 1px solid var(--line);
  border-left: 6px solid var(--accent);
  border-radius: 8px;
  padding: 1.8rem 1.25rem;
  margin: 1.5rem 0 1.25rem;
}

/* The five ingredients in boxes */
.ingredient-grid {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1rem;
  margin-top: 1.25rem;
}
.ingredient {
  flex: 0 1 calc((100% - 2rem) / 3);
  min-width: 240px;
  background: #fff;
  border: 1px solid var(--line);
  border-top: 4px solid var(--accent);
  border-radius: 8px;
  padding: 1.1rem 1.2rem;
}
.prose .ingredient h3 { margin: 0 0 0.5em; }
.prose .ingredient p { margin: 0; font-size: 0.95rem; }
.prose#ingredients .container { max-width: 1040px; }
