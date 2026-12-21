# Octavia III 5E compatibility

[Octavia home](README.md) · [Coding guide](Skoda_Octavia_5E_Coding_Tweaks.md#contents) · [First scan](Advanced_VCDS_Diagnostics.md#primera-conexión)

## Ajustes para este Octavia

El Auto-Scan del 19 de diciembre de 2026 identifica 15 centralitas. Las [capturas de las pruebas](VALIDATION.md) aportan información de los módulos 08, 09, 17 y 52. Para el resto de las adaptaciones faltan los mapas de canales. Los números de la tabla enlazan con los procedimientos de la guía.

**Por dónde empezar.** Las grabaciones muestran el funcionamiento de 001, 004 y 012. Para una prueba nueva, los candidatos con más información son el modo de plegado (018) y la cantidad de repostaje (003). Antes de activar la temperatura del aceite o Air Care, revisar si ya aparecen en los menús. El propietario probó 020 y 055 sin obtener el efecto esperado.

En el [CSV](tweaks.csv), `Like 2017` conserva la clasificación general de la guía. `Validation` refleja la evidencia de este coche. *Observed on video* indica que se ve la función en el coche, *Channel seen* un canal localizado, *No effect* una prueba sin el efecto esperado según el propietario y *Identified* equipo identificado. *Baseline bits* indica una coincidencia con la posición de la guía que aún requiere comprobar la etiqueta. Una prueba sin efecto no demuestra una incompatibilidad permanente.

| Evidencia | Ajustes | Qué se puede comprobar |
|---|---|---|
| Observed on video | [001](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-001) · [004](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-004) · [012](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-012) | **[Pruebas con vídeo](VALIDATION.md)**. Barrido de las agujas, inicio y pausa del cronómetro y barras visibles al pulsar AUTO. Quedan pendientes la relectura y el escaneo posterior. |
| No effect | [020](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-020) | **[Bajada en marcha atrás](VALIDATION.md#retrovisores)**. El retrovisor del acompañante no bajó. |
| Channel seen | [018](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-018) · [019](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-019) | **[Plegado](VALIDATION.md#retrovisores)**. Los canales de modo y menú existen. El bit de confort ya figura marcado en las dos puertas. |
| No effect | [055](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-055) | **[Luces de giro](VALIDATION.md#luces-de-giro)**. Los antinieblas no funcionaron como luces de giro. Los ajustes 056 y 057 requieren que esta función esté operativa. |
| Identified | [047](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-047) | **Cámara**. 6C responde como RVC Compact. Conservar su configuración y comprobar las guías en pantalla. |
| Baseline bits | [002](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-002) · [003](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-003) · [010](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-010) | **Cuadro**. Comprobar primero temperatura, cantidad de repostaje y aviso fijo de velocidad en el cuadro y en Bolero. |
| Baseline bits | [030](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-030) · [031](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-031) · [033](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-033) | **Bolero**. Revisar logo, silueta y banda AM en la pantalla antes de considerar cambios. |
| Baseline bits | [046](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-046) | **Gráfico de aparcamiento**. Verificar que el PDC de cuatro canales ofrece trayectoria en el gráfico OPS. |
| Baseline bits | [092](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-092) | **Air Care**. Comprobar primero el menú del climatizador. Si ya existe, interesa la memoria 013. |

### Candidatos por equipamiento

Los 30 candidatos cuentan con el equipo principal. Hay que localizar el campo exacto antes de plantear un cambio. En las entradas de lectura se conserva ese límite.

| Estado | Ajustes | Qué buscar |
|---|---|---|
| Candidate | [005](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-005) · [006](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-006) · [007](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-007) · [008](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-008) · [009](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-009) · [095](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-095) | **Cuadro analógico**. Buscar gráfico de bienvenida, corrección de consumo, unidades, idioma, aviso de hielo e iluminación de escalas. |
| Candidate | [016](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-016) · [017](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-017) · [024](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-024) · [025](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-025) · [026](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-026) · [029](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-029) · [049](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-049) | **Confort**. Buscar iluminación progresiva, luz al abrir el maletero, ventanillas, apertura de confort del techo J245 e intermitentes de confort. |
| Candidate | [032](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-032) · [034](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-034) · [035](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-035) | **Bolero STD2**. Comprobar ganancia del micrófono, Green Score y autoescuela según los menús que admita 5F. |
| Candidate | [043](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-043) · [044](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-044) · [045](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-045) | **PDC trasero**. Buscar tono de entrada, atenuación de audio y umbral de desconexión. La cámara puede tener su propio temporizador. |
| Candidate | [050](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-050) · [051](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-051) · [052](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-052) · [060](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-060) · [061](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-061) · [062](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-062) | **Sensor RLHS y limpiaparabrisas WWS371**. Buscar modo, disparador y tiempos de Coming Home, posición de servicio, barrido adicional y parada del limpia. |
| Candidate | [068](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-068) · [069](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-069) · [070](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-070) | **ESC y dirección**. Identificar primero las opciones de ayuda en pendiente, XDS y asistencia en 03 y 44. El escaneo no indica qué curvas admite cada unidad. |
| Candidate | [085](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-085) · [103](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-103) | **Gestión de batería**. J367 presente. Registro 085 solo cuando se sustituya la batería. El diagnóstico 103 es de lectura. |

### Condiciones y exclusiones

*Conditional* depende de otra característica o del software. *Retrofit only* requiere comprobar una instalación o licencia. *Skip* descarta la ruta descrita para la configuración observada.

| Estado | Ajustes | Motivo |
|---|---|---|
| Conditional | [011](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-011) · [013](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-013) · [014](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-014) · [015](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-015) | **Cuadro y clima**. Confirmar pantalla de carga, Air Care, curva de LED o asientos calefactados, respectivamente. |
| Conditional | [021](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-021) · [022](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-022) · [023](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-023) · [067](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-067) · [078](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-078) · [079](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-079) · [093](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-093) | **Confort opcional**. Requieren canales de puertas, luces de acceso, lógica de calefacción, desbloqueo en P, avisos acústicos o perfiles compatibles. |
| Conditional | [036](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-036) · [039](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-039) · [040](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-040) · [041](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-041) · [042](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-042) | **Multimedia**. Comprobar opciones de hora, MirrorLink, unidad óptica y funciones de desarrollo según software y equipamiento. |
| Conditional | [053](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-053) · [054](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-054) · [056](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-056) · [057](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-057) · [058](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-058) · [059](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-059) · [063](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-063) · [064](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-064) · [066](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-066) | **Luces y limpieza**. Revisar salidas, luces de pies, limpia trasero y lavafaros según el equipo físico. Dejar 056 y 057 en espera mientras 055 siga sin funcionar. |
| Conditional | [071](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-071) · [072](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-072) · [073](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-073) · [074](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-074) · [077](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-077) · [102](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-102) | **Chasis y perfiles**. Faltan canales, selector de perfiles y equipamiento específico. La DSG no acredita marcha por inercia ni Auto Hold. |
| Conditional | [094](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-094) · [096](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-096) · [097](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-097) · [100](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-100) · [101](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-101) · [106](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-106) · [107](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-107) | **Iluminación y servicio**. Comprobar los grupos de salida del BCM, el tipo de luz diurna y los canales de servicio. Los faros halógenos no acreditan las tiras LED de la receta. |
| Retrofit only | [037](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-037) · [038](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-038) · [065](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-065) · [083](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-083) · [084](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-084) · [108](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-108) | **Instalación o licencia previa**. Confirmar SmartLink y USB, lámparas LED, luces de puertas o iluminación ambiental antes de considerar estas rutas. |
| Skip | [027](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-027) · [028](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-028) · [080](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-080) | **Sensor y acceso**. El sensor es RLHS. La receta 027 requiere RLFS. No figura 05 para las rutas de acceso sin llave. |
| Skip | [048](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-048) · [075](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-075) · [076](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-076) · [081](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-081) · [082](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-082) · [104](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-104) · [113](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-113) · [114](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-114) | **Configuración distinta**. El PDC es de cuatro canales. No aparecen 22, A9, 6D, 36 ni 69 para tracción total, actuador de sonido, portón, asiento con memoria y remolque. |
| Skip | [086](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-086) · [087](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-087) · [088](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-088) · [098](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-098) · [099](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-099) · [105](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-105) | **Pantallas y faros**. Bolero STD2 sin navegación acreditada, cuadro analógico y faros halógenos. No figura 55. |
| Skip | [089](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-089) · [090](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-090) · [091](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-091) · [109](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-109) · [110](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-110) · [111](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-111) · [112](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-112) | **Asistentes**. No aparecen 13, A5 ni 20. La cámara trasera 6C y el sensor RLHS no cubren los requisitos de estas rutas. |

### Lecturas previas

Los bytes se cuentan desde cero y los valores son hexadecimales. La interpretación sigue las posiciones documentadas en la guía. Si la etiqueta de esta versión difiere, prevalece la lectura del módulo.

| Módulo | Lectura del Auto-Scan | Interpretación para esta unidad |
|---|---|---|
| 17 | Byte 10 = `2A` | Bit 1 marcado y bit 4 libre. Buscar temperatura de aceite en los datos de viaje. Para el repostaje confirmar la etiqueta `Volume to Be Replenished`. |
| 17 | Byte 0 = `07` | Bit 6 libre. Confirmar la etiqueta del aviso fijo de velocidad. |
| 08 | Byte 15 = `22` | El campo 5–6 ya vale `20`. Coincide con la referencia de Air Care. Buscar el menú y, si funciona, el canal de memoria `IDE12229`. |
| 5F | Byte 18, bits 0–2 = `0`. Byte 14, bit 1 marcado | Coincide con logo Škoda y AM oculta según la guía. Comprobar la pantalla. |
| 5F | Bytes 0–2 = `03 73 01` | La guía cita `03 73 11` para el Liftback facelift. Si la silueta y las vistas de aparcamiento y clima son correctas, conservar la configuración actual. |
| 10 / 5F | 10 byte 1, bit 5 libre. 5F byte 19, bit 4 libre | Verificar la etiqueta de trayectoria OPS por separado de las líneas de vídeo de 6C. Conservar desmarcada la opción de cámara Low. |

## Centralitas

Las referencias de software identifican modelos de centralita. En 09 el campo de codificación principal aparece a ceros. Para los ajustes de confort y alumbrado interesa el mapa de adaptaciones de esa unidad.

| Dir. | Componente | Referencia SW | Versión | ASAM y revisión |
|---|---|---|---|---|
| 01 | Motor CHZD 1.0 TSI | 04C 906 026 BH | 4038 | EV_ECM10TFS01104C906026BH 002003 |
| 02 | DSG DQ200G2_M | 0CW 300 040 S | 1003 | EV_TCMDQ200021 001001 |
| 03 | ESC MK100 | 5Q0 614 517 AQ | 0400 | EV_Brake1UDSContiMK100ESP 036010 |
| 08 | Climatronic | 5E0 907 044 AP | 2001 | EV_ACClimaBHBVW37X 006146 |
| 09 | BCM MQBAB M | 5Q0 937 084 CN | 0253 | EV_BCMMQB 018001 |
| 10 | PDC de cuatro canales | 5QA 919 283 B | 0044 | EV_EPHVA14AU3700000 009033 |
| 15 | Airbag VW21 | 3Q0 959 655 BH | 0702 | EV_AirbaVW21TS6VW48X 001014 |
| 16 | Columna de dirección | 5Q0 953 521 T | 0235 | EV_SMLSVALEOMQB 001015 |
| 17 | KOMBI analógico | 5E0 920 750 E | 0310 | EV_DashBoardVDDMQBAB 009060 |
| 19 | Gateway MQB Mid | 3Q0 907 530 F | 4303 | EV_GatewNF 013023 |
| 42 | Puerta del conductor | 5Q4 959 593 E | 0032 | EV_DCUDriveSideEWMAXCONT 006001 |
| 44 | Dirección EPS MQB | 5Q0 909 144 T | 1072 | EV_SteerAssisMQB 013144 |
| 52 | Puerta del acompañante | 5Q4 959 592 E | 0032 | EV_DCUPasseSideEWMAXCONT 006001 |
| 5F | Bolero MU-S--ER | 5Q0 035 840 C | 0456 | EV_MUStd4CTSAT 001022 |
| 6C | Cámara RVC Compact | 5Q0 980 556 B | 0231 | EV_CamSysRVRVCPANAMQBAB 006009 |

En 09 figuran el limpiaparabrisas WWS371, el sensor RLHS `5Q0 955 547 B` y el módulo de techo J245 `6R0 959 591 D`. En 19 figuran el volante multifunción y el monitor de batería J367. Las puertas traseras aparecen como subsistemas de 42 y 52. En 5F figura la pantalla ABT_Std-2. El propietario identifica el equipo como Bolero y los faros como halógenos. Los H7 de 65 W y el parpadeo con Philips LED son observaciones del propietario.

## Reading the guide

- **Like candidate** means the reported equipment makes this worth checking first. The exact channel must exist.
- **Conditional** means a particular software feature, licence or optional component is still uncertain.
- **Experimental** marks mixed reports, a disputed effect or an especially version-sensitive setting.
- **Other equipment** covers hardware such as an AWD coupling, radar, powered tailgate or digital cluster. Check actual fitment on other 5E cars.
- **Retrofit** covers configuration after hardware installation. **Read only** takes precedence over every other label and indicates an identification or compatibility check.
- Mark a procedure **Verified** only after logging the actual dataset, successful functional check and post-change scan in a redacted [record](VALIDATION.md).


## Comparing variants

The early 5E guides are useful for labelled fields, especially 08 and 17. On a facelift, search the actual adaptation map for the functional suffix before assuming a missing feature. For headlights or rear lamps preserve the entire output group including paired functions, dimming direction and load type. A body-specific bumper, lamp, camera handle or estate boot floor requires a separate fit check. The author of the [Wirer projects](Retrofit_Candidates_Wirer.md) drove a Combi 1.4 TSI manual.
