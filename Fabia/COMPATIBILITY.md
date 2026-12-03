# Matriz de compatibilidad — Fabia NJ

`Pendiente` means no per-car evidence. Platform names and model-year ranges are not sufficient compatibility proof.

| ID / función | Fuente/configuración descrita | Hardware/equipo imprescindible | Pre-FL | Facelift | MY2021 objetivo | Evidencia actual | Estado de prueba |
|---|---|---|---|---|---|---|---|
| T01–T12 Infotainment MIB2 | VAG-Coding, unidades MIB2 variadas | Unidad MIB2 compatible, a veces navegación/licencia/USB | Variable | Variable | Desconocido hasta identificar unidad | C/E por artículo; varios pasos incompletos | Pendiente |
| T13–T26 iluminación | VAG-Coding/BCM y reportes comunitarios | BCM y salidas de lámpara correspondientes | Variantes | Cambios de faros/BCM a cotejar | Desconocido; verificar cada Leuchte | B/C/E según entrada | Pendiente |
| T27–T37 cierres/elevalunas | Reportes generales Fabia NJ | BCM, módulos de puerta y motores compatibles | Variable | Arquitectura de elevalunas puede variar | Desconocido | B/C/F si contradictorio | Pendiente |
| T38–T41 limpiaparabrisas | Canales 09 reportados | Canal presente; limpiaparabrisas trasero si corresponde | Reportado | Reportado genérico | No probado | B/C | Pendiente |
| T42 secado de disco | Manuales y reportes VAG | ABS/ESC compatible | Dependiente | Dependiente | Sin prueba; función de freno | C/D | Pendiente; no hacer ensayo |
| T43 XDS | Catálogos y coding de frenos | Unidad ABS/ESC y función XDS implementada | Desconocido | Desconocido | No probado | E/D | No recomendado sin validación técnica |
| T44, F10 Hill Hold | Forum reports; Caradisiac owner says activated on Combi TSI 110 dated 17 Oct 2018 | ABS/ESC, transmission/equipment; DTC noted in report | Inconsistent | Owner anecdote on FL | No probado | B anecdótico para facelift; datos ECU ausentes | Pendiente; no ejecutar a ciegas |
| T45 pedal / T46 dirección | Caradisiac facelift anecdote for accelerator smoothing | Engine/steering ECU and matching dataset | Variable | T45 user-reported FL result | No probado | T45 B anecdótico; T46 C/D/E | Pendiente |
| T47 Start/Stop | Método alternativo BRISKODA | Vehículo equipado con Start/Stop | No demostrado | No demostrado | No probado | F para método que falsea PR/configuración | Excluido |
| T48 radar/cámara | Reportes generales | PDC/cámara y unidad infotainment | Según equipo | Según equipo | No probado | C/E | Pendiente |
| T49–T60 cuadro/avisos | Caradisiac facelift report mentions refuel quantity display | Cluster and compatible display | Variable | T59 owner-reported FL result | Desconocido | T59 B anecdótico; resto B/C/E por entrada | Pendiente |
| T61 iluminación interior progresiva | Manual Wirer 2.2 | BCM y lámparas/salidas configurables | Reportado en manual | Posible, no verificado | Sin prueba | C | Pendiente |
| F01–F06, F08–F11 Briskoda additions | BRISKODA, post editado 2021 | Según cada función: sensor/lámpara/PDC/BCM | Variable | Reportes genéricos | No probado | C (fuente foro) | Pendiente |
| F07 espejo ámbar con luz interior | BRISKODA | Espejos con indicadores y salidas con función disponible | Variable | Variable | No probado | C/E | Pendiente |
| F13 descenso espejo marcha atrás | ANKK Fabia NJ, 2015; módulo ejemplo 5Q0 959 592 A | Espejo con memoria y canal door controller compatible; selector en R | Reportado en NJ 2015 | Desconocido | No probado | C; hardware preciso pero pre-FL | Pendiente |
| F12 fan display in Auto | VAG-Coding, address 08 byte 8 bit 0 | Climatronic ECU; no climatización manual | Sin dato | Fabia NJ article | Desconocido | C | Pendiente |
| F14 selector ESC | Manual Wirer y testimonio de Fabia 2017 en BRISKODA | ABS, software e interfaz compatibles con el modo | Reportado | Sin corroboración | No probado | C | Pendiente |
| F15 registro de batería | Ross-Tech UDS y reportes Fabia III | Gateway con canales de gestión de batería | Reportado | Depende del Gateway | Verificar presencia de canales | C y documentación técnica UDS | Pendiente |
| F16 temporizador luneta | Wirer NJ 2016, referencia PQ26 y catálogo BCM NJ | BCM que exponga mismo canal, unidad y escala | Reportado | Sin corroboración de funcionamiento | No probado | C | Pendiente |
| F17 pantalla de aceleración | Captura de Wirer, cuadro 6V0 920 740 A | Etiqueta y pantalla compatibles | Etiqueta visible | Sin corroboración | No probado | E para la función, C para la etiqueta | Pendiente |

## Reglas para reclasificar

- **A** solo si el vehículo es realmente NJ Facelift MY2021 y la evidencia conserva Auto-Scan identificable, coding/canal antes y después y resultado funcional.
- **B/C** exige identificar año y facelift/pre-facelift en una fuente; la mayoría de entradas actuales solo indican NJ o 2016 y conservan grado provisional.
- **D** solo para inferencias desde otro modelo/centralita con HW/SW/ASAM comparables; sigue sin ser instrucción recomendada.
- **E** es función listada sin procedimiento VCDS reproducible.
- **F** contradicción clara, incompatibilidad reportada o procedimiento que se excluye por seguridad/configuración.
