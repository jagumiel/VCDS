# VAG coding notes

This repository organizes research, VCDS coding notes, and validation records by vehicle. Procedures collected from forums or third-party sites are references, not proof that a feature is supported by every car or control-unit version.

## Vehicle folders

- [Fabia](Fabia/README.md) — Škoda Fabia III (NJ) facelift, MY2021 1.0 TSI DKLD. [VCDS procedures](Fabia/Skoda_Fabia_NJ_Coding_Tweaks.md) · [Diagnóstico en español](Fabia/Advanced_VCDS_Diagnostics.md) · [Wirer projects](Fabia/Retrofit_Candidates_Wirer.md)
- [Octavia](Octavia/README.md) — Škoda Octavia III (5E) facelift, 2017 Like Liftback 1.0 TSI DSG. [VCDS procedures](Octavia/Skoda_Octavia_5E_Coding_Tweaks.md) · [Diagnóstico en español](Octavia/Advanced_VCDS_Diagnostics.md) · [Wirer projects](Octavia/Retrofit_Candidates_Wirer.md)

## Privacy and diagnostic files

Do not commit a full VIN, registration plate, personal details, ECU serial numbers, or identifiable Auto-Scans. VCDS scan logs and common adaptation-map files are excluded in `.gitignore`. Keep a private original backup and share only a redacted copy when necessary.

## Working principles

- Record the original coding/adaptation values before changes.
- Check the exact module, channel, and installed equipment on the individual car.
- Separate source-reported procedures from changes actually tested on a vehicle.
- Do not assume a procedure for one model year or trim applies to another.
