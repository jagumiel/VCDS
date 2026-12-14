# Octavia III 5E compatibility

[Octavia home](README.md) · [Coding guide](Skoda_Octavia_5E_Coding_Tweaks.md#contents) · [First scan](Advanced_VCDS_Diagnostics.md#primera-conexión)

**Vehicle evidence.** The 2017 facelift Like Liftback specification comes from the owner. Every coding entry is pending validation. The year alone cannot select a controller dataset. Record the production date, part numbers, software versions and ASAM identifiers when available.

## Reading the guide

- **Like candidate** means the reported equipment makes this worth checking first. The exact channel must exist.
- **Conditional** means a particular software feature, licence or optional component is still uncertain.
- **Experimental** marks mixed reports, a disputed effect or an especially version-sensitive setting.
- **Other equipment** covers hardware such as an AWD coupling, radar, powered tailgate or digital cluster. Check actual fitment on other 5E cars.
- **Retrofit** covers configuration after hardware installation. **Read only** takes precedence over every other label and indicates an identification or compatibility check.
- Mark a procedure **Verified** only after logging the actual dataset, successful functional check and post-change scan in a redacted [record](VALIDATION.md).

## First scan priorities

| Address | What to identify | Implication |
|---|---|---|
| 01 / 02 | Engine code, gearbox component, ASAM and ROD | Establish the exact 1.0 TSI and DSG family before applying wear or service references. |
| 03 / 44 | ABS and steering identities, adaptation choices | XDS, Hill Start Assist and steering curves depend on software. VAQ and AWD are separate systems. |
| 08 | Climate panel type, software and labelled fields | Digital controls suggest Climatronic. Confirm AUTO and Air Care separately. |
| 09 | BCM family, named adaptations, lamp map, WWS and rain sensor | Facelift BCMs often move functions into adaptations. The owner's 65 W H7 installation and previous Philips LED flicker are observations, not the factory bulb specification. |
| 10 / 6C | Parking module, camera presence, OPS options | Rear PDC and a working camera are reported. Check KA1 versus KA2 and preserve 5F settings. A missing 6C can be normal for a low camera. |
| 17 | Cluster part and display type | Analogue needles leave the multifunction display type open. Digital dial designs require Virtual Cockpit. |
| 19 | Installation list, battery management, driving profiles | Confirm the battery sensor before registration. Record the actual replacement data. |
| 42 / 52 | Door controllers, folding outputs and motor feedback | Power folding and heating are fitted. Memory return in reverse remains unconfirmed. |
| 5F | Bolero part number, software train, USB and active licences | Identify MIB generation before coding. Navigation, voice and SmartLink depend on hardware and entitlement. |
| 05 / 36 / 6D | Keyless access, memory seat, powered lid | Optional equipment. Confirm separately. A conventional Liftback lid cannot close electrically by coding. |
| 13 / A5 / 20 | Radar, multifunction camera or high beam assistant | Conventional cruise and rain sensing are reported. Treat ACC, Lane Assist, sign recognition and camera high beam as other configurations. |
| 22 / 32 / A9 | AWD coupling, front differential lock, sound actuator | Check on equipped Scout, 4×4 and vRS variants. Do not select by badge alone. |

## Comparing variants

The early 5E guides are useful for labelled fields, especially 08 and 17. On a facelift, search the actual adaptation map for the functional suffix before assuming a missing feature. For headlights or rear lamps preserve the entire output group including paired functions, dimming direction and load type. A body-specific bumper, lamp, camera handle or estate boot floor requires a separate fit check. The author of the [Wirer projects](Retrofit_Candidates_Wirer.md) drove a Combi 1.4 TSI manual.
