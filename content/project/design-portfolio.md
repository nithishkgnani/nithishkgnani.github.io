---
title: "Product, Mechanical & Digi-Physical Design Portfolio"
author: "Nithish K Gnani"
description: "Selected user-centred physical, mechatronic, wearable, enclosure, and digi-physical product builds by Nithish K Gnani."
tags: [Product Design, Mechanical Design, Digi-Physical, CAD, Autodesk Fusion 360, Rapid Prototyping, 3D Printing, Mechatronics]
draft: false
---

A curated selection of physical and digi-physical product builds spanning **user discovery, iterative CAD modeling, Design for Manufacturing and Assembly (DFMA), sensor/PCB integration, and human-in-the-loop validation**.

* **Design Process:** Field observation & user interviews &bull; Iterative CAD & DFMA &bull; Rapid physical prototyping &bull; Physical&ndash;digital integration &bull; User testing
* **Tools &amp; Craft:** Autodesk Fusion 360, Blender, FDM 3D printing, Embedded Sensors/IoT, Python/Web UI, Haptics &amp; ROS2

**Jump to build:**
1. [Sensorized Robotic Gripper Fingers](#1-sensorized-robotic-gripper-fingers)
2. [Surgical FPV Streaming Goggles](#2-surgical-fpv-streaming-goggles)
3. [Digi-Physical Interfaces &amp; User Validation](#3-digi-physical-interfaces--user-validation)
4. [NetFPGA SUME Protective Enclosure](#4-netfpga-sume-protective-enclosure)
5. [Raspberry Pi 4 and Medical Sensor Enclosures](#5-raspberry-pi-4-and-medical-sensor-enclosures)
6. [Nitro-Powered RC Aircraft (1.5 m)](#6-nitro-powered-rc-aircraft-15-m-wingspan)

---

## 1. Sensorized Robotic Gripper Fingers

*Role: Lead CAD &amp; Mechatronics Designer &bull; Tools: Fusion 360, FDM 3D Printing, Custom FSR PCB &bull; Domain: Medtech / Teleoperation*

* **User Need &amp; Objective:** Standard robotic grippers lack tactile sensation, causing operators to crush delicate instruments or drop tools during remote laparoscopic manipulation. Instrumented a commercial Robotiq 2F-85 gripper to measure contact localization and force distribution.
* **Mechanical &amp; Packaging Design:** Reverse-engineered the stock Robotiq fingertip geometry in Fusion 360 and redesigned the internal cavity to house a custom 5&times;3 Force-Sensitive Resistor (FSR) array PCB with flush cable routing and direct mounting compatibility.
* **Digi-Physical Outcome:** Streamed real-time tactile telemetry (acquired via Arduino ADC) to the operator's haptic interface in a 400 km teleoperation testbed, reducing overshoot compared with video-only control without sacrificing mechanical rigidity.

{{< rawhtml >}}
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 14px; margin: 16px 0;">
  <figure style="margin: 0;">
    <div style="height: 240px; display: flex; align-items: center; justify-content: center; background: var(--code-bg); border-radius: 10px; padding: 6px; box-sizing: border-box;">
      <img src="/img/3d-prints/gripper-fingers/a)-CAD-design-of-stock-finger.jpg" alt="CAD design of stock finger" style="max-width: 100%; max-height: 100%; width: auto; height: auto; border-radius: 8px; display: block;">
    </div>
    <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 6px;">CAD model of stock Robotiq finger</figcaption>
  </figure>
  <figure style="margin: 0;">
    <div style="height: 240px; display: flex; align-items: center; justify-content: center; background: var(--code-bg); border-radius: 10px; padding: 6px; box-sizing: border-box;">
      <img src="/img/3d-prints/gripper-fingers/b)-CAD-design-of-custom-fingers-and-sensor-board.jpg" alt="CAD design of custom fingers and sensor board" style="max-width: 100%; max-height: 100%; width: auto; height: auto; border-radius: 8px; display: block;">
    </div>
    <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 6px;">Custom fingers &amp; 5x3 FSR sensor board CAD</figcaption>
  </figure>
  <figure style="margin: 0;">
    <div style="height: 240px; display: flex; align-items: center; justify-content: center; background: var(--code-bg); border-radius: 10px; padding: 6px; box-sizing: border-box;">
      <img src="/img/3d-prints/gripper-fingers/c)-3D-printed-fingers-mounted-on-the-gripper.jpg" alt="3D-printed fingers mounted on the gripper" style="max-width: 100%; max-height: 100%; width: auto; height: auto; border-radius: 8px; display: block;">
    </div>
    <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 6px;">3D-printed fingers mounted on Robotiq 2F-85</figcaption>
  </figure>
</div>
{{< /rawhtml >}}

*Project details:* [Designing Tactile Cyber-Physical Systems](/project/tcps/)

---

## 2. Surgical FPV Streaming Goggles

*Role: Product Designer &amp; Prototyper &bull; Tools: Fusion 360, FDM (PLA), Arduino Nicla Vision &bull; Domain: Medtech Wearable*

* **User Research &amp; Objective:** Scrubbed into a live shoulder arthroscopy inside an operating theatre and interviewed an arthroscopic surgeon to understand workflow friction. Designed a lightweight, affordable first-person-view (FPV) wearable so surgeons can record and stream procedures for training and remote consultation without bulky commercial head-cams.
* **Mechanical, Ergonomic &amp; Digi-Physical Design:**
  * Engineered a modular multi-part spectacle frame in Fusion 360 so intricate sub-components could be reliably printed on an entry-level Creality Ender 3 and snapped or fastened together cleanly.
  * Integrated a 23 &times; 23 mm Arduino Nicla Vision (STM32H747, 2 MP camera) at the nose bridge without obstructing the surgeon's sightline.
  * Added a spring-loaded tilt-adjustment screw for personalized camera pitch, concealed frame wire routing, a physical slide pause/power switch, live Wi-Fi video streaming, and a rear-mounted 5000 mAh counterweight battery for 10+ hours of balanced comfort.
* **Outcome:** Iterated across multiple physical prototypes and validated with Dr. Senthilvelan Rajagopalan (arthroscopic surgeon) as a practical, ergonomic alternative to commercial surgical headsets.

{{< rawhtml >}}
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 14px; margin: 16px 0;">
  <figure style="margin: 0;">
    <div style="height: 240px; display: flex; align-items: center; justify-content: center; background: var(--code-bg); border-radius: 10px; padding: 6px; box-sizing: border-box;">
      <img src="/img/3d-prints/fpv/cad_design.png" alt="FPV Goggles CAD design" style="max-width: 100%; max-height: 100%; width: auto; height: auto; border-radius: 8px; display: block;">
    </div>
    <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 6px;">Modular spectacle frame CAD</figcaption>
  </figure>
  <figure style="margin: 0;">
    <div style="height: 240px; display: flex; align-items: center; justify-content: center; background: var(--code-bg); border-radius: 10px; padding: 6px; box-sizing: border-box;">
      <img src="/img/3d-prints/fpv/goggles.png" alt="Assembled FPV Goggles" style="max-width: 100%; max-height: 100%; width: auto; height: auto; border-radius: 8px; display: block;">
    </div>
    <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 6px;">Assembled frame with Nicla Vision</figcaption>
  </figure>
  <figure style="margin: 0;">
    <div style="height: 240px; display: flex; align-items: center; justify-content: center; background: var(--code-bg); border-radius: 10px; padding: 6px; box-sizing: border-box;">
      <img src="/img/3d-prints/fpv/tilt_adjustment.png" alt="Spring-loaded tilt adjustment mechanism" style="max-width: 100%; max-height: 100%; width: auto; height: auto; border-radius: 8px; display: block;">
    </div>
    <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 6px;">Spring-loaded camera tilt mechanism</figcaption>
  </figure>
</div>
{{< /rawhtml >}}

{{< rawhtml >}}
<video autoplay loop muted playsinline controls style="width: 100%; max-width: 560px; border-radius: 10px; overflow: hidden; display: block; margin: 16px auto;">
    <source src="/img/fpv-goggles/Nicla-specs-02-short.mp4" type="video/mp4">
</video>
{{< /rawhtml >}}

*More details:* [FPV Goggles Project Page](/project/fpv-goggles/)

---

## 3. Digi-Physical Interfaces &amp; User Validation

*Role: Interaction &amp; User-Study Designer &bull; Tools: ROS2, NVIDIA Isaac Sim, Furhat Robot, Python, NASA-TLX &bull; Domain: Human&ndash;Robot Interaction*

* **RoboTwin (Digital-Twin Teleoperation Interface):** Designed and evaluated a dual-digital-twin interface synchronizing a physical UR3 robot and Robotiq gripper with a real-time virtual workspace for safer remote control. Validated in a **17-participant user study** (NASA-TLX workload + trajectory-tracing tasks), reducing operator workload and improving stability under network delay while cutting known-object rendering traffic by 25&times;.
* **Embodied Robot vs. Text UI (Accessible Sign-Language Study):** Designed and ran a **26-participant within-subjects study** comparing a physical social robot (Furhat) against a traditional text GUI for gameplay and American Sign Language (ASL) interpretation. Non-parametric statistical testing showed significantly higher engagement and attention ($p < .001$) while maintaining equivalent comprehension and trust ($p = .763$).

{{< rawhtml >}}
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 14px; margin: 16px 0; align-items: start;">
  <div style="display: flex; flex-direction: column; gap: 10px;">
    <figure style="margin: 0;">
      <div style="aspect-ratio: 4 / 3; width: 100%; overflow: hidden; border-radius: 10px; background: var(--code-bg); display: flex; align-items: center; justify-content: center;">
        <img src="/img/robotwin/RoboTwin-known-real.png" alt="Real physical workspace with known objects" style="width: 100%; height: 100%; object-fit: contain; margin: 0; display: block;">
      </div>
      <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 4px;">Known objects: real environment</figcaption>
    </figure>
    <figure style="margin: 0;">
      <div style="aspect-ratio: 4 / 3; width: 100%; overflow: hidden; border-radius: 10px; background: var(--code-bg); display: flex; align-items: center; justify-content: center;">
        <img src="/img/robotwin/RoboTwin-known-twin.png" alt="RoboTwin digital-twin interface for known objects" style="width: 100%; height: 100%; object-fit: contain; margin: 0; display: block;">
      </div>
      <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 4px;">Known objects: digital twin</figcaption>
    </figure>
  </div>
  <div style="display: flex; flex-direction: column; gap: 10px;">
    <figure style="margin: 0;">
      <div style="aspect-ratio: 4 / 3; width: 100%; overflow: hidden; border-radius: 10px; background: var(--code-bg); display: flex; align-items: center; justify-content: center;">
        <img src="/img/robotwin/RoboTwin-unknown-real.jpg" alt="Real physical workspace with unknown objects" style="width: 100%; height: 100%; object-fit: contain; margin: 0; display: block;">
      </div>
      <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 4px;">Unknown objects: real environment</figcaption>
    </figure>
    <figure style="margin: 0;">
      <div style="aspect-ratio: 4 / 3; width: 100%; overflow: hidden; border-radius: 10px; background: var(--code-bg); display: flex; align-items: center; justify-content: center;">
        <img src="/img/robotwin/RoboTwin-unknown-twin.png" alt="RoboTwin point-cloud discrepancy update for unknown objects" style="width: 100%; height: 100%; object-fit: contain; margin: 0; display: block;">
      </div>
      <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 4px;">Unknown objects: digital twin</figcaption>
    </figure>
  </div>
  <figure style="margin: 0;">
    <div style="aspect-ratio: 4 / 3; width: 100%; overflow: hidden; border-radius: 10px; background: var(--code-bg); display: flex; align-items: center; justify-content: center;">
      <img src="/img/social-robotics/user-study-setup.jpg" alt="Furhat vs Text UI user study setup" style="width: 100%; height: 100%; object-fit: cover; margin: 0; display: block;">
    </div>
    <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 4px;">26-participant Furhat vs. text UI study setup</figcaption>
  </figure>
</div>
{{< /rawhtml >}}

*Project details:* [Designing Tactile Cyber-Physical Systems](/project/tcps/) &bull; [ASL Robot Interpreter Study](/project/asl-robot-interpreter/)

---

## 4. NetFPGA SUME Protective Enclosure

*Role: Mechanical &amp; DFMA Designer &bull; Tools: Fusion 360, FDM 3D Printing &bull; Domain: Industrial / Lab Equipment*

* **Objective:** Protect high-value NetFPGA SUME programmable networking boards from physical, mechanical, and ESD/short-circuit damage during daily lab testbed operation.
* **Design for Manufacturing &amp; Assembly (DFMA):**
  * Modeled from precision measurements of the board and PCIe/peripheral layout in Fusion 360, featuring screw-retained standoffs for quick installation and removal.
  * Exceeded the Ender 3 print-bed footprint, so the enclosure was split into two interlocking halves joined by a structural T-slot joint, eliminating warping and maintaining alignment.
  * Incorporated dedicated port cutouts for power supply, SFP+ optical fiber transceivers, and USB-JTAG, plus elevated protective legs for airflow and benchtop clearance.
* **Outcome:** In continuous daily lab use for over two years with zero board damage.

{{< rawhtml >}}
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 14px; margin: 16px 0;">
  <figure style="margin: 0;">
    <div style="height: 260px; display: flex; align-items: center; justify-content: center; background: var(--code-bg); border-radius: 10px; padding: 6px; box-sizing: border-box;">
      <img src="/img/3d-prints/sume-case/a)-NetFPGA-case-top-view.jpeg" alt="NetFPGA SUME Case Top View" style="max-width: 100%; max-height: 100%; width: auto; height: auto; border-radius: 8px; display: block;">
    </div>
    <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 6px;">Top view with split T-joint assembly</figcaption>
  </figure>
  <figure style="margin: 0;">
    <div style="height: 260px; display: flex; align-items: center; justify-content: center; background: var(--code-bg); border-radius: 10px; padding: 6px; box-sizing: border-box;">
      <img src="/img/3d-prints/sume-case/b)-NetFPGA-case-bottom-view.jpg" alt="NetFPGA SUME Case Bottom View" style="max-width: 100%; max-height: 100%; width: auto; height: auto; border-radius: 8px; display: block;">
    </div>
    <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 6px;">Bottom chassis &amp; mounting bosses</figcaption>
  </figure>
  <figure style="margin: 0;">
    <div style="height: 260px; display: flex; align-items: center; justify-content: center; background: var(--code-bg); border-radius: 10px; padding: 6px; box-sizing: border-box;">
      <img src="/img/3d-prints/sume-case/c)-Standing-on-legs-for-protection.jpg" alt="NetFPGA SUME Case Standing on Legs" style="max-width: 100%; max-height: 100%; width: auto; height: auto; border-radius: 8px; display: block;">
    </div>
    <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 6px;">Elevated legs for clearance &amp; airflow</figcaption>
  </figure>
  <figure style="margin: 0;">
    <div style="height: 260px; display: flex; align-items: center; justify-content: center; background: var(--code-bg); border-radius: 10px; padding: 6px; box-sizing: border-box;">
      <img src="/img/3d-prints/sume-case/d)-Provision-for-connectors.jpeg" alt="NetFPGA SUME Connector Cutouts" style="max-width: 100%; max-height: 100%; width: auto; height: auto; border-radius: 8px; display: block;">
    </div>
    <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 6px;">Cutouts for power, fiber &amp; USB-JTAG</figcaption>
  </figure>
</div>
{{< /rawhtml >}}

---

## 5. Raspberry Pi 4 and Medical Sensor Enclosures

*Role: Enclosure &amp; Packaging Designer &bull; Tools: Fusion 360, FDM 3D Printing &bull; Domain: Diagnostics / Medtech*

* **Objective:** Design compact, ruggedized field housings for a Raspberry Pi 4, a temperature sensor, and a pulse oximeter module deployed in an ambulance-to-hospital patient-telemetry reliability (FRER) demonstration.
* **Design Highlights:** Engineered tight-tolerance enclosures with clean cable egress, sensor-window alignment, and quick mounting access so the compute unit and biomedical sensors functioned as a cohesive, transportable diagnostics kit.

{{< rawhtml >}}
<figure style="margin: 16px auto; max-width: 520px; text-align: center;">
  <img src="/img/3d-prints/sume-case/e)-Cases-for-sensors-and-RPi4.jpg" alt="Custom 3D-printed enclosures for Raspberry Pi 4, temperature sensor, and pulse oximeter" style="width: 100%; border-radius: 8px; display: block;">
  <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 6px;">Custom 3D-printed enclosures for Raspberry Pi 4, temperature sensor, and pulse oximeter.</figcaption>
</figure>
{{< /rawhtml >}}

---

## 6. Nitro-Powered RC Aircraft (1.5 m Wingspan)

*Role: Airframe &amp; Systems Builder &bull; Tools: Corrugated Polymer Fabrication, 4-Channel RC &bull; Domain: Aerospace Prototyping*

* **Objective:** Design, build, and flight-test a stable, high-payload 1.5 m wingspan fixed-wing aircraft powered by a 9 cc internal combustion (nitro methane / methyl alcohol) engine.
* **Airframe &amp; Control Design:**
  * Built from lightweight, impact-resistant corrugated plastic sheets with a clean airfoil profile and structural spar reinforcement.
  * Configured full 4-channel actuation (ailerons, elevator, rudder, and engine throttle), tuned for predictable stability in takeoff, cruise, and landing.
* **Outcome:** Successfully completed multiple stable flight sorties, including fueled takeoff and controlled landing.

{{< rawhtml >}}
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 14px; margin: 16px 0;">
  <figure style="margin: 0;">
    <div style="height: 240px; display: flex; align-items: center; justify-content: center; background: var(--code-bg); border-radius: 10px; padding: 6px; box-sizing: border-box;">
      <img src="/img/rc-planes/Nitro/Nitro-plane.jpg" alt="Nitro RC Plane" style="max-width: 100%; max-height: 100%; width: auto; height: auto; border-radius: 8px; display: block;">
    </div>
    <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 6px;">1.5 m corrugated plastic airframe</figcaption>
  </figure>
  <figure style="margin: 0;">
    <div style="height: 240px; display: flex; align-items: center; justify-content: center; background: var(--code-bg); border-radius: 10px; padding: 6px; box-sizing: border-box;">
      <img src="/img/rc-planes/Nitro/9cc-ic-engine.jpg" alt="9 cc Nitro IC Engine" style="max-width: 100%; max-height: 100%; width: auto; height: auto; border-radius: 8px; display: block;">
    </div>
    <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 6px;">9 cc nitro internal combustion engine</figcaption>
  </figure>
  <figure style="margin: 0;">
    <div style="height: 240px; display: flex; align-items: center; justify-content: center; background: var(--code-bg); border-radius: 10px; padding: 6px; box-sizing: border-box;">
      <img src="/img/rc-planes/Nitro/Ailerons,-elevator,-rudder.jpg" alt="Ailerons, elevator, and rudder control surfaces" style="max-width: 100%; max-height: 100%; width: auto; height: auto; border-radius: 8px; display: block;">
    </div>
    <figcaption style="font-size: 0.85rem; color: var(--text-secondary); margin-top: 6px;">4-channel control surfaces</figcaption>
  </figure>
</div>
{{< /rawhtml >}}

{{< rawhtml >}}
<video controls playsinline style="width: 100%; max-width: 600px; border-radius: 10px; overflow: hidden; display: block; margin: 16px auto;">
    <source src="/img/rc-planes/Nitro/NitroPlaneFlying.mp4" type="video/mp4">
</video>
{{< /rawhtml >}}

*Other planes:* [RC Planes: Nitro Engine Plane](/project/rc-planes/)

---

<div style="display: flex; justify-content: space-between; margin-top: 24px;">
  <a href="/">&larr; Main Portfolio</a>
  <a href="/projects/">All Projects Archive &rarr;</a>
</div>
