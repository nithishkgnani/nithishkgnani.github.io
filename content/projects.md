---
title: "Projects"
draft: false
---

{{< rawhtml >}}
<hr>
<div style="text-align: justify"> 

<h2 style="text-align: center; margin-top: 20px; margin-bottom: 0;" >Human Robot Interaction</h2>

<div style="display: flex; align-items: center;">
    <div style="flex: 30%;">
        <div class="video-showcase">
        <video autoplay loop muted playsinline class="featured-video">
            <source src="/img/project_tiles/portrait/Teleop_vid_short.mp4" type="video/mp4">
        </video>
        </div>
    </div>
    <div style="flex: 70%;">
        <h4>Designing Tactile Cyber-Physical Systems (TCPS)</h4>
        <ul style="padding-left: 16px;">
            <li>Designed and executed a Tactile Cyber-Physical System (TCPS) connecting a haptic device and a robotic arm for live teleoperation.</li>
            <li>Developed <i>pose correction</i> algorithm that automatically adjusts the pose of a robot while gripping a tool.</li>
            <li>Developed <i>tremor suppression</i> algorithm that suppresses tremors in the robot arm while controlling it using a haptic device.</li>
            <li><a href="/project/tcps/">Detailed project page 🔗</a></li>
        </ul>
    </div>
</div>

<div style="display: flex; align-items: center;">
    <div style="flex: 30%;">
        <img src="/img/social-robotics/user-study-setup.jpg" width=95%>
    </div>
    <div style="flex: 70%;">
        <h4>Embodied Robot and Textual Interfaces for Sign Language Interpretation</h4>
        <ul style="padding-left: 16px;">
            <li>Built paired Furhat robot and text-display interfaces to compare embodied and non-embodied presentation of interpreted ASL content.</li>
            <li>Developed a gesture-based Rock-Paper-Scissors interaction using webcam input and MediaPipe hand landmarks for a controlled active interaction task.</li>
            <li>Conducted a within-subjects user study showing that the robot improved social presence and preference while trust and comprehension remained comparable to text.</li>
            <li><a href="/project/asl-robot-interpreter/">Detailed project page 🔗</a></li>
        </ul>
    </div>
</div>

<div style="display: flex; align-items: center;">
    <div style="flex: 30%;">
        <div style="display: flex; justify-content: center;">
            <img src="/img/project_tiles/landscape/10_fpv.jpg" width=80% style="flex: 0 1 auto;">
        </div>
    </div>
    <div style="flex: 70%;">
        <h4>FPV Goggles</h4>
        <ul style="padding-left: 16px;">
            <li>Designed a first person view goggles which is lightweight and affordable.</li>
            <li>Application: wireless live streaming and recording the doctor's view during a surgery for training.</li>
            <li><a href="/project/fpv-goggles/">Detailed project page 🔗</a></li>
        </ul>
    </div>
</div>
<hr>

<h2 style="text-align: center; margin-top: 20px; margin-bottom: 0;" >Control Systems & Mechatronics</h2>

<div style="display: flex; align-items: center;">
    <div style="flex: 30%;">
        <div style="display: flex; justify-content: center;">
            <img src="/img/balancebot/sigi-robot.jpeg" width=75% style="flex: 0 1 auto;">
        </div>
    </div>
    <div style="flex: 70%;">
        <h4>BalanceBot: Simulink-Based Control Deployment on Hardware</h4>
        <ul style="padding-left: 16px;">
            <li>Modeled a wheeled inverted pendulum robot in MATLAB/Simulink and deployed controllers to Raspberry Pi hardware.</li>
            <li>Designed and evaluated PID, lead-phase, state-feedback and LQR controllers for 1-DOF and 2-DOF balancing configurations.</li>
            <li>Implemented a manually tuned PID controller on hardware and identified practical limits from motor saturation and gearbox backlash.</li>
            <li><a href="/project/balancebot/">Detailed project page 🔗</a></li>
        </ul>
    </div>
</div>

<div style="display: flex; align-items: center;">
    <div style="flex: 30%;">
        <!-- <img src="/img/project_tiles/portrait/CubeSat.png" width=95% > -->
        <div style="display: flex; justify-content: center;">
            <video autoplay loop muted playsinline width="40%" style="flex: 0 1 auto; border-radius: 10px; overflow: hidden; display: block;">
                <source src="/img/project_tiles/portrait/CubeSat-short.mp4" type="video/mp4">
            </video>
        </div>
    </div>
    <div style="flex: 70%;">
        <h4>Yaw control of a CubeSat using reaction wheels</h4>
        <ul style="padding-left: 16px;">
            <li>Designed a suspended CubeSat body and achieved precise control of its yaw using reaction wheels using a manually tuned PID controller.</li>
            <li>Modeled it in Simulink and implemented Model Reference Adaptive Control (MRAC) using the MIT rule and achieved better performance compared to PID control.</li>
            <li><a href="/project/cubesat/">Detailed project page 🔗</a></li>
        </ul>
    </div>
