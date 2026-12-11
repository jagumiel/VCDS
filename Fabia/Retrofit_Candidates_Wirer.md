# Fabia III Retrofit Candidates from Wirer

Research note updated: 2026-12-11. This is a shortlist of retrofit projects reported by Wirer for a Fabia III Combi (the author's reference car is a 2016 vehicle). It is not a compatibility guarantee for a facelift MY2021 car. Confirm the PR codes, installed modules, wiring, connector/pin availability, part supersessions, component protection, and coding/calibration requirements before buying parts or dismantling the car.

The linked pages are the original source for the author's full build notes. This file summarizes the projects and their dependencies; it does not reproduce those instructions. Evidence means “reported by this source,” not factory approval or independent validation on this car.

## Infotainment and driver assistance

| Candidate | What the source describes | Main dependencies and checks | Source |
|---|---|---|---|
| Swing+ to Amundsen MIB2 | Replace the radio/head unit for navigation, smartphone integration and additional infotainment functions. | A hardware retrofit, not a coding tweak. The article concerns a particular Fabia configuration and lists a different unit/display, USB, GPS antenna, wiring and coding. The owner's car has Swing MIB; first identify the exact unit/display and component-protection situation. Do not expect a menu-only tweak to turn Swing into Amundsen or to add RS/Monte Carlo graphics. | [Wirer: Swing+ to Amundsen](https://wirer.sk/f3_amundsen/) |
| Rear-view camera (PR-KA1) | Low camera retrofit integrated with the radio display. | Camera-capable infotainment, camera, hatch/trunk wiring, power/fuse and coding. Check exact Swing MIB camera support and video input before sourcing parts. Do not confuse this Fabia installation with the Octavia PR-KA2 high camera. | [Wirer: Fabia rear camera](https://wirer.sk/f3_rear-camera/) |
| Front parking sensors | Add front PDC sensors and integrate them with the vehicle's parking system. | Sensor-compatible PDC controller, bumper/sensor holders, harness, switch/infotainment support and coding. Verify current rear-PDC controller and module part number before planning. | [Wirer: front PDC](https://wirer.sk/f3_pdc-predok/) |
| Blind-spot monitoring (BSD) and rear traffic alert (RTA) | Add rear radar modules and mirror warnings, with associated coding and tests. | Radar modules/brackets, compatible exterior mirrors or indicators, wiring, module support, coding and alignment/functional checks. High cost and significant body-electrical work; exact body style and bumper geometry matter. | [Wirer: BSD + RTA](https://wirer.sk/f3_bsd-rta/) |
| High-beam assist (FLA) | Add a camera-equipped mirror and high-beam assistant. | Compatible camera/mirror and cover, wiring, supported gateway/vehicle configuration, coding and calibration. Verify windshield/mirror fitment and camera support. | [Wirer: FLA](https://wirer.sk/f3-fla/) |
| Rain/light sensor and auto-light switch | Add automatic wipers/lights where the car has the required sensor and wiring. | Sensor, correct gel pad/windshield interface, switch, wiring to the appropriate controller and coding. A dashboard light sensor is not necessarily the rain/light sensor; replacing the switch alone is insufficient. | [Wirer: rain sensor](https://wirer.sk/f3_dazdovy/), [Easy Light retrofit](https://wirer.sk/easy_light/) |

## Comfort and cabin equipment

| Candidate | What the source describes | Main dependencies and checks | Source |
|---|---|---|---|
| Rear electric windows | Convert rear manual windows to electric, including door mechanisms, switches, wiring and coding. | Window regulators/motors, door modules as applicable, driver switch pack, door-to-body wiring and coding. This is a substantial door-disassembly project; plan any other door wiring at the same time. | [Wirer: rear electric windows](https://wirer.sk/f3_okna/) |
| Heated front seats | Add heating elements and controls to the front seats. | Heating mats, controls, harness, compatible climate/control parts and coding. Seat removal/upholstery work is required in the described approach. Seat wiring is safety-critical due to airbags and occupancy systems; use a qualified installer. | [Wirer: heated front seats](https://wirer.sk/f3_vyhrev-predok/) |
| Multifunction steering wheel | Add steering-wheel buttons and supporting electronics. | Correct wheel/airbag, steering-wheel electronics, wiring and possibly gateway/module compatibility. The source warns that equipment differs; confirm airbag compatibility and coding by exact part numbers. | [Wirer: multifunction wheel](https://wirer.sk/f3_volant-multi/) |
| Alarm system | Add factory-style interior monitoring, siren/disable control and related wiring/coding. | Equipment set, harness and compatible BCM/configuration. Decide whether the goal is a complete alarm or a subset of sensors; verify the car's existing alarm preparation and avoid assuming coding alone adds hardware. | [Wirer: original alarm retrofit](https://wirer.sk/f3_alarm/) |
| Engine-bay lighting, additional horn, mirror indicator, mirror dip in reverse, cabin/door lighting | Smaller convenience or lighting projects listed in the author's change log. | Each depends on physical lamp/horn/mirror equipment, connector pins and BCM/door-module support. Treat the change log as a lead; use the individual article and compare the exact car's wiring and module IDs before attempting. | [Wirer: Fabia III change log](https://wirer.sk/f3zmeny/) |

## Body and exterior projects

| Candidate | What the source describes | Main dependencies and checks | Source |
|---|---|---|---|
| Facelift conversion with Bi-LED headlamps | A larger exterior lighting/front-end conversion. | Headlamps, bumper/trim compatibility, wiring, control modules and lighting configuration. Requires detailed parts/market/approval checks; do not treat as a plug-and-play coding change. | [Wirer: Fabia III change log](https://wirer.sk/f3zmeny/) |
| Sound deadening | Reduce road and body noise using added damping material. | Material choice, corrosion/drainage and safe trim removal. Avoid covering drains, service access, sensors or airbag deployment areas. | [Wirer: Fabia III projects](https://wirer.sk/f3zmeny/) |

## Relevance to this Fabia

The most plausible candidates to investigate first are the camera/PDC options, automatic lights/rain sensor, and comfort equipment, but none is confirmed for this car by the web source alone. Since the car has Swing MIB, infotainment retrofit compatibility must be established from the unit and display part numbers; coding an Amundsen/Bolero feature is not equivalent to adding the required hardware. BSD/RTA, FLA, seat heating, window conversion, and headlamp conversion need parts and wiring plans before any coding work.

Before proceeding, capture a fresh Auto-Scan and identify the infotainment, gateway, BCM, door modules, steering-wheel electronics and parking-assist controller. Compare connector occupancy and PR equipment, then check whether the project needs component protection removal, parameterization, camera/radar calibration or legal inspection. Keep original coding and adaptation maps.

