# 🌕 Moon Base and the Artemis Program: A Field Guide

> **Research snapshot: December 22, 2026.** This guide distinguishes completed events, official NASA plans, funded/contracted work, and aspirational targets. Future dates are planning targets, not guarantees. Recheck the official mission pages before using schedule information.
>
> Independent educational guide. Not affiliated with or endorsed by NASA.

## How to read this guide

- **Completed / confirmed:** An event or result has occurred and is documented by a primary source.
- **Official plan / target:** NASA or a partner has publicly described an intended mission, milestone, or schedule. It may change.
- **Contracted / in development:** Work has been awarded or is being developed; this does not mean the hardware has flown or passed qualification.
- **Proposed / under study:** A concept or planning objective, not a committed operational capability.
- **Assessment:** An engineering interpretation or editorial judgment, not an official agency conclusion.

Dates are shown at the level of precision supported by the cited source. Do not infer an exact launch date from a year or broad launch window.

---

## Table of Contents

1. [Executive snapshot](#1-executive-snapshot)
2. [What NASA means by Moon Base](#2-what-nasa-means-by-moon-base)
3. [Artemis architecture](#3-artemis-architecture)
4. [Why the lunar South Pole](#4-why-the-lunar-south-pole)
5. [Program timeline and current status](#5-program-timeline-and-current-status)
6. [Moon Base phases and infrastructure](#6-moon-base-phases-and-infrastructure)
7. [Who is involved](#7-who-is-involved)
8. [Science and potential discoveries](#8-science-and-potential-discoveries)
9. [Engineering challenges and risk register](#9-engineering-challenges-and-risk-register)
10. [Technical knowledge map](#10-technical-knowledge-map)
11. [Robotics, autonomy, and AI opportunities](#11-robotics-autonomy-and-ai-opportunities)
12. [Economics, governance, and sustainability](#12-economics-governance-and-sustainability)
13. [How to monitor progress with open data](#13-how-to-monitor-progress-with-open-data)
14. [Ways to participate](#14-ways-to-participate)
15. [Glossary](#15-glossary)
16. [Two-pass fact-check and change log](#16-two-pass-fact-check-and-change-log)
17. [Sources and further reading](#17-sources-and-further-reading)

---

## 1. Executive snapshot

| Question | Current answer |
|---|---|
| What is Moon Base? | NASA's phased initiative to build the transportation, robotic, power, communications, mobility, habitation, and operational capabilities for an enduring human presence on the lunar surface. |
| When was it announced? | March 24, 2026, during NASA's Ignition event. |
| Where is the initial focus? | The lunar South Pole region. |
| What is Artemis? | NASA's broader human-exploration campaign. Artemis includes SLS, Orion, commercial human landing systems, spacesuits, surface systems, and crewed missions. |
| Artemis II | Completed a crewed lunar flyby in April 2026. |
| Artemis III | NASA's current plan is a crewed low-Earth-orbit demonstration mission in 2027, testing integrated operations between Orion and commercial lander systems. |
| Artemis IV | NASA's current target for the first Artemis crewed lunar surface landing is early 2028. |
| Moon Base Phase 1 | Now through 2029: reliable access, robotic exploration, technology demonstrations, and risk reduction. |
| Phase 2 | 2029–2032: establish initial infrastructure and expand surface capability. |
| Phase 3 | 2032 and beyond: work toward sustained human presence. |
| Nuclear surface power | NASA's Lunar Reactor-1 (LR-1) planning target is a launch-ready 20-kWe-class system by 2030, with a planned operational life of at least five years after deployment. This is a development objective, not an operating reactor. |
| Gateway | NASA announced that it would pause Gateway in its current form and shift near-term emphasis toward surface infrastructure. Avoid describing this as proof that every Gateway-related asset or international commitment has been permanently cancelled. |
| Program cost | Do **not** quote a single $20-billion Moon Base cost as an established NASA baseline without a traceable cost estimate, scope, and fiscal-year basis. The FY2027 NASA authorization figure is agency-wide, not the Moon Base budget. |

**Bottom line:** Moon Base is not one building or one mission. It is a system-of-systems program. Its feasibility depends on reliable delivery, safe landings, surface power, thermal survival, communications, mobility, maintainable life support, and repeatable operations.

Primary references: [NASA Moon Base overview](https://www.nasa.gov/reference/moonbase-about/), [NASA Moon Base phases](https://www.nasa.gov/moonbase-phases/), [NASA Artemis](https://www.nasa.gov/humans-in-space/artemis/).

---

## 2. What NASA means by Moon Base

Moon Base is the name NASA uses for a phased effort to establish an enduring human and robotic presence on the Moon. It should not be pictured as a fully built, continuously occupied settlement arriving in one step.

The architecture is expected to mature incrementally:

1. Send robotic missions to characterize terrain, resources, lighting, dust, and environmental hazards.
2. Demonstrate reliable commercial delivery and surface operations.
3. Deploy mobility, communications, power, navigation, and other infrastructure.
4. Demonstrate habitation and logistics systems.
5. Increase mission duration and operational cadence as safety and capability permit.

### 2.1 Moon Base versus Artemis

- **Artemis** is the broader campaign for human exploration of the Moon and preparation for later deep-space exploration.
- **Moon Base** is NASA's phased surface-infrastructure and operations initiative.
- The programs overlap. Artemis crewed missions depend on landers, suits, launch systems, and surface systems that also enable Moon Base development.

### 2.2 What “permanent” should mean in this guide

“Permanent” is a program aspiration, not a claim that a continuously inhabited lunar settlement already exists or is guaranteed by a specific date. A durable outpost would require reliable resupply, power, communications, repair capability, spare parts, radiation protection, thermal control, and safe crew rotation.

A useful distinction:

- **Reusable infrastructure:** Hardware can support multiple missions.
- **Sustained operations:** Assets can operate across long periods and environmental cycles.
- **Continuous human presence:** People remain on the Moon without gaps in occupancy.
- **Self-sufficiency:** The outpost can obtain most essential resources locally.

These are different levels of capability. Achieving one does not automatically establish the next.

---

## 3. Artemis architecture

### 3.1 Basic crewed mission concept

NASA's current public architecture for the first Artemis landing has the crew launching in Orion on SLS, rendezvousing with a commercial human landing system, transferring to the lander, descending to the surface, and returning to Orion for the trip home.

```mermaid
flowchart TD
  A[SLS launches Orion and crew] --> B[Orion travels to lunar vicinity]
  C[Commercial lander is launched and prepared] --> D[Required lander systems and propellant operations]
  B --> E[Rendezvous and docking]
  D --> E
  E --> F[Crew transfers to lunar lander]
  F --> G[Descent and surface operations]
  G --> H[Ascent from lunar surface]
  H --> I[Dock with Orion]
  I --> J[Return to Earth]
```

This is a high-level explanation, not a complete mission sequence. Exact orbit, staging, transfer, refueling, and rendezvous details differ by lander and mission.

### 3.2 Major elements

| Element | Function | Organization / provider |
|---|---|---|
| Space Launch System (SLS) | Launches Orion and crew toward the Moon | NASA program; major contractors include Boeing, Northrop Grumman, and L3Harris/Aerojet Rocketdyne |
| Orion | Crew transportation and return vehicle | Lockheed Martin is prime contractor |
| European Service Module | Orion propulsion, electrical power, thermal control, and consumables | European Space Agency; Airbus is prime contractor |
| Starship Human Landing System | Commercial crew lunar lander under NASA HLS contract | SpaceX |
| Blue Moon Mark 2 | Commercial crew lunar lander under NASA HLS contract | Blue Origin |
| AxEMU | Advanced spacesuit system for lunar surface operations | Axiom Space under NASA contract |
| CLPS landers | Commercial robotic payload delivery | Multiple U.S. providers |
| Lunar terrain vehicles | Crew mobility and surface logistics | Astrolab and Lunar Outpost vehicles; Blue Origin selected for delivery task orders |
| Surface power and infrastructure | Power, communications, utility connections, and night survival | NASA, industry, and international partners |

**Important distinction:** A contract award or development milestone is not equivalent to a flight-qualified system. A crewed landing requires successful integrated demonstrations and NASA certification.

### 3.3 Gateway status

NASA's 2026 restructuring shifted emphasis away from using Gateway in its then-current form as the staging point for lunar surface missions and toward surface infrastructure. NASA's Inspector General described systems that were cancelled or repurposed, including Gateway's HALO element, as part of the reformulation.

Use careful wording: **NASA announced a pause to Gateway in its current form and a shift in program emphasis.** Do not imply that all international Gateway work, hardware, or expertise instantly disappeared. Track each asset and partner agreement separately.

References: [NASA OIG: cancelled or repurposed Artemis systems](https://oig.nasa.gov/audits/nasas-management-of-programs-and-projects-after-mission-termination-canceled-or-repurposed-artemis-campaign-systems/), [NASA Gateway](https://www.nasa.gov/mission/gateway/).

---

## 4. Why the lunar South Pole

The South Pole is scientifically and operationally attractive, but it is not an easy environment.

### 4.1 Potential water ice

Permanently shadowed regions (PSRs) can act as cold traps. They may preserve water ice and other volatile compounds. The quantity, distribution, physical form, depth, and accessibility of these materials remain research questions.

Finding ice is not the same as demonstrating that it can be mined economically or safely.

### 4.2 Illumination

Some elevated areas receive sunlight for comparatively long periods, potentially supporting solar generation. Illumination varies with local topography and season. No site should be described as having uninterrupted sunlight without a site-specific illumination analysis.

### 4.3 Scientific value

The South Pole region offers access to ancient terrain and materials relevant to lunar impact history. The nearby South Pole–Aitken basin is a major impact structure. Its age, formation details, and exposed materials are scientific questions, not settled facts that a single landing will resolve.

### 4.4 Operational disadvantages

- Low solar elevation produces long shadows and difficult visual conditions.
- Craters and ridges block radio line-of-sight.
- Slopes, boulders, and rough terrain complicate landing and rover operations.
- PSRs are extremely cold.
- A rover moving between illuminated and shadowed terrain faces demanding thermal and power transitions.
- Landing plumes can disturb regolith and potentially affect nearby equipment or scientific sites.

---

## 5. Program timeline and current status

### 5.1 Completed milestones

| Date | Event | Status |
|---|---|---|
| December 1972 | Apollo 17, the last Apollo crewed lunar landing | Completed |
| November–December 2022 | Artemis I uncrewed flight around the Moon and return | Completed |
| March 24, 2026 | NASA announced Moon Base during the Ignition event | Completed |
| April 2026 | Artemis II crewed lunar flyby | Completed |
| June 9, 2026 | NASA announced the Artemis III prime crew | Completed |
| 2026 | NASA published the Moon Base phased approach and architecture material | Published |
| December 8, 2026 | NASA and the Italian Space Agency announced work on a Multi-Purpose Habitation module | Agreement announced; hardware not yet deployed |
| December 21, 2026 | NASA announced a contract for LID-1 delivery and described Moon Base mission-control planning | Contract and planning announcement |

### 5.2 Artemis mission plan

| Mission | NASA's public plan as of Dec. 22, 2026 | What it is intended to do |
|---|---|---|
| Artemis I | Completed in 2022 | Uncrewed SLS/Orion test flight |
| Artemis II | Completed in April 2026 | Crewed lunar flyby and Orion systems demonstration |
| Artemis III | 2027 target | Crewed low-Earth-orbit demonstration of Orion rendezvous/docking with commercial lander test systems |
| Artemis IV | Early 2028 target | First Artemis crewed lunar surface landing |
| Artemis V | 2028 target | Second Artemis lunar landing; NASA describes this as part of a path toward a more regular mission cadence |

**Schedule caution:** NASA's published targets are not launch guarantees. The schedule depends on SLS/Orion readiness, lander development, spacesuits, integrated testing, safety reviews, and funding.

### 5.3 Moon Base phase plan

| Phase | NASA planning horizon | Main objective |
|---|---|---|
| Phase 1 | Now–2029 | Gain reliable access, experiment, learn, characterize sites, and reduce risk |
| Phase 2 | 2029–2032 | Build and expand initial surface infrastructure |
| Phase 3 | 2032 and beyond | Progress toward sustained human presence and longer-duration operations |

NASA's Moon Base User's Guide describes Phase 1 planning at approximately 25 launches and 21 landings, and Phase 2 at approximately 27 launches and 24 landings. These are architecture planning quantities, not a guarantee that every mission will occur on schedule or that each planned landing will succeed.

The same guide describes a substantial increase in delivered payload mass between phases. Treat those values as architecture assumptions and planning goals, not demonstrated commercial delivery capability.

### 5.4 Important robotic and infrastructure missions

| Mission / system | Purpose | Status interpretation |
|---|---|---|
| Blue Moon Mark 1 (Endurance) | Uncrewed precision landing near the Shackleton Connecting Ridge; tests guidance, navigation, control, and cryogenic propulsion | NASA lists the mission for 2027; target, not completed |
| Griffin-1 | Commercial lunar delivery mission carrying NASA and other payloads | NASA includes it in Moon Base surface preparation; check the live mission page for the latest payload manifest and schedule |
| PROMISE | Nuclear-powered Polar Rover for Observation, Mapping, and In-Situ Exploration; studies the surface and subsurface and prospects for resources | NASA future mission; not yet a flown rover |
| MoonFall | Four propulsive drones to survey difficult-to-reach South Pole terrain | NASA/JPL future mission; landing objective by 2028 |
| CAPSTONE 02 | Two spacecraft to demonstrate cislunar rendezvous/proximity operations, navigation, and communications | In development; do not assume a 2027 launch date unless NASA confirms it |
| LID-1 | Lunar Infrastructure Demonstration-1; tests survive-the-night infrastructure and related systems | NASA awarded Voyager Technologies a contract, with a delivery target by 2029 |
| Lunar terrain vehicles | Crew-capable mobility systems, with remote/autonomous operating modes | NASA selected Blue Origin for delivery of Astrolab's CLV-1 and Lunar Outpost's Pegasus LTV in 2028 |
| Lunar Reactor-1 (LR-1) | Planned 20-kWe lunar fission power system | NASA target: launch-ready by 2030; development objective, not an operational reactor |
| Italian Multi-Purpose Habitation module | Habitat contribution for future lunar surface missions | Partnership announced in December 2026; design and development agreement, not delivered habitat |
| Firefly Blue Ghost Mission 4 / IPEx | Demonstrate lunar excavation and regolith movement | NASA identifies this as the planned next flight for IPEx; do not assign a launch date without a current mission schedule |

**VIPER correction:** Do not list VIPER as a firm NASA 2027 mission without a current, explicit NASA flight commitment. NASA announced in July 2024 that it intended to discontinue the VIPER project. A later NASA progress page describes the rover as built and undergoing testing, but that alone does not establish a confirmed flight date or restore the original mission plan. Track the rover's status and any launch-provider arrangement separately.

Sources: [NASA Moon Base phases](https://www.nasa.gov/moonbase-phases/), [NASA Moon Base User's Guide](https://www.nasa.gov/wp-content/uploads/2026/04/moon-base-architecture-users-guide.pdf), [NASA PROMISE](https://www.nasa.gov/mission/promise/), [NASA MoonFall / JPL](https://www.jpl.nasa.gov/missions/moonfall/), [NASA CAPSTONE 02](https://www.nasa.gov/mission/capstone02/), [NASA LID-1 award](https://www.nasa.gov/news-release/nasa-awards-contracts-to-expand-moon-base-development/), [NASA VIPER cancellation announcement](https://www.nasa.gov/news-release/nasa-ends-viper-project-continues-moon-exploration/).

---

## 6. Moon Base phases and infrastructure

### 6.1 Phase 1: access, experiment, learn

Phase 1 is about reducing uncertainty before people depend on the infrastructure. The work includes:

- Robotic landing and delivery demonstrations.
- Surface imaging and terrain characterization.
- Resource prospecting and in-situ measurements.
- Autonomous navigation and robotic mobility.
- Communications and navigation demonstrations.
- Landing plume and surface interaction studies.
- Power and thermal-survival experiments.
- Site assessment and infrastructure interface development.

The main deliverable is not a finished base. It is verified knowledge and demonstrated capability that make later missions safer.

### 6.2 Phase 2: build and expand

NASA's planning horizon for Phase 2 begins around 2029. The broad purpose is to establish initial infrastructure and increase the amount of equipment that can be delivered and operated.

Likely infrastructure categories include:

- Surface power generation and distribution.
- Communications and navigation networks.
- Cargo handling and logistics.
- Surface mobility and route preparation.
- Habitat and utility interfaces.
- Thermal protection and night-survival systems.
- Maintenance tools, spares, and repair procedures.

A system should not be considered operational merely because it has been delivered. It must be deployed, commissioned, tested, and shown to work in the lunar environment.

### 6.3 Phase 3: sustained operations

NASA's planning horizon is 2032 and beyond. The objective is to support longer stays and an enduring human presence.

A credible sustained outpost needs more than a habitat. It needs redundant power, thermal control, communications, environmental control and life support, emergency shelter, crew health systems, logistics, repair capability, and a reliable return path.

### 6.4 Infrastructure dependency chain

```mermaid
flowchart TD
  A[Reliable launch and delivery] --> B[Safe landing and cargo deployment]
  B --> C[Power, communications, and navigation]
  C --> D[Robotic mobility and site preparation]
  D --> E[Habitat and life-support deployment]
  E --> F[Longer crew stays]
  F --> G[Repeatable logistics and maintenance]
  G --> H[Sustained human presence]
  I[Science and resource prospecting] --> D
  I --> E
```

This is a conceptual dependency map, not an official NASA schedule. Several capabilities will be developed in parallel.

---

## 7. Who is involved

### 7.1 NASA leadership and program roles

| Person / office | Role documented in current NASA material |
|---|---|
| Jared Isaacman | NASA Administrator |
| Amit Kshatriya | NASA Associate Administrator |
| Carlos García-Galán | Moon Base Program Manager |
| Jeremy Parsons | Artemis Program Manager |
| Lori Glaze | Associate Administrator, Human Spaceflight Mission Directorate |
| NASA Human Spaceflight Mission Directorate | Organizational home for Artemis and Moon Base program management |

Leadership assignments can change. Use NASA's current leadership and biography pages rather than treating this table as permanent.

### 7.2 U.S. government and research organizations

- **NASA Headquarters:** Agency policy, strategy, program oversight, and resource allocation.
- **Johnson Space Center:** Human spaceflight operations, crew systems, mission control, and major program functions.
- **Kennedy Space Center:** Launch and ground processing operations.
- **Marshall Space Flight Center:** Major propulsion and exploration-system work.
- **Glenn Research Center:** Power, propulsion, materials, and related technology.
- **Ames Research Center:** Research, autonomy, simulation, and mission operations support.
- **Jet Propulsion Laboratory:** Robotic mission development and MoonFall.
- **Goddard Space Flight Center:** Science instruments, navigation-related capabilities, and lunar science.
- **Department of Energy:** Nuclear power expertise and interagency coordination.
- **Congress:** Authorization, appropriations, oversight, and statutory direction.
- **Johns Hopkins Applied Physics Laboratory:** Lunar research, payloads, and community coordination.

Avoid assigning every technical task to a NASA center without a current program source. NASA organizations are reorganized and responsibilities can cross center boundaries.

### 7.3 Major commercial providers

| Organization | Relevant contribution |
|---|---|
| SpaceX | Starship Human Landing System and launch services |
| Blue Origin | Blue Moon landers and lunar delivery services |
| Lockheed Martin | Orion prime contractor |
| Boeing | SLS core-stage work |
| Northrop Grumman | SLS boosters and Moon Base infrastructure demonstrations |
| L3Harris / Aerojet Rocketdyne | Propulsion systems and SLS-related hardware |
| Axiom Space | AxEMU spacesuit development |
| Airbus | European Service Module prime contractor |
| Voyager Technologies / Astrobotic | Lunar delivery and related commercial lunar capabilities; Voyager completed its Astrobotic acquisition in 2026 |
| Firefly Aerospace | Blue Ghost lunar landers and Elytra orbital transfer vehicle |
| Intuitive Machines | Nova-C lunar landers and lunar communications/navigation services |
| Astrolab | Crew-capable lunar mobility vehicle development |
| Lunar Outpost | Lunar terrain vehicle development |
| Redwire and specialist suppliers | Space infrastructure and components |

A supplier's participation does not necessarily mean that it has a direct NASA prime contract. Distinguish prime contractors, subcontractors, payload providers, and commercial partners.

### 7.4 International partners

- **Italy / Italian Space Agency (ASI):** Agreement announced for design and development of a Multi-Purpose Habitation module. NASA intends to integrate, launch, and deliver the habitat and offer two astronaut flight opportunities in support of future lunar surface missions.
- **Japan / JAXA:** Cooperation on lunar mobility, including a pressurized rover concept. The exact exchange and mission commitments should be cited to current NASA/JAXA agreements.
- **Europe / ESA:** European Service Module for Orion and astronaut participation.
- **Canada / CSA:** Astronaut participation and robotics contributions.
- **Other Artemis Accords signatories:** Participation in principles for peaceful, transparent, and cooperative exploration. Signing the Accords does not itself mean a country is supplying hardware or funding.

### 7.5 China and the International Lunar Research Station

China is pursuing a separate crewed lunar exploration architecture, with a stated goal of a crewed landing before 2030. China and its partners, including Russia, are also developing the International Lunar Research Station concept.

Keep the comparison disciplined:
- Separate public national objectives from demonstrated hardware capability.
- Distinguish a target date from a funded, integrated, flight-ready system.
- Avoid treating U.S. and Chinese mission architectures as directly equivalent when their public details, schedules, and program structures differ.

---

## 8. Science and potential discoveries

These are research questions, not guaranteed discoveries.

| Research area | Key questions | Why it matters |
|---|---|---|
| Lunar volatiles | How much water ice exists, where is it, how deep, and in what physical form? | Determines whether local water can support science or future operations |
| Resource utilization | Can water, oxygen, metals, or construction feedstock be extracted at useful purity and scale? | Tests the feasibility of in-situ resource utilization |
| Impact history | What is the age and structure of South Pole–Aitken basin and nearby terrain? | Constrains the Moon's geological history |
| Lunar origin and interior | What can samples and geophysical measurements tell us about crust, mantle, and magma-ocean evolution? | Tests models of lunar formation and differentiation |
| Solar history | What records of solar activity and space weather are preserved in regolith? | Helps reconstruct the history of the Sun and space environment |
| Radio astronomy | Can the lunar far side provide a useful radio-quiet environment for low-frequency astronomy? | Could enable observations difficult or impossible from Earth |
| Seismology | What is the Moon's internal structure and seismic activity? | Improves planetary science and infrastructure design |
| Magnetic anomalies | How do lunar swirls and local magnetic fields form and evolve? | Connects surface weathering, solar wind, and lunar magnetism |
| Human physiology | How do partial gravity, radiation, isolation, and altered work cycles affect people? | Informs long-duration exploration and crew health |
| Dust and regolith | How do particles move, adhere, abrade surfaces, and interact with equipment? | Essential for suits, seals, radiators, optics, and machinery |

### 8.1 Important scientific caution

The lunar South Pole is not a proven source of easily accessible fuel. The presence of hydrogen signatures or evidence consistent with water ice does not establish:
- A mineable deposit.
- A known reserve estimate.
- A practical extraction rate.
- An affordable purification process.
- A reliable propellant-production plant.

Each of those claims requires separate measurements and demonstrations.

---

## 9. Engineering challenges and risk register

The ranking below is an editorial assessment, not NASA's official risk ranking. It weighs crew consequence, technical maturity, integration complexity, and schedule dependency.

| Priority | Challenge | Why it matters | Evidence needed to reduce risk |
|---:|---|---|---|
| 1 | Human landing-system readiness | A crewed landing depends on safe descent, ascent, life support, and integrated operations | Uncrewed demonstrations, integrated testing, qualification, and verified abort/safe-haven plans |
| 2 | Cryogenic propellant storage and transfer | Long-duration storage and large-scale transfer in space are difficult and mission-critical | Repeated end-to-end transfer demonstrations under relevant conditions |
| 3 | Precision landing and plume effects | Rough terrain, slopes, dust, ejecta, and nearby assets create hazards | High-fidelity terrain maps, hazard avoidance tests, plume modeling, and surface experiments |
| 4 | Crew emergency response | Rescue options are limited; failures can strand a crew | Redundant systems, safe-haven plans, consumables margins, repair procedures, and abort analysis |
| 5 | Power through darkness | Solar availability is geographically variable; shadow periods can be long | Demonstrated energy storage, fission power, distribution, and night-survival hardware |
| 6 | Thermal control | Extreme hot/cold conditions affect batteries, electronics, mechanisms, and fluids | Thermal-vacuum testing and full lunar-cycle demonstrations |
| 7 | Lunar dust | Abrasive, electrostatically active dust threatens seals, joints, optics, radiators, and crew health | Dust-tolerant design, materials tests, cleaning methods, and operational controls |
| 8 | Spacesuits and EVA | Suits must support mobility, dexterity, thermal protection, and dust tolerance | Integrated suit tests and realistic mission-duration demonstrations |
| 9 | Radiation and crew health | Galactic cosmic rays and solar particle events create exposure risks | Shielding, dosimetry, storm procedures, medical monitoring, and exposure limits |
| 10 | Communications and navigation | Terrain blocks line-of-sight; there is no mature global lunar GPS equivalent | Relay coverage, interoperable navigation, timing, and degraded-mode tests |
| 11 | Systems integration and logistics | Many providers must exchange power, data, cargo, and services reliably | Interface standards, integrated ground tests, configuration control, and logistics rehearsal |
| 12 | Funding, schedule, and governance | Multi-year programs face policy changes, cost growth, and procurement risk | Transparent cost/schedule baselines, independent review, and stable appropriations |
| 13 | Resource extraction and processing | In-situ resource utilization is much harder than detecting resources | End-to-end extraction, purification, storage, and product-quality demonstrations |

### 9.1 Lander readiness and cryogenic fluid management

A lander is more than an engine and a vehicle body. It must store propellants, maintain thermal conditions, manage fluids, navigate, land safely, support crew, ascend, and rendezvous. Where an architecture depends on orbital refueling, the complete tanker-to-depot-to-lander chain must work—not just an isolated transfer test.

### 9.2 Landing safety and plume-surface interaction

A precision landing system must estimate its position and velocity, detect hazards, select a safe landing region, and retain enough control authority to avoid obstacles. Low Sun angles and shadows can challenge optical sensors. Plume impingement can mobilize dust and rocks, damaging nearby assets or contaminating science targets.

### 9.3 Power and thermal survival

A surface power architecture must consider generation, storage, transmission, distribution, fault isolation, and maintenance. A 20-kWe reactor target is meaningful, but it does not alone establish a complete power grid. Site layout, cables, radiators, shielding, deployment, and reliability remain essential.

### 9.4 Dust

Lunar dust is not simply ordinary dirt. Its particle characteristics, electrostatic behavior, and abrasive effects can degrade moving parts and contaminate sensitive surfaces. Dust mitigation must be built into suit design, seals, bearings, connectors, radiators, cameras, and maintenance procedures.

### 9.5 Life support and maintainability

Environmental control and life support systems must manage oxygen, carbon dioxide, humidity, water, trace contaminants, fire hazards, and waste. A sustained outpost needs fault detection, repair access, spare parts, and procedures that can be performed by crew under time pressure.

### 9.6 Radiation and human health

The Moon lacks Earth's global magnetic-field and atmospheric protection. Crew exposure depends on mission duration, solar conditions, shielding, and habitat design. Partial gravity's long-term effects on human physiology are also not fully known. Do not simplify the problem to “one-sixth gravity is safe.”

---

## 10. Technical knowledge map

### 10.1 Science

| Field | Applications |
|---|---|
| Planetary geology | Site selection, sample interpretation, terrain history |
| Volatile science and geochemistry | Ice stability, volatile distribution, contamination control |
| Geotechnics and granular mechanics | Trafficability, excavation, foundations, landing surfaces |
| Space physics and radiation science | Radiation environment, shielding, solar storm monitoring |
| Orbital mechanics | Translunar trajectories, rendezvous, lunar orbit design |
| Human physiology and behavioral health | Partial gravity, isolation, sleep, nutrition, team performance |
| Materials science | Dust abrasion, thermal cycling, radiation degradation, fatigue |
| Seismology and geophysics | Interior structure, moonquakes, site characterization |

### 10.2 Engineering

| Discipline | Topics |
|---|---|
| Systems engineering | Requirements, interfaces, verification, validation, safety cases |
| Robotics and autonomy | Terrain-relative navigation, SLAM, mobility, manipulation, fault recovery |
| AI and machine learning | Perception, anomaly detection, planning support, simulation-to-real validation |
| Guidance, navigation, and control | Sensor fusion, powered descent, attitude control, rendezvous |
| Cryogenic fluid management | Storage, transfer, boil-off, fluid dynamics, thermal management |
| Electrical power | Fission, solar, batteries, distribution, microgrids, fault protection |
| Thermal engineering | Radiators, insulation, heat pipes, thermal storage, survival heaters |
| Life support | Air and water loops, fire detection, waste, maintainability |
| Software and avionics | Real-time systems, fault tolerance, radiation effects, cybersecurity |
| Civil and mining engineering | Excavation, berms, roads, pads, foundations, regolith handling |
| Human factors | Crew interfaces, workload, suit usability, emergency procedures |
| Communications | RF links, optical communications, relay networks, delay-tolerant operations |

### 10.3 Numbers worth knowing

| Quantity | Approximate value | Qualification |
|---|---:|---|
| Lunar surface gravity | 1.62 m/s² | About 0.165 g, or roughly one-sixth Earth's gravity |
| Mean Earth–Moon center-to-center distance | 384,400 km | Actual distance varies over the orbit |
| One-way light time at mean distance | 1.28 seconds | Propagation time only; routing and processing add delay |
| Synodic lunar day | 29.53 Earth days | Sun-relative cycle; local illumination depends on terrain |
| Sidereal rotation period | 27.32 Earth days | Different from the synodic day |
| Lunar escape velocity | 2.38 km/s | Approximate surface value |
| Lunar atmosphere | Extremely tenuous exosphere | Not a breathable atmosphere; effectively vacuum for human operations |
| LR-1 planned electrical output | 20 kWe | NASA development target, not demonstrated lunar output |

### 10.4 Why the distinction between lunar day and night matters

A lunar solar day is about 29.5 Earth days. At a given location, daylight and darkness are not necessarily equal halves because local terrain and latitude affect illumination. Some polar ridges may receive extended sunlight, while nearby PSRs may remain dark for very long periods.

---

## 11. Robotics, autonomy, and AI opportunities

Robotics is foundational to Moon Base because robotic assets can scout, measure, deliver, construct, inspect, and maintain infrastructure before and between crewed missions.

### 11.1 High-value robotic capabilities

1. **Autonomous landing:** Terrain-relative navigation, hazard detection, safe-site selection, and robust control.
2. **Surface mobility:** Traversability estimation, wheel-soil interaction, localization, and route planning.
3. **Subsurface prospecting:** Drilling, sampling, volatile detection, and geotechnical measurement.
4. **Excavation and construction:** Regolith movement, berm creation, site leveling, and landing-pad preparation.
5. **Inspection and maintenance:** Camera-based diagnosis, connector inspection, thermal monitoring, and repair assistance.
6. **Multi-robot coordination:** Task allocation, shared maps, communications-aware planning, and collision avoidance.
7. **Human-robot teaming:** Teleoperation, supervisory control, intent communication, and safe handover between autonomy and crew.

### 11.2 AI methods that may be useful

| Capability | Candidate methods | Key assurance question |
|---|---|---|
| Terrain perception | CNNs, vision transformers, stereo vision, lidar/radar fusion | Does performance remain safe under harsh shadows, dust, glare, and unfamiliar terrain? |
| Localization | Visual-inertial odometry, SLAM, landmark navigation, terrain-relative navigation | What happens when features are repetitive or sensors degrade? |
| Traversability | Learned cost maps, geometric reasoning, wheel-soil models | Can the system detect uncertainty and avoid unsafe terrain? |
| Anomaly detection | Model-based residuals, statistical detection, learned monitoring | Can operators distinguish a true fault from a false alarm? |
| Planning | Graph search, sampling-based planning, model-predictive control | Are constraints and failure responses verifiable? |
| Manipulation | Model-based control, force sensing, task-and-motion planning | Can the robot recover safely from contact uncertainty? |
| Fleet coordination | Distributed planning, task allocation, multi-agent systems | Does the fleet degrade gracefully when communications fail? |

### 11.3 A practical assurance rule

For crew-critical systems, AI should not be treated as a substitute for verification. A responsible architecture should:
- Define an operational design domain.
- Measure uncertainty and detect out-of-distribution inputs.
- Bound actions with safety constraints.
- Provide deterministic fallback modes where practical.
- Log decisions and sensor evidence.
- Support human override and safe shutdown.
- Validate in simulation, hardware-in-the-loop, and relevant field environments.
- Test failures, not only nominal performance.

### 11.4 Robotics research projects worth building

- Lunar rover simulation with gravity-adjusted dynamics and regolith interaction approximations.
- Visual-inertial SLAM under low-angle lighting and shadow transitions.
- Hazard-detection benchmark using lunar orbital imagery and synthetic terrain.
- Multi-robot exploration planner with intermittent communications.
- Autonomous excavation planner with wheel slip and soil-displacement constraints.
- Fault-detection system for a simulated lunar microgrid.
- Digital twin for a rover-habitat logistics network.
- Human-supervised autonomy interface for delayed teleoperation.

These are research and portfolio projects, not claims that the resulting software is flight qualified.

---

## 12. Economics, governance, and sustainability

### 12.1 Cost claims need careful accounting

A Moon Base cost estimate must specify:
- Scope: Moon Base alone, Artemis, or NASA exploration overall.
- Time horizon and price year.
- Whether launch vehicles, landers, suits, science, and ground systems are included.
- Whether international contributions and commercial co-investment are counted.
- Whether the number is an estimate, budget request, authorization, appropriation, contract ceiling, or actual expenditure.

The FY2027 NASA Authorization Act figure of approximately $26.07 billion is an agency-wide authorization figure. It is not a Moon Base budget and is not the same thing as an enacted appropriation. As of December 22, 2026, the Senate had passed the measure and sent it to the President; verify subsequent signature and appropriations status before updating this statement.

### 12.2 Commercial procurement

NASA's commercial model can expand the supplier base and create recurring lunar delivery services. It also creates integration challenges:
- Different vehicles and providers need compatible interfaces.
- NASA must verify safety without necessarily owning every design detail.
- A provider's schedule can affect multiple downstream missions.
- Contract options and ceilings are not equivalent to guaranteed spending.
- A successful cargo delivery does not automatically qualify a vehicle for crew.

### 12.3 Space law and resource use

The 1967 Outer Space Treaty prohibits national appropriation of celestial bodies by sovereignty, use, occupation, or other means. The interpretation and implementation of resource extraction, coordination, and safety practices remain subjects of international legal and policy discussion.

The Artemis Accords are a set of political commitments and principles among signatories. They are not a replacement for the Outer Space Treaty and do not make every signatory a hardware contributor.

### 12.4 Planetary protection and heritage

Lunar exploration should protect scientifically valuable environments and historic sites. Important issues include:
- Contamination of volatile deposits.
- Disturbance of scientifically pristine regolith.
- Plume effects from landers.
- Protection of Apollo and other historic landing sites.
- Transparent coordination of operations in areas of overlapping interest.

---

## 13. How to monitor progress with open data

A useful monitoring workflow separates **what is directly observable** from **what is inferred**.

### 13.1 Public data sources

| Source | What it can show | Important limitations |
|---|---|---|
| Lunar Reconnaissance Orbiter Camera (LROC) | High-resolution lunar surface imagery | Lighting, viewing geometry, resolution, and image date affect interpretation |
| Lunar Orbiter Laser Altimeter (LOLA) | Elevation and topographic products | Gridded products smooth local hazards; check spatial resolution |
| NASA Planetary Data System (PDS) | Mission science data and instrument products | Requires product-specific metadata and calibration knowledge |
| Lunar Orbital Data Explorer | Search and access to lunar datasets | Product availability and formats vary |
| NASA SPICE / NAIF | Geometry, spacecraft position, timing, and observation planning | Requires kernels, correct frames, and careful time-system handling |
| NASA mission pages and releases | Official schedules, mission status, awards, and technical announcements | A plan or press release is not proof of completed performance |
| SAM.gov and agency procurement notices | Solicitations, awards, and procurement records | Contract ceiling, award value, and actual expenditure differ |

### 13.2 A repeatable OSINT workflow

1. **Define the question.** Example: Is a candidate landing region being characterized for infrastructure deployment?
2. **Identify observable indicators.** New imagery, terrain maps, instrument data, public contracts, launch records, or mission updates.
3. **Establish a baseline.** Record image date, sensor, resolution, coordinates, illumination, and source.
4. **Acquire repeat observations.** Compare like with like where possible.
5. **Separate observation from inference.** “A new bright feature appears” is an observation; “a habitat was delivered” is an inference requiring corroboration.
6. **Cross-check with primary sources.** NASA releases, mission pages, procurement documents, technical papers, and partner agency statements.
7. **Record uncertainty.** Include alternative explanations, data gaps, and confidence.
8. **Maintain a dated change log.** Never silently overwrite an earlier assessment.

### 13.3 Suggested evidence labels

- **CONFIRMED:** Directly documented by authoritative primary evidence.
- **REPORTED:** Credible source reports it, but independent confirmation is incomplete.
- **ASSESSED:** Analytical conclusion based on multiple observations.
- **UNVERIFIED:** Insufficient evidence or unresolved contradiction.

Include a confidence level and explain why. A source being official does not make every forecast in it certain.

---

## 14. Ways to participate

- **Students:** NASA internships, university research groups, NASA Lunabotics, and Space Grant programs.
- **Researchers:** NASA ROSES, payload opportunities, the Lunar Surface Innovation Consortium, and peer-reviewed lunar science conferences.
- **Companies:** Monitor SAM.gov, NASA procurement notices, CLPS opportunities, and prime-contractor supplier opportunities.
- **Developers:** Explore NASA open-source flight software, simulation, robotics, and mission-control tools.
- **Public participants:** NASA citizen-science projects and public mission datasets.

Useful starting points:
- [NASA Internships](https://www.nasa.gov/learning-resources/internship-programs/)
- [NASA Lunabotics](https://www.nasa.gov/learning-resources/lunabotics-challenge/)
- [NASA ROSES](https://science.nasa.gov/researchers/solicitations/roses/)
- [SAM.gov](https://sam.gov/)
- [Lunar Surface Innovation Consortium](https://lsic.jhuapl.edu/)
- [NASA Citizen Science](https://science.nasa.gov/citizen-science/)

---

## 15. Glossary

| Term | Meaning |
|---|---|
| Artemis | NASA's human lunar exploration campaign |
| CLPS | Commercial Lunar Payload Services |
| ECLSS | Environmental Control and Life Support System |
| EVA | Extravehicular activity |
| HLS | Human Landing System |
| ISRU | In-situ resource utilization |
| LID-1 | Lunar Infrastructure Demonstration-1 |
| LTV | Lunar Terrain Vehicle |
| PSR | Permanently shadowed region |
| SLS | Space Launch System |
| SPICE | NASA/JPL system for spacecraft, planet, instrument, camera, and event geometry information |
| TLI | Trans-lunar injection |
| V&V | Verification and validation |

---

## 16. Two-pass fact-check and change log

### Pass 1 — Claim-by-claim factual review

| Original claim / topic | Finding | Action taken |
|---|---|---|
| Moon Base announced March 24, 2026 at Ignition | Supported by NASA | Retained |
| Artemis II flew April 2026 | Supported by NASA | Retained as completed |
| Artemis III changed to an Earth-orbit test; landing moved to Artemis IV | Supported by NASA's updated mission architecture | Retained and clarified |
| Artemis IV first crewed landing target early 2028 | Supported as NASA's current target | Retained as a target, not a guarantee |
| Gateway set aside | Directionally correct but too absolute | Reworded to “pause in its current form” and shift toward surface infrastructure |
| $20 billion over seven years for Moon Base | Not sufficiently substantiated by the cited source set as a formal NASA cost baseline | Removed as a definitive figure; added cost-accounting guidance |
| Phase 1 has about 25 launches and 21 landings; Phase 2 about 27 and 24 | Supported by NASA's Moon Base User's Guide | Retained as planning quantities |
| Moon Base phases begin 2029 and 2032 | Supported as NASA planning horizons | Retained as planning horizons |
| Blue Moon Mark 1 landing at Shackleton Connecting Ridge in 2027 | Supported as a NASA mission target | Retained with target-status wording |
| CAPSTONE 02 in 2027 | Mission is confirmed as in development; exact year not established in the source used | Removed unsupported year |
| PROMISE rover | Confirmed as a NASA future mission | Retained and clarified as not yet flown |
| MoonFall drones | Confirmed by NASA/JPL as a future mission | Retained; target is by 2028 |
| LID-1 | NASA announced a contract on Dec. 21, 2026, with delivery target by 2029 | Updated with contract status |
| LR-1 20 kW by 2030 | Supported as a NASA development objective | Retained with “launch-ready target” qualification |
| VIPER in late 2027 | Conflicts with NASA's 2024 announcement to discontinue the project; later status material does not establish the claimed firm 2027 flight | Removed as a firm mission date and flagged for monitoring |
| Artemis III crew | NASA confirmed Randy Bresnik, Frank Rubio, Andre Douglas, and Luca Parmitano | Retained; corrected role detail in source material if needed |
| Italy habitat agreement | NASA confirms agreement announced Dec. 8, 2026 | Retained as design/development agreement, not delivered hardware |
| FY2027 NASA authorization of about $26 billion | Congressional source supports the authorization figure and passage | Clarified that it is agency-wide and not an appropriation or Moon Base budget |
| Artemis II heat shield had nine char-loss spots vs. 103 on Artemis I | NASA's post-flight assessment supports this comparison | Retained as a specific post-flight finding |
| Voyager acquired Astrobotic | Company announcement supports completed acquisition in July 2026 | Retained with careful corporate wording |
| China crewed landing before 2030 | A stated national program target, not a completed capability | Kept as a target and separated from demonstrated readiness |

### Pass 2 — Technical, structural, and usefulness review

| Area | Original weakness | Improvement |
|---|---|---|
| Evidence quality | Several future claims appeared as settled facts | Added status labels and explicit uncertainty |
| Schedule | Mission dates were sometimes more precise than sources justify | Replaced unsupported dates with NASA's current published targets |
| Cost | A single $20B estimate lacked scope and baseline definition | Added a cost-accounting framework and removed unsupported certainty |
| Program architecture | Gateway change was described too absolutely | Clarified the 2026 pause/reformulation |
| Engineering | Risks were useful but not tied consistently to verification evidence | Added evidence needed to retire each risk |
| Robotics and AI | Topic list was good but underdeveloped | Added methods, assurance questions, and portfolio project ideas |
| Infrastructure | Base phases were summarized but system dependencies were implicit | Added an infrastructure dependency chain |
| Governance | Legal issues were brief | Expanded treaty, resource, coordination, and heritage distinctions |
| Open-source research | Resources were listed without a repeatable analysis process | Added a public-data monitoring workflow and evidence labels |
| Sources | Some source links were incomplete, secondary, or not sufficient for the claim | Prioritized NASA, NASA OIG, Congress, and primary partner sources |
| Maintenance | No consistent way to track revisions or confidence | Added this dated fact-check log and evidence taxonomy |

### Overall fact-check conclusion

The original document's core framing is sound: NASA is pursuing a phased lunar surface initiative, Artemis missions provide the crewed exploration pathway, and the South Pole offers important scientific and operational opportunities. The most important corrections concern the status of future missions, the cost claim, the Gateway wording, and the difference between an announced plan and a demonstrated capability.

The original document should not be treated as a fully verified mission schedule. The revised version is more reliable as a dated field guide, but future schedules, contract awards, leadership, and international agreements still need periodic review.

---

## 17. Sources and further reading

### Primary NASA program sources

1. [NASA Moon Base overview](https://www.nasa.gov/reference/moonbase-about/)
2. [NASA Moon Base phases](https://www.nasa.gov/moonbase-phases/)
3. [NASA Moon Base User's Guide (PDF)](https://www.nasa.gov/wp-content/uploads/2026/04/moon-base-architecture-users-guide.pdf)
4. [NASA Ignition announcement, March 24, 2026](https://www.nasa.gov/news-release/nasa-unveils-initiatives-to-achieve-americas-national-space-policy/)
5. [NASA Artemis program](https://www.nasa.gov/humans-in-space/artemis/)
6. [NASA Artemis III](https://www.nasa.gov/mission/artemis-iii/)
7. [NASA Artemis IV](https://www.nasa.gov/mission/artemis-iv/)
8. [NASA PROMISE rover](https://www.nasa.gov/mission/promise/)
9. [NASA CAPSTONE 02](https://www.nasa.gov/mission/capstone02/)
10. [NASA MoonFall, JPL](https://www.jpl.nasa.gov/missions/moonfall/)
11. [NASA LID-1 contract announcement, Dec. 21, 2026](https://www.nasa.gov/news-release/nasa-awards-contracts-to-expand-moon-base-development/)
12. [NASA LR-1 lunar reactor announcement, Nov. 23, 2026](https://www.nasa.gov/technology/nasa-seeks-partners-to-design-first-nuclear-reactor-for-the-moon/)
13. [NASA Moon Base transportation, technology, and science awards](https://www.nasa.gov/news-release/nasa-awards-moon-base-transportation-technology-science-projects/)
14. [NASA Moon Base rover progress](https://www.nasa.gov/missions/moon-base/nasa-provides-progress-update-on-moon-base-rovers/)
15. [NASA Artemis II heat-shield assessment](https://www.nasa.gov/missions/artemis/artemis-2/rigorous-analysis-confirms-nasas-artemis-ii-heat-shield-performance/)

### Oversight, law, and budget

16. [NASA OIG: Human Landing System contracts, IG-26-004](https://oig.nasa.gov/audits/nasas-management-of-the-human-landing-system-contracts/)
17. [NASA OIG: Cancelled or repurposed Artemis systems, ML-26-002](https://oig.nasa.gov/audits/nasas-management-of-programs-and-projects-after-mission-termination-canceled-or-repurposed-artemis-campaign-systems/)
18. [U.S. Senate: NASA Authorization Act passes Senate, Dec. 18, 2026](https://www.commerce.senate.gov/press/dem/release/nasa-authorization-act-passes-senate-goes-to-presidents-desk/)
19. [Congressional Research Service: Artemis and Moon Base](https://www.congress.gov/crs_external_products/IF/HTML/IF11643.web.html)
20. [United Nations Office for Outer Space Affairs: Outer Space Treaty](https://www.unoosa.org/oosa/en/ourwork/spacelaw/treaties/outerspacetreaty.html)
21. [NASA Artemis Accords](https://www.nasa.gov/artemis-accords/)

### Lunar science and data

22. [Lunar Reconnaissance Orbiter Camera](https://lroc.asu.edu/)
23. [LROC QuickMap](https://quickmap.lroc.asu.edu/)
24. [NASA Planetary Data System](https://pds.nasa.gov/)
25. [Lunar Orbital Data Explorer](https://ode.rsl.wustl.edu/moon/)
26. [NASA/NAIF SPICE](https://naif.jpl.nasa.gov/naif/)
27. [NASA Goddard LOLA data](https://pgda.gsfc.nasa.gov/)

### Engineering, software, and communities

28. [NASA Technical Reports Server](https://ntrs.nasa.gov/)
29. [NASA Technical Standards](https://standards.nasa.gov/)
30. [NASA Lessons Learned Information System](https://llis.nasa.gov/)
31. [F Prime](https://github.com/nasa/fprime)
32. [core Flight System](https://github.com/nasa/cFS)
33. [Space ROS](https://space.ros.org/)
34. [Open MCT](https://github.com/nasa/openmct)
35. [Gazebo](https://gazebosim.org/)
36. [Lunar Surface Innovation Consortium](https://lsic.jhuapl.edu/)
37. [Lunar and Planetary Institute](https://www.lpi.usra.edu/)

---

*Corrections and pull requests are welcome. Include the claim, a primary source, publication date, and whether the evidence confirms a completed event, a current plan, or a future target.*
