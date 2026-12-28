+++
title = "VEX V5RC Competition Robot: Push Back"
description = "Full-assembly mechanical design, CAD modeling, and prototyping of a multi-level scoring and double-park competition robot in Fusion 360."
weight = 2
+++

<a href="/projects/" style="float: right; font-size: 0.875rem; margin:0;">← Back to Projects</a>

<div style="display: grid; grid-template-columns: 1.15fr 1fr; gap: 1rem; align-items: center; width: 100%;">
    <img src="/img/thumbnails/robot.gif" alt="Full Robot CAD Render vs. Physical Build" style="display: block; width: 100%; height: auto; max-height: 360px; object-fit: contain; margin: auto;">
    <video controls autoplay loop muted playsinline preload="metadata" style="display: block; width: 100%; height: auto; max-height: 360px; aspect-ratio: 16 / 9; object-fit: contain; margin: auto;">
        <source src="/img/projects/vex/auton.mp4">
    </video>
</div>

<small>VEX V5 Robotics Competition (2025–2026 Season)<br>Team Captain / Lead Mechanical & CAD Designer<br>2025 - 2026</small>

Designed, modeled in Fusion 360, and fabricated a competition robot for the 2025–2026 VEX V5RC _Push Back_ season. Featuring a 6-motor drivetrain, a reversible 5-roller multi-level scoring system, a pneumatic goal auto-aligner, and a novel preload-assisted double-park mechanism, the robot qualified for the State Championship—marking only the second qualification in school history.

## Problem & Constraints

• **Game Objectives:** Rapidly intake, store, and score game blocks across three vertical goal tiers (low, medium, and high) while executing a multi-robot elevated park at the end of the match.

• **Competition Envelope & Power Limits:** Strictly constrained to an 18" × 18" × 18" starting footprint, an 88W total motor power cap (allocated as 66W to the drivetrain and 22W to scoring subsystems), and VEX legal pneumatic pressure limits.

• **Structural Durability:** Required a rigid chassis capable of surviving high-speed, full-contact collisions with opposing robots and field perimeter walls without losing drivetrain alignment.

## Key Subsystems & Engineering Trade-offs

### 1. Braced 6-Motor Drivetrain (66W)

<div style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 0.75rem; align-items: center;">
    <img src="/img/projects/vex/dt1.png" alt="Drivetrain CAD assembly 1" style="display: block; width: 100%; height: 260px; object-fit: contain; margin: auto;">
    <img src="/img/projects/vex/dt2.png" alt="Drivetrain CAD assembly 2" style="display: block; width: 100%; height: 260px; object-fit: contain; margin: auto;">
    <img src="/img/projects/vex/dt3.png" alt="Drivetrain CAD assembly 3" style="display: block; width: 100%; height: 260px; object-fit: contain; margin: auto;">
    <img src="/img/projects/vex/dt4.png" alt="Drivetrain CAD assembly 4" style="display: block; width: 100%; height: 260px; object-fit: contain; margin: auto;">
</div>

• **Architecture:** Built a 6-motor (66W) drive base utilizing 600 RPM cartridges stepped down via a **36:48 external gear reduction** to **450 RPM** on 3.25" omni-wheels, achieving a theoretical free speed of **6.38 ft/s** while maintaining high pushing torque.

• **Structural Bracing:** Engineered primary and secondary cross-bracing using aluminum C-channels to resist torsional twisting and shear loads during lateral impacts and wall collisions.

### 2. Dynamic 5-Roller Multi-Level Scoring & Basket System (22W)

<div style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 0.75rem; align-items: center;">
    <img src="/img/projects/vex/r1.png" alt="Drivetrain CAD assembly 1" style="display: block; width: 100%; height: 260px; object-fit: contain; margin: auto;">
    <img src="/img/projects/vex/r2.png" alt="Drivetrain CAD assembly 2" style="display: block; width: 100%; height: 260px; object-fit: contain; margin: auto;">
</div>

• **Mechanism:** Developed an early-season reversible **5-roller rubber-band conveyor** paired with an internal storage basket and top-goal hood. By selectively reversing specific roller stages, the system routes blocks to intake, store, or score across all three goal heights from a single mechanism.

• **Iteration & Tuning:** Iterated roller center-to-center spacing and rubber-band tension extensively in Fusion 360 and physical testing to maintain continuous normal force and friction against blocks, preventing slippage or jamming during high-speed transitions.

### 3. Pneumatic Goal Auto-Aligner

<div style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 0.75rem; align-items: center;">
    <img src="/img/projects/vex/a1.png" alt="Pneumatic Goal Auto-Aligner CAD 1" style="display: block; width: 100%; height: 260px; object-fit: contain; margin: auto;">
    <img src="/img/projects/vex/a2.png" alt="Pneumatic Goal Auto-Aligner CAD 2" style="display: block; width: 100%; height: 260px; object-fit: contain; margin: auto;">
</div>

• **Design:** Fabricated a triangular polycarbonate sandwich guide actuated by a pneumatic cylinder that deploys automatically during high-goal scoring cycles.

• **Function:** Indexes directly against the metal support structure beneath the plastic goal chute, mechanically correcting driver approach angle errors for repeatable high-goal alignment.

### 4. Preload-Assisted Double-Park Mechanism

<div style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 0.75rem; align-items: center;">
    <img src="/img/projects/vex/p1.png" alt="Preload-assisted double-park mechanism photo 1" style="display: block; width: 100%; height: 260px; object-fit: contain; margin: auto;">
    <img src="/img/projects/vex/p2.png" alt="Preload-assisted double-park mechanism photo 2" style="display: block; width: 100%; height: 260px; object-fit: contain; margin: auto;">
    <img src="/img/projects/vex/p3.png" alt="Preload-assisted double-park mechanism photo 3" style="display: block; width: 100%; height: 260px; object-fit: contain; margin: auto;">
    <video controls autoplay loop muted playsinline preload="metadata" style="display: block; width: 100%; height: 260px; object-fit: contain; margin: auto;">
        <source src="/img/projects/vex/pvid.mp4">
    </video>
</div>

• **Challenge:** Achieving a 30-point Double Park requires two robots to contact the elevated park barrier simultaneously without touching the foam field tiles.

• **Novel Solution:** Designed an under-chassis friction clamp to retain the robot's single preload block throughout the match. In the endgame, the robot drives its front onto the park barrier while dual parallel pneumatic pistons eject the preload block directly beneath the rear chassis—propping the back of the robot off the foam tiles to legally satisfy the elevation requirement.

## Results & Engineering Takeaways

• **Performance Metrics:** Delivered a **6.38 ft/s** drive speed with zero frame-induced drivetrain binding across full-contact tournament play, while executing consistent 3-tier scoring and 30-point double parks.

• **Competitive Outcome:** Led CAD, fabrication, and assembly to qualify for the State Championship for the second time in school history (building on a prior first-ever qualification).

• **Future Redesigns:** If rebuilding with what I've learned in freshman mechanical engineering at UIUC, I would run **Finite Element Analysis (FEA)** in Fusion 360 on the chassis under simulated side-impact loads to place C-channel bracing methodically rather than over-building by intuition, and optimize the gear ratio for higher top-end field transit speed.

## Links

[Fusion 360 CAD Renders & Build Gallery↗](https://drive.google.com/drive/folders/1kiHkrkF3919p9sqA5-xzbZ7nvf85xyu2?usp=sharing)