</div>
<hr>

<h2 style="text-align: center; margin-top: 20px; margin-bottom: 0;" >Networks, Wireless & IoT</h2>

<div style="display: flex; align-items: center;">
    <div style="flex: 30%;">
        <img src="/img/project_tiles/portrait/tsn-switch.png" width=95% style="float: left;">
    </div> 
    <div style="flex: 70%;">
        <h4>Time Sensitive Networking (TSN) switch</h4>
        Built IEEE 802.1 TSN-capable ethernet switches using SmartNICs hardware implementation of time synchronization (IEEE 802.1AS), Time Aware Shaper (IEEE 802.1Qbv), and packet duplication/elimination (IEEE 802.1CB). 
        <br><br><b>Novelties</b>:
        <ul style="padding-left: 16px;" >
            <li><i>µTAS</i> - Designed a P4-MicroC-based SmartNIC that offloaded Time-Aware Shaper and achieved 20µs latency between hosts across two switches.</li>
            <li>Implemented packet de-duplication algorithms that ensured 100% and 99.83% packet delivery for two and tweleve streams respectively across two links each with 10% loss.</li>
            <li><i>EdgeP4</i> - Embedding intelligence for <i>pose correction</i> and <i>tremor suppression</i> in P4-programmable edge switches, reducing control loop latency (<100µs) and network load (99% reduction) and demonstrating versatility in algorithm-switching for distinct tasks via P4's match-actions.</li>
            <li><a href="/project/tsn/">Detailed project page 🔗</a></li>
        </ul>
    </div>   
</div>
<!-- <hr> -->

<div style="display: flex; align-items: center;">
    <div style="flex: 30%;">
        <img src="/img/project_tiles/portrait/Acoustic-Localization.jpg" width=95% >
    </div>
    <div style="flex: 70%;">
        <h4>Acoustics Based Localization</h4>
        <ul style="padding-left: 16px;">
            <li>Developed an application to locate multiple wireless edge devices with embedded microphones by using audio signals from speakers. </li>
            <li>Simulated a few localization algorithms using MATLAB. Implemented KNN fingerprinting based localization of the receivers and achieved an accuracy of 98%.</li>
            <li><b>Novelty</b> - Unlike the usual source localization, here, the receivers (mics) are localized when the locations of speakers are known.</li>
            <li><a href="/project/acoustic-localization/">Detailed project page 🔗</a></li>
        </ul>
    </div>
</div>
<!-- <hr> -->

<div style="display: flex; align-items: center;">
    <div style="flex: 30%;">
        <img src="/img/project_tiles/portrait/AIOT.png" width=95% >
    </div>
    <div style="flex: 70%;">
        <h4>Airplane IoT data analytics and management</h4>
        <ul style="padding-left: 16px;">
            <li>Developed machine learning algorithms to classify anomalies and take corrective actions using real-time data generated from sensors from a MATLAB/Simulink model of an aircraft environmental control system. </li>
            <li><b>Novelty</b> - Developed an algorithm that does linear interpolation between non-consecutive data points from time series data to adaptively store data based on a cost function which balances storage space savings and error in reconstruction of data. Achieved 96% savings in storage space.</li>
            <li><a href="/project/aiot/">Detailed project page 🔗</a></li>
        </ul>
    </div>
</div>

<div style="display: flex; align-items: center;">
    <div style="flex: 35%;">
        <!-- <img src="/img/project_tiles/5_AMMAZING.png" > -->
        <iframe width=95% src="https://www.youtube.com/embed/QhCendre_SY" title="5G-AMMAZING-summary" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
    </div>
    <div style="flex: 65%;">
        <h4>5G - AMMAZING</h4>
        <ul style="padding-left: 16px;">
            <li>An end to end 5G mmWave system for infotainment. </li>
            <li><b>Novelty</b> - Data & control plane of a video stream split over 5G and regular Wi-Fi.</li>
            <li>🥇 Won first place and a cash award of $7,200 in 5G Hackathon 2020 by the Government of India with 1100+ participating teams.</li>
            <!-- <li><a href="/project/5g-ammazing/">More details 🔗</a></li> -->
        </ul>
    </div>
</div>

<div style="display: flex; align-items: center;">
    <div style="flex: 35%;">
        <img src="/img/project_tiles/portrait/WLAN-Modelling.png" width=95% >
    </div>
    <div style="flex: 65%;">
        <h4>Wi-Fi Modelling</h4>
        <ul style="padding-left: 16px;">
            <li>Modelling & simulation of IEEE 802.11n & 802.11ac using MATLAB. </li>
            <li>Performance Metrics: throughput, packet error rate & range.</li>
            <li>Implementing Rate Control Algorithms in MATLAB. </li>
            <li><a href="/project/wi-fi-modelling/">Detailed project page 🔗</a></li>
        </ul>
    </div>
