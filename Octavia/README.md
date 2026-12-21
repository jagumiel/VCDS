# Škoda Octavia III 5E facelift

**2017 Like Liftback · 1.0 TSI 115 PS (85 kW) · seven-speed DSG with paddles.** The first Auto-Scan identifies the CHZD engine, DQ200 gearbox, Climatronic, RLHS sensor, sunroof controller, four-channel rear PDC and dedicated reversing camera. The owner reports Bolero, analogue instruments, conventional cruise control, heated folding mirrors, halogen front lights and LED rear lights.

## Sesión del 19 de diciembre de 2026

[15 centralitas](COMPATIBILITY.md#centralitas) · [Compatibilidad de los 114 ajustes](COMPATIBILITY.md) · [Registro con capturas](VALIDATION.md)

| Pruebas y consultas | Resultado documentado |
|---|---|
| [001 · Barrido de agujas](VALIDATION.md#barrido-de-agujas) | Ambas agujas recorren la escala y regresan a cero al dar contacto. [GIF antes y después](images/2026-12-19/001-barrido.gif) |
| [004 · Cronómetro](VALIDATION.md#cronómetro) | El cuadro muestra la primera vuelta y permite detener la cuenta. [GIF de la prueba](images/2026-12-19/004-cronometro.gif) |
| [012 · Ventilador en AUTO](VALIDATION.md#climatronic) | Las barras del mando central siguen encendidas al pulsar AUTO. [GIF antes y después](images/2026-12-19/012-auto.gif) |
| [Plegado y bajada del espejo](VALIDATION.md#retrovisores) | **020 sin efecto.** El espejo del acompañante no bajó al poner la marcha atrás. El plegado con el mando es independiente. |
| [Luces de giro](VALIDATION.md#luces-de-giro) | **055 sin efecto.** Los antinieblas no funcionaron como luces de giro. |

Los vídeos documentan los resultados de 001, 004 y 012. El propietario confirmó los de 020 y 055.

## Garage shortcuts

- [Primera conexión y copia](Advanced_VCDS_Diagnostics.md#primera-conexión) · [Aceite y temperaturas](Advanced_VCDS_Diagnostics.md#aceite-y-temperaturas) · [DSG y embragues](Advanced_VCDS_Diagnostics.md#dsg-y-embragues) · [Batería](Advanced_VCDS_Diagnostics.md#batería-y-carga)
- [Oil temperature on the cluster](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-002) · [AUTO fan bars](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-012) · [One press folding](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-018) · [Mirror dip](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-020)
- [Bolero logo](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-030) · [Parking sound](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-043) · [Camera type](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-047) · [H7 y parpadeos](Advanced_VCDS_Diagnostics.md#luces-y-aparcamiento)
- [XDS](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-069) · [Steering](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-070) · [Profile switching](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-071) · [Battery replacement](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-085)

## Documents

- [English VCDS field guide](Skoda_Octavia_5E_Coding_Tweaks.md#contents) — 97 procedures and 17 read-only checks with local instructions, equipment conditions and source links. Read [Save and restore](Skoda_Octavia_5E_Coding_Tweaks.md#save-and-restore) before writing.
- [Wirer projects](Retrofit_Candidates_Wirer.md#contents) — 60 entries including hardware projects, repairs and ownership notes with direct links to all parts.
- [Diagnóstico avanzado](Advanced_VCDS_Diagnostics.md#índice) — medidas, registros, mantenimiento y límites de interpretación.
- [Compatibility by controller](COMPATIBILITY.md) · [Source register](SOURCES.md) · [CSV inventory](tweaks.csv) · [Validation record](VALIDATION.md) · [Changelog](CHANGELOG.md)

For GitHub mobile, use the numbered index and the return links in each document. If a viewer opens a file at the top, search for the full identifier, for example **Tweak 069**. Keep original scans and maps private.
