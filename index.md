---
layout: default
title: Simón Pedro González
---

<div style="display: flex; align-items: flex-start; gap: 20px; flex-wrap: wrap; margin-bottom: 1.5rem;">
  <img src="/profile.png" alt="Simón Pedro González" style="width: 240px; border-radius: 1000px; flex-shrink: 0;" />

  <div style="flex: 1; min-width: 200px;">
    <h1 style="margin: 0 0 0.5rem 0;">Simón Pedro González</h1>
    <p style="margin: 0;">
      Ph.D. Student in Computing (Artificial Intelligence) @ University of Utah, USA<br>
      Fulbright Scholar (2024–26) • M.S. in Computing (AI) (2026) @ University of Utah<br>
      B.S. in Computer Science (2021) @ National University of San Juan, Argentina<br>
    </p>
    <p>
      <b>Contact:</b> &nbsp;
      <b><a href="mailto:simon.g@utah.edu">simon.g@utah.edu</a></b> &nbsp; • &nbsp;
      <b><a href="https://github.com/simonpedrogonzalez" target="_blank">GitHub</a></b> &nbsp; • &nbsp;
      <b><a href="https://www.linkedin.com/in/simon-pedro-gonzalez-70990a21a" target="_blank">LinkedIn</a></b><br>
      <b><a href="/assets/CV.pdf" target="_blank">CV</a></b> &nbsp; • &nbsp;
      <b><a href="/assets/Resume.pdf" target="_blank">Resume</a></b>
    </p>
  </div>
</div>

## About

- I'm a Ph.D. student in Computing (AI) at the University of Utah, advised by <a href="https://users.cs.utah.edu/~jeffp/" target="_blank">Jeff M. Phillips</a>, working on algorithms and machine learning for scientific data.
- My current work focuses on ML-based detection and diagnosis of calibration errors in radio-interferometric data, co-advised by <a href="https://tanmoylaskar.github.io/" target="_blank">Tanmoy Laskar</a> (Physics & Astronomy).
- I'm interested in multidimensional distribution distances, spatial scan statistics, anomaly detection, spatial data analysis, and scalable scientific computing.
- Previously, I developed open-source scientific software for astronomical data analysis, and worked for 5+ years as a software engineer and technical lead at <a href="https://www.linkedin.com/company/bridgenext/" target="_blank">Bridgenext</a> (formerly <a href="https://www.linkedin.com/company/folcode/" target="_blank">Folcode</a>).

## Research

---

<h3 style="margin: 0;">Accelerating Radio Interferometry Error Detection with AI</h3>
<p style="margin: 4px 0 0;">
  Radio telescope data has to be calibrated before it can be turned into images, and calibration errors are often found by hand. We simulate radio-interferometric observations with known, controlled calibration errors, and use the resulting labeled data to train models that detect and classify these errors automatically. Funded by a CosmicAI Seed Grant; poster at the 249th AAS Meeting (Jan 2027).<br>
  <b>Advisors</b>: <b><a href="https://users.cs.utah.edu/~jeffp/" target="_blank">Jeff M. Phillips</a></b> (Kahlert School of Computing) • <b><a href="https://tanmoylaskar.github.io/" target="_blank">Tanmoy Laskar</a></b> (Department of Physics & Astronomy), University of Utah.<br>
  <b>My role</b>: Research Assistant (Jan 2026 – Present).
</p>

---

<h3 style="margin: 0;">Geospatial Intelligence for Reducing Preventable Trauma Deaths</h3>
<p style="margin: 4px 0 0;">
  Trauma patients sometimes die because critical resources, like blood, advanced EMS care, or transport, can't reach them in time, especially in rural areas. This project combines road, traffic, terrain, and EMS data to estimate realistic response times across Utah, and uses a simulation of the EMS system to test where resources should be placed. The first use case is Utah's prehospital blood transfusion program.<br>
  <b>Collaborators</b>: <b><a href="https://medicine.utah.edu/faculty/teresa-maria-bell" target="_blank">Teresa Bell</a></b> • <b><a href="https://users.cs.utah.edu/~jeffp/" target="_blank">Jeff M. Phillips</a></b> • <b><a href="https://faculty.utah.edu/u0918933-XIAOYUE_CATHY_LIU/hm/index.hml" target="_blank">Cathy Liu</a></b> • <b><a href="https://scholar.google.com/citations?user=_vdgwGkAAAAJ&hl=en" target="_blank">Rebecca Richards-Steed</a></b> • <b><a href="https://scholar.google.com/citations?user=heOUDM4AAAAJ&hl=en" target="_blank">Bo Wang</a></b> • <b>Yong Ye</b>, University of Utah.<br>
  <b>My role</b>: Visualization and user interface for the system (Aug 2026 – Present).
</p>

<div style="height: 2.5rem;"></div>

## Research Software Projects

---

