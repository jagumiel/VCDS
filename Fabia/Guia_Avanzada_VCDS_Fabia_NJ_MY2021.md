# Guía avanzada de codificación VCDS — Škoda Fabia III NJ (MY2021)

**Vehículo de referencia:** Fabia III tipo NJ facelift, alrededor de MY2021. **Plataforma:** PQ26. Se omiten VIN, matrícula, número de bastidor, números de serie y otros identificadores del vehículo. **Estado:** guía de investigación. Se recibió y revisó un Auto-Scan, pero no se incluye ni transcribe aquí; faltan mapas de adaptación/canales y ninguna ficha del catálogo queda validada solo por ese log.

> Esta guía separa lo documentado de lo demostrado en un vehículo. «Fabia NJ» en un artículo puede abarcar años, acabados y módulos muy distintos. No cambies coding o adaptation si tu centralita no presenta el módulo/canal exacto, si no conoces el valor original o si la modificación afecta a seguridad, homologación o emisiones.

## Índice

- [Diagnóstico paso a paso del Fabia con VCDS](Advanced_VCDS_Diagnostics.md) — Mapas, registros y comprobaciones de solo lectura.

1. [Resumen por secciones y catálogo](#resumen-por-secciones)
2. [Alcance y compatibilidad](#alcance-y-compatibilidad)
3. [Preparación, copia y reversión](#preparación-copia-y-reversión)
4. [Niveles de evidencia](#niveles-de-evidencia)
5. [Hallazgo nuevo: pantalla de ventilador en Auto](#hallazgo-nuevo-pantalla-de-ventilador-en-auto)
6. [Resultados de la revisión del foro Briskoda](#resultados-de-la-revisión-del-foro-briskoda)
7. [Funciones candidatas y exclusiones](#funciones-candidatas-y-exclusiones)
8. [Límites de la investigación](#límites-de-la-investigación)
9. [Qué datos faltan para validar el coche](#qué-datos-faltan-para-validar-el-coche)
10. [Archivos complementarios](#archivos-complementarios)
11. [Fuentes](#fuentes)
12. [Lectura de datos en vivo](#lectura-de-datos-en-vivo)
13. [Aceite y temperaturas](#aceite-y-temperaturas)
14. [Estado y desgaste](#estado-y-desgaste)
15. [Mantenimiento con VCDS](#mantenimiento-con-vcds)
16. [Dinámica y potencia](#dinámica-y-potencia)

## Resumen por secciones

El catálogo detallado anterior mantiene fichas enlazables con anclas internas; esta guía conserva su agrupación temática y añade el análisis de compatibilidad. La lista es un inventario de funciones reportadas, no una recomendación para activar todas.

| Tema | Contenido | Navegación |
|---|---|---|
| Infotainment, pantallas y conectividad | MIB2, SmartLink, menús, logotipos, fuentes y gráficos | [Tweak 01–12](Skoda_Fabia_NJ_Coding_Tweaks.md#infotainment-displays-and-connectivity) |
| Iluminación exterior y visibilidad | DRL, Coming/Leaving Home, antinieblas, cornering, intermitentes | [Tweak 13–26](Skoda_Fabia_NJ_Coding_Tweaks.md#lighting-and-visibility) |
| Puertas, ventanas y espejos | cierre, elevalunas, plegado y descenso de espejos, mandos | [Tweak 27–37](Skoda_Fabia_NJ_Coding_Tweaks.md#doors-windows-and-mirrors), [hallazgo 13](Skoda_Fabia_NJ_Coding_Tweaks.md#forum-13) |
| Limpiaparabrisas y lluvia | posición de servicio, barridos de cortesía, limpialuneta | [Tweak 38–41 y hallazgos 09](Skoda_Fabia_NJ_Coding_Tweaks.md#wipers-and-rain-functions) |
| Conducción, frenos y dinámica | XDS, Hill Hold, Start/Stop, dirección, asistencia de aparcamiento | [Tweak 42–48](Skoda_Fabia_NJ_Coding_Tweaks.md#driving-braking-and-vehicle-behavior) |
| Cuadro, avisos y conveniencia | needle sweep, temperatura, consumo, avisos, Lap Timer | [Tweak 49–60](Skoda_Fabia_NJ_Coding_Tweaks.md#dashboard-alerts-and-convenience) |
| Iluminación interior | atenuación, luces de espejo y otros canales | [Tweak 61 y hallazgos 07](Skoda_Fabia_NJ_Coding_Tweaks.md#other) |
| Hallazgos comunitarios | 17 entradas, incluidas las opciones ESC, el registro de batería y los candidatos para la luneta y el cuadro | [Hallazgos 01–17](Skoda_Fabia_NJ_Coding_Tweaks.md#additional-community-findings-briskoda-and-other-sources) |
| Climatización | velocidad del ventilador en modo Auto (requiere Climatronic) | [Ficha nueva](#hallazgo-nuevo-pantalla-de-ventilador-en-auto) |
| Diagnóstico y mantenimiento | Aceite, refrigerante, batería, encendido, combustible, turbo y filtro de partículas de gasolina | [Lectura de datos en vivo](#lectura-de-datos-en-vivo) |

[↑ Índice](#índice)

## Alcance y compatibilidad

El Fabia III facelift se lanzó en 2018; el facelift siguió siendo NJ/PQ26. Las diferencias de faros, pilotos, BCM, cuadro, infotainment, climatización y datasets pueden cambiar los canales. Un MY2021 no debe tratarse como un Fabia IV (PJ/MQB-A0), ni un procedimiento 2015/2016 como prueba para un facelift.

| Nivel | Definición | Estado actual para el coche de referencia |
|---|---|---|
| A | Validado en Fabia III Facelift MY2021 equivalente | Ningún tweak; no se ha aportado prueba del vehículo |
| B | Validado en Fabia III Facelift, sin equivalencia exacta de MY2021 | Solo cuando una fuente lo identifica expresamente; la mayoría de fuentes no dan HW/SW/ASAM |
| C | Documentado en Fabia III pre-facelift | Los manuales Wirer 2016 pertenecen principalmente a esta clase |
| D | Extrapolado desde otro vehículo/plataforma o evidencia indirecta | No aplicar sin verificar referencias y canales en la unidad |
| E | Función identificada sin procedimiento VCDS suficientemente demostrado | Catálogos de One-Click Apps y funciones sin datos de codificación |
| F | Incompatible, contradictorio o desaconsejado | Se indica en la ficha; no intentar |

La categoría genérica «Fabia NJ 2014–2021» no prueba que cada versión de hardware/software tenga la misma opción. No se publican acabado, códigos PR ni identificadores o números de serie individuales. No se asigna clase A por analogía.

Ross-Tech indica que Auto-Scan da identificación del controlador, números HW/SW, componente, ASAM/ROD y datos de coding cuando se proporcionan; sus mapas permiten exportar adaptaciones/canales cuando el módulo y ROD son compatibles. MY2020/2021 puede incluir SFD en módulos concretos: se debe leer el estado del VCID en el Auto-Scan; no asumir que MY2021 está libre de protección ni buscar atajos para eludirla. [Auto-Scan](https://www.ross-tech.com/vcds/tour/autoscan.php), [mapas de módulos](https://wiki.ross-tech.com/wiki/index.php/Control_Module_Maps), [SFD](https://wiki.ross-tech.com/wiki/index.php/SFD).

[↑ Índice](#índice)

## Preparación, copia y reversión

1. Trabaja con una interfaz y una versión de VCDS compatibles; batería en buen estado y, si el trabajo se prolonga, fuente estabilizada apropiada. Estaciona el coche, freno aplicado y consumidores no necesarios apagados.
2. Antes de cambiar nada, guarda el Auto-Scan completo con fecha, VIN parcialmente oculto si se comparte, y estado inicial de averías. Registra referencia HW/SW, componente, ASAM/ROD y coding de cada módulo pertinente.
3. Exporta mapas de adaptación/canales del vehículo y guarda capturas o transcripciones de cada valor original. Ross-Tech advierte que no siempre hay una forma de reconstruir valores de adaptación desconocidos; guardar Auto-Scan y valores antes del cambio es imprescindible. [Adaptation](https://www.ross-tech.com/vcds/tour/adaptation_screen.html).
4. Cambia una sola función cada vez. Anota dirección de módulo, método, byte/bit o nombre IDE/ENG, valor anterior/nuevo, fecha, resultado funcional y DTC nuevo.
5. Apaga y vuelve a encender el encendido según requiera el módulo. Comprueba luces/avisos solo con el vehículo estacionado. Relee DTC y confirma que la función es real y estable.
6. Para revertir, restaura exactamente el valor registrado en esa unidad; después vuelve a leer DTC. No uses «canal 00» como mecanismo general de deshacer: su comportamiento no equivale a recuperar el valor previo de cada adaptación.
7. No alteres ABS/ESC, airbag, frenos, emisiones, antirobo, calibraciones ni listas de instalación sin procedimiento oficial y conocimiento adecuado. No cambies valores PR/configuración de hardware para hacer creer a la red que un componente no existe.

[↑ Índice](#índice)

## Niveles de evidencia

Las letras A–F miden la evidencia de compatibilidad, no la facilidad o seguridad. Cada ficha debería llevar también estado de validación: **pendiente**, **probada en un coche con identificación publicada**, o **probada en esta unidad**. Por ahora esta última categoría está vacía.

Varias fichas originales conservan una nota genérica pendiente de completar con pasos verificables. El inventario contiene 61 entradas originales y 17 incorporaciones comunitarias con distintos niveles de evidencia.

[↑ Índice](#índice)

## Hallazgo nuevo: pantalla de ventilador en Auto

**ID:** VC-NEW-01. **Función:** mostrar el nivel/velocidad del soplador mientras Climatronic está en modo automático. **Módulo requerido:** 08 – Auto HVAC / Climatronic. No aplica a climatización manual y puede no existir en el módulo instalado. **Fuente:** artículo de VAG-Coding específico de Fabia NJ. **Evidencia:** C (familia NJ; sin Auto-Scan identificable ni año de prueba). **Validación MY2021:** pendiente. [Fuente consultada](https://www.vag-coding.fr/skoda/fabia-nj/fabia-nj-affichage-de-la-vitesse-de-ventilation-en-mode-auto/).

**Pasos publicados por la fuente:**

1. Con motor apagado y contacto quitado, conecta el interfaz VCDS; pon el contacto y abre VCDS.
2. Selecciona **08 – Climatronic** (o **08 – Auto HVAC**, según etiquetas disponibles).
3. Abre **Coding – 07 → Long Coding Helper**.
4. Selecciona **Byte 8** y habilita **Bit 0**, etiqueta `Blower Display in Auto Operation active`.
5. Guarda el coding solo si el controlador muestra exactamente esa opción. Anota el coding original, cicla encendido y comprueba la pantalla en modo Auto. Si el canal/bit/etiqueta no coincide, cancela; no fuerces el valor.

La publicación no identifica referencias concretas de hardware/software ni demuestra funcionamiento en MY2021. No se ha encontrado corroboración independiente en fuentes primarias; por ello queda como candidato, no como tweak validado.

[↑ Índice](#índice)

## Resultados de la revisión del foro Briskoda

Se revisó el post principal completo accesible, publicado en 2021 y editado el 24 de julio de 2021. Contiene varias codificaciones adaptadas de otros usuarios y herramientas; no es una especificación oficial de Škoda. Las entradas nuevas que añade el borrador son: timbre de llave en contacto, sensibilidad de Auto Light, DRL que se atenúan con el intermitente, Coming/Leaving Home con DRL sin antinieblas, alternativa sin sensor de luz, atenuación de matrícula con portón abierto, luz ámbar de espejos con luz interior, trayectoria OPS, barrido de cortesía trasero, activación de Hill Hold y codificación de antinieblas tras retrofit. El nuevo punto 12 procede de la revisión VAG-Coding, y el punto 13 de la documentación ANKK-Vagcom para bajar el retrovisor al dar marcha atrás.

La lectura del hilo francés Caradisiac aportó además un testimonio de un Combi TSI 110 fechado el 17/10/2018: el usuario declara haber activado Hill Hold (con errores que tuvo que borrar), la indicación de cantidad de repostaje y un cambio en el filtrado/respuesta del acelerador. Es evidencia de un facelift, pero faltan Auto-Scan, ECU/HW/SW y el procedimiento completo del acelerador; se registra como B anecdótico en la matriz, no como prueba de MY2021 ni instrucción replicable. El mismo foro advierte que el HVAC agrupa parámetros de forma distinta al Golf; por ello no se extrapola coding de otros modelos.

El hilo describe duplicados del catálogo existente: needle sweep, Lap Timer, cantidad para repostar, logo Bolero, menú de posición de servicio del limpiaparabrisas, bloqueo automático, intermitencias acústicas, recordatorio del cinturón, cornering, limpialuneta en marcha atrás y varias funciones CH/LH. La lectura cruzada de ANKK-Vagcom añade el descenso del espejo del pasajero en marcha atrás (hallazgo 13); su procedimiento data de 2015 y muestra un módulo de puerta concreto. Para Start/Stop el hilo propone un método alternativo que cambia la configuración declarada del Gateway/PR; se excluye como procedimiento recomendado, pues puede falsear el equipamiento instalado. También afirma que la apertura de ventanillas por pulsación prolongada no funciona en este diseño Fabia; existe un catálogo comercial que la contradice, así que permanece contradictoria y no recomendada.

Todas las instrucciones del foro conservan el nivel de confianza limitado a la fuente comunitaria. En especial, el byte/bit de Hill Hold es inconsistente entre vehículos; una activación de aviso temporal no es prueba de que la función funcione correctamente. No ejecutar el procedimiento por esta guía.

[↑ Índice](#índice)

## Funciones candidatas y exclusiones

- **OBDeleven One-Click Apps:** catálogo identifica nombres de funciones, pero no sus equivalentes VCDS. Se registran como E hasta que exista canal y procedimiento VCDS corroborado. No inferir codificaciones desde el nombre de la app.
- **Apertura confort desde mando:** fuentes discrepan; el hilo Briskoda dice que la arquitectura de ventanillas/cableado de este Fabia no lo permite. No recomendar sin evidencia específica de puerta, BCM y prueba de vehículo.
- **Antinieblas tras retrofit:** no es una activación de software aislada. Necesita lámparas, cableado, circuito protegido y comprobar legalidad/diagnóstico de lámparas.
- **Start/Stop:** no replicar la técnica que recodifica el Gateway como si el sistema no estuviera instalado. La ausencia de una función de confort no justifica mentir sobre configuración de hardware.
- **Hill Hold / XDS / frenos / ESC:** sistemas de dinámica y frenado; requieren evidencia exacta de hardware y software, diagnóstico y validación apropiada. Los listados de usuarios no bastan.
- **Espejo del pasajero al dar marcha atrás:** ANKK publica una receta de 2015 para módulo de puerta identificado, con requisitos de memoria de posición y selector en R. Se añadió como F13, clase C; no asumir que el facelift MY2021 tenga los mismos bits.
- **CarPlay, USB o MIB2:** dependen de unidad principal, licencias/activaciones, puertos y cableado; el coding por sí solo no garantiza disponibilidad.
- **Opciones de iluminación:** dependen de la matriz de salidas del BCM y el tipo de lámpara. No copiar números `Leuchte` entre versiones sin cotejar mapas y carga.

[↑ Índice](#índice)

## Límites de la investigación

La auditoría y estado de cada fuente está en [SOURCES.md](SOURCES.md). Entre las limitaciones importantes: el hilo alemán SkodaCommunity en la página 30 devuelve 403; el manual Wirer 2.2 está en una página demasiado grande para extraer completo mediante el lector web; la categoría francesa actual enlaza procedimientos que cambian con el tiempo. Aunque se recibió un Auto-Scan, este no aporta mapas de canales ni verifica funcionalmente los tweaks. Los artículos de terceros y foros se citan como afirmaciones de esas fuentes, no como verificación en el vehículo.

[↑ Índice](#índice)

## Qué datos faltan para validar el coche

Para elevar una función a A, hacen falta: Auto-Scan VCDS completo (con VIN y matrícula eliminados antes de compartir), referencias SW/HW y componente de los módulos relevantes, ASAM/ROD, mapas de adaptación/canales y coding original, equipamiento pertinente, model year real y registro de una prueba funcional con DTC posterior. Los datos identificativos y números de serie se conservan fuera del repositorio y no se publican.

[↑ Índice](#índice)

## Archivos complementarios

- [Inventario y estado de las fuentes](SOURCES.md)
- [Matriz de compatibilidad](COMPATIBILITY.md)
- [Histórico de cambios](CHANGELOG.md)
- [Inventario CSV](tweaks.csv)
- [Plantilla de validación por coche](VALIDATION.md)
- [Catálogo original con tutoriales internos](Skoda_Fabia_NJ_Coding_Tweaks.md)

[↑ Índice](#índice)

## Lectura de datos en vivo

Esta sección toma como referencia el 1.0 TSI **DKLD**, ECU `04C 906 025 AR`, y el ABS `6C0 907 379 R`, ESP9.0i H04 0006, ya identificados en el Auto-Scan. Un Auto-Scan identifica centralitas y registra averías. Para confirmar los canales de cada versión hace falta su mapa de medidas o leerlos con el coche conectado. Los nombres e identificadores de búsqueda de esta sección son candidatos hasta que aparezcan con una lectura válida en esa unidad.

1. Guarda un **Auto-Scan** y, si hay una avería, su *freeze frame*. Así conservas las condiciones en las que se registró.
2. Selecciona la dirección del módulo y abre **Advanced Measuring Values**. En UDS, busca un término en inglés o un identificador `IDE…` y marca de tres a seis señales relacionadas para empezar. Para estas lecturas y los DTC normalmente puedes dejar **Security Access – 16** sin usar.
3. Usa **Save** para una captura o **Log → Start → Stop → Done** para un CSV. Anota si el motor estaba frío o caliente, régimen, unidades y condiciones de la prueba. Para medir en marcha, deja VCDS a un acompañante. Si los datos se actualizan despacio, reduce los canales. En UDS, `Group UDS requests` puede ayudar si las lecturas siguen siendo válidas.
4. Para inventariar qué ofrece tu coche, abre **Applications → Controller Channels Map**, selecciona una dirección (`01`, `17`, `19`, `03` o `44`) y exporta **Measuring Values** en CSV. Para conocer las opciones de configuración, exporta **Adaptations** por separado. Los mapas UDS requieren una interfaz compatible y el archivo ROD. Al compartirlos, elimina VIN, matrícula y números de serie del contenido y del nombre del fichero.

[Ross-Tech — valores avanzados](https://www.ross-tech.com/vcds/tour/adv-meas-blocks.php) · [Ross-Tech — mapas de canales](https://wiki.ross-tech.com/wiki/index.php/Control_Module_Maps) · [Ross-Tech — acceso de seguridad](https://www.ross-tech.com/vcds/tour/securityaccess.php)

[↑ Índice](#índice)

## Aceite y temperaturas

| Qué quieres ver | Dónde buscar en VCDS | Cómo interpretarlo |
|---|---|---|
| Nivel de aceite | `01 – Engine → Advanced Measuring Values`, busca `oil level`, `sump` o `oil level sensor`. `IDE00151` es un identificador de referencia de otro vehículo VAG. Comprueba también `17 – Instruments` si tiene medidas equivalentes. | Si aparece, comprueba unidad y validez. Puede ser un estado o una medida en mm. Usa la varilla como referencia para rellenar. No hay un canal numérico ni un menú Swing confirmado para este DKLD. |
| Temperatura de aceite | `01 → Advanced Measuring Values`, busca `engine oil temperature` o `IDE00196`. Distingue la temperatura del sensor de una etiqueta que diga `calculated`. | Sigue su evolución desde frío. Para mostrarla en el cuadro, busca `Display Oil Temperature` en `17 → Coding – 07 → Long Coding Helper`, byte 10, bit 1, si aparece con esa etiqueta. La fuente NJ no pide login. |
| Calidad del aceite | `17 → Adaptation – 10`, busca `ESI: oil quality` (`IDE00515` en cuadros VAG comparables). Consulta también `ESI` y `FIX` para días y distancia de servicio. | `Good` y `Poor` son opciones de la configuración de servicio. Viscosidad, combustible en el aceite, oxidación y metales de desgaste requieren análisis de una muestra. El cálculo de servicio flexible usa el historial de funcionamiento. |
| Presión de aceite | `01`, busca `oil pressure` y distingue `actual`, `specified` y `switch`. | Solo una lectura numérica real con unidad de presión permite compararla con la especificación del motor. El estado de un interruptor o una consigna aporta otra información. Si hay aviso rojo de presión, para el motor. |
| Refrigerante y admisión | `01`, busca `coolant temperature` (`IDE00025` como referencia), `radiator outlet`, `intake air temperature` y `charge air temperature`. `08 – HVAC` puede exponer temperatura exterior o de evaporador, según versión. | El G62 mide refrigerante del motor y el G83 corresponde a la salida del radiador cuando se expone el canal. La familia EA211 tiene puntos de medida de aire distintos antes del cuerpo de mariposa y en el colector. Compara los canales según su ubicación. |
| Caja de cambios | `02 – Auto Trans`, busca `temperature`, `clutch temperature` o `transmission fluid temperature`, si el Auto-Scan lista esa dirección. | Anota si es temperatura del fluido, electrónica o embrague calculado. En una caja manual sin módulo `02` no existe esa vía de lectura. |

Para verificar el nivel de aceite, estaciona en superficie horizontal, calienta el motor, apágalo y espera unos minutos. Limpia la varilla, introdúcela hasta el tope y vuelve a extraerla. El nivel debe quedar dentro de sus marcas. Tener temperatura en el cuadro o ver `TOG` en `ESI: Coding of Service Interval Extension` no confirma un nivel numérico disponible. Mantén `TOG` acorde con el sensor realmente instalado.

El [hilo de Ross-Tech sobre el nivel en pantalla](https://forums.ross-tech.com/index.php?threads/48762/) describe un Tiguan II que podía leer el nivel en mm con VCDS, mientras que su pantalla mostraba únicamente un estado. Para comprobar si el Swing ofrece una opción equivalente, abre `5F → Adaptation – 10`, busca `menu_display_oil_level` y registra los canales que aparezcan. La referencia `IDE04300-ENG117576` pertenece al Tiguan. Incluso si aparece una etiqueta similar, sigue pendiente comprobar si el Swing recibe y representa el nivel. El hilo no confirma una codificación para Fabia NJ.

[Škoda Fabia NJ 07/2020 — manual del propietario](https://www.manualzz.com/doc/54184032/skoda-fabia--2020-07--owner-manual) · [Volkswagen SSP 539 — sensores EA211](https://esperformance.net/ssp/vw/SSP_539_DE.pdf#page=18) · [Volkswagen SSP 224 — cálculo del servicio](https://www.vag-technique.fr/ext_files/ssp/vw/SSP_224_Service_Interval_Extension_Basics_for_LongLife_Service.pdf#page=20) · [Ejemplo VAG de los IDE de nivel y temperatura](https://static.nhtsa.gov/odi/tsbs/2023/MC-10233327-0001.pdf#page=3) · [VAG Coding — temperatura en el cuadro NJ](https://www.vag-coding.net/skoda/fabia-nj/fabia-nj-oil-temperature-on-odb/)

[↑ Índice](#índice)

## Estado y desgaste

| Componente | Dónde mirar | Qué puedes concluir |
|---|---|---|
| Bujías, bobinas e inyectores | `01` → `misfire` para cilindros 1–3, `lambda`, `fuel trim`, `fuel high pressure` y presión solicitada/real de la rampa. | Si un cilindro acumula fallos, anota si ocurre al arrancar en frío, al ralentí caliente o con carga. Contrasta con DTC y *freeze frame*. La causa puede ser chispa, inyección, admisión o compresión. El contador no indica vida restante. |
| Turbo, wastegate y admisión | `01` → `charge air pressure` o `boost`, `ambient pressure`, `charge pressure actuator`, `throttle valve` y `intake manifold pressure`. Busca también `IDE00190` (consigna) y `IDE00191` (real), documentados en otros VAG. | Compara consigna y lectura real con igual unidad y referencia. Si son absolutas, resta la presión atmosférica para obtener presión relativa. Una desviación sostenida orienta a comprobaciones de fugas, sensor o actuador. Un pico aislado no identifica la pieza. |
| Filtro de partículas de gasolina (GPF/OPF) | `01` → `particle filter`, `particulate filter`, `soot`, `differential pressure`, `exhaust gas temperature` y `regeneration`. Revisa **Readiness – 15** para el estado de los monitores disponibles. | Škoda confirma filtro de gasolina en los TSI del Fabia facelift. Si la ECU muestra hollín calculado o presión diferencial, registra también RPM y carga. Readiness indica si se completaron monitores, no gramos de hollín ni vida útil. Usa el apartado del filtro del manual NJ si aparece el aviso. |
| Batería de 12 V y carga | `19 – CAN Gateway` → `battery`, `voltage`, `current`, `temperature`, `state of charge` o `internal resistance`. La disponibilidad depende del gestor y del sensor de batería que aparezcan en el Auto-Scan. | El SOC estima la carga presente. Para valorar desgaste, registra condiciones de reposo y contrasta con una prueba de conductancia o carga adecuada para EFB/AGM. La tensión con el motor en marcha varía durante la gestión de carga. |
| ABS, ruedas y dirección | `03 – ABS` → `wheel speed`, `steering angle` o `brake pressure` cuando estén disponibles. `44 – Steering Assist` → `steering angle` o `steering torque`. | Sirve para contrastar sensores y reconocer una lectura incoherente. El control indirecto de neumáticos detecta cambios de rodadura, de modo que presión en bar y profundidad de dibujo se comprueban físicamente. |
| Pastillas, discos, correa, embrague manual y amortiguadores | Inspección, medidas físicas e historial. En el motor, `camshaft adjustment` y sus valores solicitado/real pueden ayudar si hay DTC de sincronización. | El EA211 usa correa de distribución. La fase del árbol no cuantifica su desgaste. Un aviso de pastillas, si equipado, indica un umbral. El espesor, el estado del disco y el comportamiento del embrague o la suspensión requieren comprobaciones específicas. |
| Embragues DSG, si equipa | `02` → `clutch`, `adaptation`, `slip`, `temperature`. | El deslizamiento, los puntos aprendidos y sus contadores ayudan a investigar síntomas si se interpretan con la documentación de la caja exacta. No hay una conversión universal a porcentaje de desgaste. |

[Ross-Tech — diagnóstico de fallos de combustión](https://wiki.ross-tech.com/wiki/index.php/Misfire_Diagnosis) · [Ross-Tech — correcciones de mezcla](https://wiki.ross-tech.com/wiki/index.php/Fuel_Trim_Info) · [Ejemplo VAG de IDE de sobrealimentación](https://static.nhtsa.gov/odi/tsbs/2023/MC-10236984-0001.pdf#page=4) · [Škoda — motor y filtro de gasolina del facelift](https://www.skoda-storyboard.com/en/press-kits/design-and-technology-update-for-the-skoda-fabia/engines-efficient-and-nippy-petrol-engines-meet-the-strictest-emission-standards/) · [Škoda — manual NJ, filtro y neumáticos](https://www.manualzz.com/doc/54184032/skoda-fabia--2020-07--owner-manual)

[↑ Índice](#índice)

## Mantenimiento con VCDS

| Operación | Ruta y acceso | Cuándo usarla |
|---|---|---|
| Consultar o reiniciar el aviso de servicio | **SRI Reset** lee los valores actuales del cuadro. Guarda el registro con **Save to logfile** para consultarlos. Para escribir, elige el perfil de aceite `ESI/OIL` o de inspección `FIX/INSP` que corresponda y pulsa **Perform SRI**. Sin código numérico en la ruta documentada. | Reinicia únicamente el servicio realizado y conserva el régimen fijo o flexible que corresponda al coche. |
| Registrar batería de 12 V | `19 → Adaptation – 10 → Battery adaptation` si está disponible. Los UDS pueden mostrar `IDE03256-MAS06105` (Ah), `…MAS06106` (tecnología), `…MAS06107` (fabricante) y `…MAS06108` (serie). En otros datasets las etiquetas cambian. Ross-Tech no indica login en su ruta UDS. | Batería nueva, con datos de su etiqueta. Para EFB, selecciona `EFB`. `Fleece` puede ser la denominación de AGM. Véase F15. |
| Reaprendizaje de la mariposa | `01 → Basic Settings – 04`, busca `Checking throttle valve adaptation` (`IDE00754` en UDS documentados por Ross-Tech). La ruta genérica no incluye código. En el DKLD se debe confirmar rutina y acceso con las instrucciones de su ECU. | Tras limpiar o sustituir el cuerpo, si lo requiere el procedimiento de reparación. En la ruta genérica de Ross-Tech, contacto dado, motor parado, pedal suelto, batería ≥11,5 V y sin DTC de motor. Comprueba `Finished Correctly` antes de cerrar. |
| Actuador del turbo V465 e inyectores | El índice técnico para `04C906025AR` lista ajuste del actuador y rutinas de adaptación tras sustitución de un inyector. Los IDs y códigos no se pudieron corroborar en la documentación pública para el DKLD. | Tras sustituir la pieza, confirma el procedimiento específico antes de iniciar el ajuste. Los códigos IMA/ISA de TDI no se aplican aquí. El catálogo de la ECU también lista rutinas genéricas que pueden no corresponder al hardware instalado. |

[Ross-Tech — SRI](https://www.ross-tech.com/vcds/tour/sri-reset.php) · [Ross-Tech — batería](https://wiki.ross-tech.com/wiki/index.php/Battery_Replacement) · [Ross-Tech — mariposa](https://wiki.ross-tech.com/wiki/index.php/Throttle_Body_Alignment_%28TBA%29) · [Vis4VAG — índice de operaciones para la referencia de ECU](https://diagnostics.vis4vag.com/en/engines/uds-engines-by-part-number/a-7223-01-01-engine-ev-ecm10tfs01104c906025ar-003003/?pn=04C906025AR)

[↑ Índice](#índice)

## Dinámica y potencia

| Ajuste publicado | Ruta y Security Access – 16 | Efecto y evidencia |
|---|---|---|
| XDS (43) | `03 → Adaptation – 10 → Expanded electronic differential lock`, código `20103` publicado. | La intervención de freno cambia entre niveles cuando el controlador los admite. `Strong` aplicado según el propietario. No hay un registro comparativo ni una ganancia de potencia asociada. |
| Respuesta del pedal (45) | `44 → Adaptation – 10 → Driving profile switchover`, código `19249` publicado. | La fuente NJ muestra un modo directo controlado por umbral. Un usuario de Fabia III describió un cambio pequeño y dudoso. La ruta corresponde a dirección y no documenta una modificación de los mapas del motor. |
| Asistencia de dirección (46) | `44 → Adaptation – 10 → Characteristic curve of steering assistance`, código `19249` publicado. | `Comfort` o `Dynamic` cambian el esfuerzo del volante si la unidad ofrece ambos. Un propietario notó más peso en Dynamic. Si el coche ya gestiona la asistencia con perfiles, conserva el control por perfil. |
| Hill Start Assist (44) | `03 → Adaptation – 10 → Hill Start Assistant`, sin login en la receta NJ. | `Early`, `Normal` y `Late` ajustan el comportamiento cuando la función ya existe. Wirer reporta un canal adicional de umbral de pendiente en un NJ de 2016, sin confirmar para el ESP9.0i del coche. |
| Secado de discos (42) y selector ESC (F14) | `40304` está publicado para `03 → Adaptation → Brake disc drying`. F14 describe codificación ABS de un NJ anterior, sin acceso específico verificado para este coche. | Ajustes del sistema de frenos y estabilidad. Una etiqueta de menú o un código aceptado no valida el comportamiento del sistema. |

Los códigos de la tabla son los que publican las fichas para la función indicada. Si el canal o la etiqueta difieren, comprueba la ayuda emergente de VCDS y el procedimiento del módulo. No hay un código universal para `03`, `44` o `01`.

**Potencia del DKLD.** Ross-Tech indica que VCDS no permite cambiar los mapas de presión del turbo, encendido e inyección para ganar potencia. El diagrama de la familia EA211 1.0 TSI muestra sensores de presión y temperatura en admisión. Un valor de masa de aire, si el software lo expone, puede ser calculado. No se ha encontrado una adaptación de caudal o presión que aumente la potencia en `04C 906 025 AR`. Los ajustes de mariposa y del actuador V465 sirven para calibrar las piezas tras una intervención. Las distintas potencias anunciadas por Škoda son versiones de motor, sin evidencia de un selector VCDS entre ellas.

Para investigar una pérdida de prestaciones, guarda dos CSV cortos en condiciones comparables con motor caliente. En uno registra RPM, posición de pedal, mariposa, presión de carga solicitada y real, y presión ambiente. En el otro registra RPM, presión de rampa solicitada y real, lambda y fallos de combustión. Conserva los DTC y anota marcha, temperatura y unidades. El par mostrado por la ECU es una estimación. Una diferencia de potencia requiere una medición comparable en banco.

[VAG Coding — XDS](https://www.vag-coding.net/skoda/fabia-nj/fabia-nj-electronic-differential-lock-xds/) · [Pedal](https://www.vag-coding.net/skoda/fabia-nj/fabia-nj-increase-gas-pedal-sensitivity/) · [Dirección](https://www.vag-coding.net/skoda/fabia-nj/fabia-nj-modifying-power-steering-hardness/) · [Hill Start Assist](https://www.vag-coding.net/skoda/fabia-nj/fabia-nj-hill-start-assist/) · [Secado de discos](https://www.vag-coding.net/skoda/fabia-nj/fabia-nj-brake-disc-drying/) · [Experiencia de un propietario](https://www.briskoda.net/forums/topic/515186-coding-questions/) · [Ross-Tech — límites de VCDS para reprogramar motor](https://wiki.ross-tech.com/wiki/index.php/VAG-COM-FAQ-1.12)

[↑ Índice](#índice)

## Fuentes

- [BRISKODA — Definitive VCDS / OBD11 / Carista list for Fabia III](https://www.briskoda.net/forums/topic/492377-the-definitive-vcds-obd11-carista-list-for-the-fabia-iii/) — lista comunitaria publicada en 2021.
- [VAG-Coding — índice Fabia NJ](https://www.vag-coding.fr/category/skoda/fabia-nj/) — índice en francés, mutable; su procedimiento nuevo se describe arriba.
- [ANKK-Vagcom — descender el espejo al dar marcha atrás](https://ankk-vagcom.com/fabia-nj-abaisser-le-retroviseur-passager-lors-de-la-marche-arriere/) y [plegado eléctrico de espejos](https://ankk-vagcom.com/fabia-nj-rabattre-automatiquement-les-retroviseurs/) — artículos de 2015, configuraciones NJ antiguas.
- [Wirer.sk — VCDS coding Fabia III 2016 v2.2](https://wirer.sk/vcds2-2/) y [v2.1](https://wirer.sk/vcds2-1/) — manuales específicos de Fabia III, principalmente vehículo 2016.
- [Škoda Storyboard — producción del Fabia revisado](https://www.skoda-storyboard.com/en/press-releases/production-of-revised-skoda-fabia-begins-in-mlada-boleslav/) — fecha/contexto de facelift, no guía de coding.
- [Ross-Tech — Auto-Scan](https://www.ross-tech.com/vcds/tour/autoscan.php), [Adaptation](https://www.ross-tech.com/vcds/tour/adaptation_screen.html), [Control Module Maps](https://wiki.ross-tech.com/wiki/index.php/Control_Module_Maps) y [SFD](https://wiki.ross-tech.com/wiki/index.php/SFD) — procedimiento y limitaciones de herramienta.
- La lista extendida y las fuentes de acceso limitado constan en [SOURCES.md](SOURCES.md).

[↑ Índice](#índice)
