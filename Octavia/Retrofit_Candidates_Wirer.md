# Octavia Retrofit Candidates from Wirer

Research note updated: 2026-12-11. The reviewed Wirer Octavia material is mainly about the author's Octavia III Combi 2017 (1.4 TSI Style Plus). The user's Octavia generation and specification are not established in this repository, so every item below is an unconfirmed candidate until the vehicle is identified. These are summaries, not copied procedures; consult the original article and check the exact modules, part numbers, wiring and calibration requirements.

## Octavia III examples

| Candidate | What the source describes | Main dependencies and checks | Source |
|---|---|---|---|
| High rear camera (PR-KA2) | Add a camera with dynamic trajectory display, wiring and integration with the infotainment/parking system. | Camera and handle assembly, wiring and washer-fluid routing in the described setup, compatible MIB/Park Assist, coding and camera calibration. The article is for Octavia III; not interchangeable with Fabia's low camera retrofit. | [Wirer: Octavia III high camera](https://wirer.sk/o3_kamera-cuvacia-ka2/) |
| Physical ASR and tyre-pressure (SET) buttons | Add center-console controls for functions otherwise accessed through infotainment. | Correct center switch panel and harness; the ASR button requires an electrical connection to the ABS system, so a button-only install is not sufficient. Confirm ABS and infotainment behavior for the target car. | [Wirer: ASR and SET buttons](https://wirer.sk/o3_stredove-asr-set/) |
| Door warning lights and interior lighting | Add warning lamps and other cabin lights to doors/interior trim. | Compatible trim/lamp holders, wiring and door-module outputs. Check door-module hardware and door-card fitment by model year. | [Wirer: Octavia III change log](https://wirer.sk/o3_zmeny/), [lighting category](https://wirer.sk/category/octavia3/osvetlenie/) |
| PTC heater status indicator | Add a dashboard/cluster indication for an auxiliary PTC heater that is already installed. | This is an indicator project, not a PTC heater retrofit. Confirm the heater exists and determine whether the vehicle's wiring, cluster and coding support the indicator. | [Wirer: PTC indicator](https://wirer.sk/o3_ptc-kontrolky/) |
| Steering-wheel upgrade | Adapt a newer steering wheel/module combination to the Octavia III. | Airbag compatibility, steering-wheel electronics, wiring and gateway support. The Fabia steering-wheel instructions are explicitly not interchangeable; verify exact part numbers and coding, and whether online configuration/unlock is needed. | [Wirer: Octavia III change log](https://wirer.sk/o3_zmeny/), [Fabia wheel compatibility caveat](https://wirer.sk/f3_volant-multi/) |
| Battery replacement recoding | Re-enter battery identity/technology/capacity in the battery-management channel where supported. | First confirm the target car's battery monitoring setup and diagnostic channel; this is service coding after a battery change, not a hardware feature retrofit. | [Wirer: Octavia III battery service](https://wirer.sk/o3_servis-akumulator/) |

## Scope and next step

These examples should not be applied to an Octavia I, II, IV, or an Octavia III with different equipment without separate evidence. Start by recording generation/model year/body style and a redacted Auto-Scan, then map each proposal to actual controllers and installed PR equipment. Safety-related systems such as ABS/ASR, airbags, cameras and lighting require correct parts, wiring, coding and any required calibration.