<div style="display: flex; align-items: center; margin-bottom: 10px;">
  <img src="/scludam-logo.png" alt="SCLUDAM logo" width="120" style="border-radius: 100px; margin-right: 20px;">
  <div>
    <h3 style="margin: 0;">SCLUDAM – Star CLUster Detection And Membership Estimation</h3>
    <p style="margin: 4px 0 0;">
      <b>SCLUDAM</b> is a Python package for fetching data from GAIA catalogues, detecting star clusters, and estimating cluster membership probabilities. <br>
      <b>Goal</b>: Provide an accessible tool for detecting star clusters and estimating memberships from astrometric data.<br>
      <b>My contribution</b>: Author.
    </p>
  </div>
</div>

<p>
  <b><a href="https://pypi.org/project/scludam/" target="_blank">PyPI Package</a></b> •
  <b><a href="https://simonpedrogonzalez.github.io/scludam-docs/readme.html" target="_blank">Docs</a></b> •
  <b><a href="https://github.com/simonpedrogonzalez/scludam" target="_blank">Repo</a></b> •
  <b><a href="/scludam_maci_english.pdf">Technical Paper</a></b> •
  <b>Featured in <a href="https://ui.adsabs.harvard.edu/abs/2024BAAA...65..102A/abstract" target="_blank">Alejo, González & González. (2024)</a></b>
</p>

---

<div style="display: flex; align-items: center; margin-bottom: 10px;">
  <img src="/raptor-logo.png" alt="raptor-stats logo" width="120" style="border-radius: 100px; margin-right: 20px;">
  <div>
    <h3 style="margin: 0;">raptor-stats – Raptor Zonal Statistics Library</h3>
    <p style="margin: 4px 0 0;">
    <b>raptor-stats</b> is a Python package for computing zonal statistics using Raptor (Raster + Vector) methods, which are more efficient at larger scales than standard raster methods such as masking. You can read more about the different approaches and benchmarks in this <b><a href="/mdml_final_report.pdf"> project report</a></b>.<br>
    <b>Goal</b>: Provide fast zonal statistics methods for large raster and vector files.<br>
    <b>My contribution</b>: Author.
    </p>
  </div>
</div>

<p>
  <b><a href="https://pypi.org/project/raptor-stats/">PyPI Package</a></b> •
  <b><a href="https://simonpedrogonzalez.github.io/raptor-stats-docs/index.html">Docs</a></b> •
  <b><a href="https://github.com/simonpedrogonzalez/raptor-stats">Repo</a></b>
</p>

 ---

<div style="display: flex; align-items: center; margin-bottom: 10px;">
  <img src="/pyscan-logo.png" alt="pyscan-stats logo" width="120" style="border-radius: 100px; margin-right: 20px;">
  <div>
    <h3 style="margin: 0;">pyscan-stats – Spatial Scan Statistics Library</h3>
    <p style="margin: 4px 0 0;">
      <b>pyscan-stats</b> is a Python package based on the  
      <b><a href="https://github.com/michaelmathen/pyscan" target="_blank">pyscan</a></b> wrapper by <b><a href="https://mmath.dev/" target="_blank">Michael Matheny</a></b>,
      providing fast C++ spatial scan statistics for anomaly detection. The algorithms
      were developed by <b><a href="https://users.cs.utah.edu/~jeffp/" target="_blank">Jeff M. Phillips</a></b>, <b><a href="https://mmath.dev/" target="_blank">Michael Matheny</a></b> and collaborators. <br>
      <b>Goal</b>: Make these cool algorithms easier to use and build upon. <br>
      <b>My contribution</b>: &nbsp; Updated for new Python versions &nbsp; • &nbsp; Linux & Mac wheels & packaging &nbsp; • &nbsp; Cleaned and reorganized project &nbsp; • &nbsp; New features: fast grid constructor & area-limited scanning.
    </p>
  </div>
</div>

<p>
  <b><a href="https://pypi.org/project/pyscan-stats/" target="_blank">PyPI Package</a></b> •
  <b><a href="https://mmath.dev/pyscan/" target="_blank">Docs</a></b> •
  <b><a href="https://github.com/simonpedrogonzalez/pyscan" target="_blank">Repo</a></b> •
  <b><a href="https://github.com/simonpedrogonzalez/pyscan-stats-resources" target="_blank">Examples</a></b> •
  <b><a href="/dm_project_poster.pdf"> Data Mining Class Project</a></b>  on Pollution Data Analysis.
</p>

---


<div style="display: flex; align-items: center; margin-bottom: 10px;">
<img src="/solar-explorer-logo.png" alt="solar-explorer logo" width="120" style="border-radius: 100px; margin-right: 20px; background-color: black;">
<div>
    <h3 style="margin: 0;">Solar Explorer</h3>
    <p style="margin: 4px 0 0;">
      A fun D3.js project exploring space missions and planetary data. Built for the 2025 Data Visualization course at the University of Utah — it ended up placing 2nd in the final project showcase!
    </p>
  </div>
</div>
<p>
  <b><a href="https://simonpedrogonzalez.github.io/solar-explorer/" target="_blank">Website</a></b> •
  <b><a href="https://github.com/simonpedrogonzalez/solar-explorer" target="_blank">Repo</a></b>
</p>

---