</div>
<!-- <hr> -->

<div style="display: flex; align-items: center;">
    <div style="flex: 35%;">
        <img src="/img/project_tiles/portrait/Video-Casting.gif" width=95% >
    </div>
    <div style="flex: 65%;">
        <h4>Video casting</h4>
        <ul style="padding-left: 16px;">
            <li>As 2.4 & 5 GHz Wi-Fi is congested in an aircraft cabin in which 400+ passengers cast media onto seat back displays in close proximity, using IEEE 802.11ad, 60GHz Wi-Fi (Wi-Gig) & 802.11ax (Wi-Fi 6E) was explored.</li>
            <li>MATLAB WLAN Toolbox was used to simulate the physical behavior of Wi-Fi transmissions in a dense environment.</li>
            <li><b>Novelty</b> - Developed an algorithm that dynamically allocates different channels to 400 transmitters such that the packet error ratio is zero (PER = 0).</li>
            <li><a href="/project/video-casting/">Detailed project page 🔗</a></li>
        </ul>
    </div>
</div>
<hr>


<h2 style="text-align: center; margin-top: 20px; margin-bottom: 0;" >Innovation &amp; Venture Creation</h2>

<div style="display: flex; align-items: center;">
    <div style="flex: 30%;">
        <div style="display: flex; justify-content: center;">
            <img src="/img/powerpassport/powerpassport-pitch.jpg" width=80% style="flex: 0 1 auto;">
        </div>
    </div>
    <div style="flex: 70%;">
        <h4>PowerPassport: Battery Health &amp; EU Battery Passport Venture Sprint</h4>
        <ul style="padding-left: 16px;">
            <li>Led a 5-member multidisciplinary team at the EIT Digital Summer School (Aalto University) through a two-week Double Diamond problem-discovery sprint, pivoting from broad energy visualization to the mandatory 2027 EU Battery Passport regulation.</li>
            <li>Formulated a conceptual pitch proposal combining plug-and-play battery diagnostics with a cloud compliance platform, alongside a Business Model Canvas and staged go-to-market roadmap.</li>
            <li>Delivered the final pitch to the jury, earning 🥈 2nd place.</li>
            <li><a href="/project/powerpassport/">Detailed project page 🔗</a></li>
        </ul>
    </div>
</div>

<div style="display: flex; align-items: center;">
    <div style="flex: 30%;">
        <img src="/img/rohmo/rohmo-digital-twin-demo.png" width=95% >
    </div>
    <div style="flex: 70%;">
        <h4>RoHMo.AI: AI Digital Twin Venture Concept for Road Health Monitoring</h4>
        <ul style="padding-left: 16px;">
            <li>Co-developed a venture concept during the EIT Digital Business Development Lab turning windshield-mounted smartphones (PWA) into automated road-inspection sensors feeding a cloud AI 3D digital-twin and GIS repair-planning pipeline.</li>
            <li>Validated adoption and cost assumptions with road-maintenance stakeholders, scoped public-grant prototype funding and tiered SaaS pricing, and designed a European B2B/B2G go-to-market plan.</li>
            <li><a href="/project/rohmo/">Detailed project page 🔗</a></li>
        </ul>
    </div>
</div>
<hr>

<h2 style="text-align: center; margin-top: 20px; margin-bottom: 0;" >Hobbies</h2>

<div style="display: flex; align-items: center;">
    <div style="flex: 40%;">
        <img src="/img/project_tiles/portrait/3D-prints.png" width=95%>
    </div>
    <div style="flex: 60%;">
        <h4>Designing 3D printed products</h4>
        Designing and 3D printing figurines, models and functional products for home and work.<br>
        <a href="/project/3d-prints/">Details on the products developed 🔗</a>
        <br><br><br><br><br>
    </div>
</div>
<!-- <hr> -->

<div style="display: flex; align-items: center;">
    <div style="flex: 40%;">
        <img src="/img/project_tiles/portrait/Nitro-plane.jpg" width=95%>
    </div>
    <div style="flex: 60%;">
        <h4>Building and flying RC planes</h4>
        Built RC planes using balsa wood, biofoam and corrugated plastic sheets, powered by brushless motors and nitro engines. Won flying competitions in Mangalore region. Conducted RC plane building workshops.<br>
        <a href="/project/rc-planes/">Details on the planes built 🔗</a>
        <br><br><br><br><br>
    </div>
</div>

</div>
<hr>

{{< /rawhtml >}}