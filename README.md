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
The link to the Flash Flood Index is linked below: /
https://www.meteo.psu.edu/meteo473/fa26/group6/
** The raw files are:**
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
