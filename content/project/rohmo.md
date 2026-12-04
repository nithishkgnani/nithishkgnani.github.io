---
title: "RoHMo.AI: AI Digital Twin Venture Concept for Road Health Monitoring"
date: 2025-05-15
author: "Nithish K Gnani"
tags: [Venture Creation, Smart Infrastructure, EIT Digital, Smart Cities, Business Development]
categories: [Innovation & Entrepreneurship, Smart Cities]
draft: false
---
---
🗺 Location: Polytech Nice Sophia, Université Côte d'Azur, France (EIT Digital Business Development Lab)  
📅 Duration: September 2024 - May 2025  
👥 Team: Alexander Urbina Tanta, Luca Boninsegna, Nithish Krishnabharathi Gnani  
👩‍🏫 Mentored by: [Martino Matijevic](https://www.linkedin.com/in/martinomatijevic/)

---

# Overview

**RoHMo.AI** (Road Health Monitoring with AI) is a venture concept developed during the year-long EIT Digital Business Development Lab (BDL). It addresses a practical pain point for municipalities and highway operators: inspecting aging road networks currently relies on slow manual visual surveys or expensive specialized survey vehicles, leaving maintenance teams reactive and budgets stretched.

Rather than requiring dedicated inspection fleets, RoHMo uses a lightweight **Progressive Web App (PWA)** running on any standard smartphone mounted on a vehicle windshield. During normal driving, the app captures synchronized road video, GPS coordinates, and accelerometer telemetry and streams the raw data directly to a cloud AI/ML pipeline—turning everyday municipal or contractor vehicles into low-friction road-health sensors that feed a 3D digital twin and GIS-linked repair inventory.

---

# Problem & Value Proposition

- **Manual & costly status quo:** Road authorities manage assets with 10–30 year lifespans under tight municipal budgets, yet manual inspections are slow, labor-intensive, and disruptive to traffic.
- **Data disconnect:** Even when road defects (potholes, fading markings, damaged signs) are logged, data is fragmented across spreadsheets rather than tied to a unified spatial asset map.
- **RoHMo's approach:** A Progressive Web App (PWA) captures road imagery and motion telemetry at normal driving speeds, while cloud computer-vision models detect defects, georeference street furniture, and build an actionable 3D digital twin for repair planning.

{{< figure src="/img/rohmo/rohmo-digital-twin-demo.png" width="90%" caption="RoHMo.AI split-view digital twin demo combining street imagery, 3D voxelized reconstruction, and route mapping." >}}

---

# Product & Architecture Concept

- **Edge Data Collection (PWA):** Browser-based mobile capture eliminating custom hardware capex and simplifying deployment across existing municipal or contractor vehicles.
- **Cloud AI & 3D Digital Twin:** Automated defect detection and severity scoring (potholes, cracks, signage) integrated into a GIS dashboard with geospatial playback and structured exports for maintenance teams.
- **User Experience:** Designed mobile onboarding and web dashboard concepts tailored to non-technical road inspectors and municipal asset managers.

{{< rawhtml >}}
<div style="display: flex; gap: 16px; justify-content: center; align-items: flex-start; flex-wrap: wrap;">
  <figure style="flex: 1 1 220px; max-width: 280px; text-align: center; margin: 0;">
    <img src="/img/rohmo/rohmo-app-onboarding.png" alt="RoHMo onboarding and scan tips" style="width: 100%; height: auto;">
    <figcaption style="font-size: 0.9em; margin-top: 6px;">Onboarding &amp; scan guidance</figcaption>
  </figure>
  <figure style="flex: 1 1 220px; max-width: 280px; text-align: center; margin: 0;">
    <img src="/img/rohmo/rohmo-app-profile.png" alt="RoHMo user profile and saved maps" style="width: 100%; height: auto;">
    <figcaption style="font-size: 0.9em; margin-top: 6px;">User profile &amp; saved maps</figcaption>
  </figure>
  <figure style="flex: 1 1 220px; max-width: 280px; text-align: center; margin: 0;">
    <img src="/img/rohmo/rohmo-app-capture.png" alt="RoHMo live road capture view" style="width: 100%; height: auto;">
    <figcaption style="font-size: 0.9em; margin-top: 6px;">Live road-capture interface</figcaption>
  </figure>
</div>
{{< /rawhtml >}}

{{< figure src="/img/rohmo/rohmo-landing-page.png" width="60%" caption="Web platform concept showcasing automated defect detection, georeferencing, and data export." >}}

---

# Business Validation & Go-To-Market

Beyond the technical concept, we validated the commercial viability of RoHMo across European public-sector and highway-concessionaire markets:

- **Stakeholder Validation:** Tested key adoption, smartphone sensor-accuracy, and cost-effectiveness assumptions with road engineers and maintenance stakeholders, benchmarking against existing players such as Roadroid AB, Vialytics, and NIRA Dynamics.
- **Funding & Economics:** Scoped a phased prototype budget targeting European and French public innovation grants (such as Bpifrance and the French Tech Community Fund), paired with a tiered SaaS subscription and data-service model.
- **European B2B / B2G Go-To-Market:** Designed a staged entry starting with pilot proofs-of-concept for French/European highway concessionaires and municipalities before scaling via local partners and EU public procurement channels.

---

<div style="text-align: right"> 
<a href="/projects">Back to Projects 🔗</a>
</div>
