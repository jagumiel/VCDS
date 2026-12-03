# Guía avanzada de codificación VCDS — Škoda Fabia III NJ (MY2021)

**Vehículo de referencia:** Fabia III tipo NJ facelift, alrededor de MY2021. **Plataforma:** PQ26. Se omiten VIN, matrícula, número de bastidor, números de serie y otros identificadores del vehículo. **Estado:** guía de investigación. Se recibió y revisó un Auto-Scan, pero no se incluye ni transcribe aquí; faltan mapas de adaptación/canales y ninguna ficha del catálogo queda validada solo por ese log.

> Esta guía separa lo documentado de lo demostrado en un vehículo. «Fabia NJ» en un artículo puede abarcar años, acabados y módulos muy distintos. No cambies coding o adaptation si tu centralita no presenta el módulo/canal exacto, si no conoces el valor original o si la modificación afecta a seguridad, homologación o emisiones.

## Índice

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
| Hallazgos comunitarios | 13 entradas comparadas, incluyendo Briskoda, ANKK y varios duplicados/dependencias | [Hallazgos 01–13](Skoda_Fabia_NJ_Coding_Tweaks.md#additional-community-findings-briskoda-and-other-sources) |
| Climatización | velocidad del ventilador en modo Auto (requiere Climatronic) | [Ficha nueva](#hallazgo-nuevo-pantalla-de-ventilador-en-auto) |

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

## Preparación, copia y reversión

1. Trabaja con una interfaz y una versión de VCDS compatibles; batería en buen estado y, si el trabajo se prolonga, fuente estabilizada apropiada. Estaciona el coche, freno aplicado y consumidores no necesarios apagados.
2. Antes de cambiar nada, guarda el Auto-Scan completo con fecha, VIN parcialmente oculto si se comparte, y estado inicial de averías. Registra referencia HW/SW, componente, ASAM/ROD y coding de cada módulo pertinente.
3. Exporta mapas de adaptación/canales del vehículo y guarda capturas o transcripciones de cada valor original. Ross-Tech advierte que no siempre hay una forma de reconstruir valores de adaptación desconocidos; guardar Auto-Scan y valores antes del cambio es imprescindible. [Adaptation](https://www.ross-tech.com/vcds/tour/adaptation_screen.html).
4. Cambia una sola función cada vez. Anota dirección de módulo, método, byte/bit o nombre IDE/ENG, valor anterior/nuevo, fecha, resultado funcional y DTC nuevo.
5. Apaga y vuelve a encender el encendido según requiera el módulo. Comprueba luces/avisos solo con el vehículo estacionado. Relee DTC y confirma que la función es real y estable.
6. Para revertir, restaura exactamente el valor registrado en esa unidad; después vuelve a leer DTC. No uses «canal 00» como mecanismo general de deshacer: su comportamiento no equivale a recuperar el valor previo de cada adaptación.
7. No alteres ABS/ESC, airbag, frenos, emisiones, antirobo, calibraciones ni listas de instalación sin procedimiento oficial y conocimiento adecuado. No cambies valores PR/configuración de hardware para hacer creer a la red que un componente no existe.

## Niveles de evidencia

Las letras A–F miden la evidencia de compatibilidad, no la facilidad o seguridad. Cada ficha debería llevar también estado de validación: **pendiente**, **probada en un coche con identificación publicada**, o **probada en esta unidad**. Por ahora esta última categoría está vacía.

En el catálogo inglés existente, 32 de las fichas originales aún conservan una nota de procedimiento genérica porque el artículo fuente no permitió recuperar pasos verificables. Son marcadores de función y no constituyen tutoriales accionables; no seguirlas como si describiesen una ruta VCDS específica. El inventario consolidado contiene 61 entradas originales y 13 incorporaciones comunitarias, incluyendo el Climatronic Auto y el espejo en marcha atrás; el total no implica que esas funciones sean activables en el vehículo.

## Hallazgo nuevo: pantalla de ventilador en Auto

**ID:** VC-NEW-01. **Función:** mostrar el nivel/velocidad del soplador mientras Climatronic está en modo automático. **Módulo requerido:** 08 – Auto HVAC / Climatronic. No aplica a climatización manual y puede no existir en el módulo instalado. **Fuente:** artículo de VAG-Coding específico de Fabia NJ. **Evidencia:** C (familia NJ; sin Auto-Scan identificable ni año de prueba). **Validación MY2021:** pendiente. [Fuente consultada](https://www.vag-coding.fr/skoda/fabia-nj/fabia-nj-affichage-de-la-vitesse-de-ventilation-en-mode-auto/).

**Pasos publicados por la fuente:**

1. Con motor apagado y contacto quitado, conecta el interfaz VCDS; pon el contacto y abre VCDS.
2. Selecciona **08 – Climatronic** (o **08 – Auto HVAC**, según etiquetas disponibles).
3. Abre **Coding – 07 → Long Coding Helper**.
4. Selecciona **Byte 8** y habilita **Bit 0**, etiqueta `Blower Display in Auto Operation active`.
5. Guarda el coding solo si el controlador muestra exactamente esa opción. Anota el coding original, cicla encendido y comprueba la pantalla en modo Auto. Si el canal/bit/etiqueta no coincide, cancela; no fuerces el valor.

La publicación no identifica referencias concretas de hardware/software ni demuestra funcionamiento en MY2021. No se ha encontrado corroboración independiente en fuentes primarias; por ello queda como candidato, no como tweak validado.

## Resultados de la revisión del foro Briskoda

Se revisó el post principal completo accesible, publicado en 2021 y editado el 24 de julio de 2021. Contiene varias codificaciones adaptadas de otros usuarios y herramientas; no es una especificación oficial de Škoda. Las entradas nuevas que añade el borrador son: timbre de llave en contacto, sensibilidad de Auto Light, DRL que se atenúan con el intermitente, Coming/Leaving Home con DRL sin antinieblas, alternativa sin sensor de luz, atenuación de matrícula con portón abierto, luz ámbar de espejos con luz interior, trayectoria OPS, barrido de cortesía trasero, activación de Hill Hold y codificación de antinieblas tras retrofit. El nuevo punto 12 procede de la revisión VAG-Coding, y el punto 13 de la documentación ANKK-Vagcom para bajar el retrovisor al dar marcha atrás.

La lectura del hilo francés Caradisiac aportó además un testimonio de un Combi TSI 110 fechado el 17/10/2018: el usuario declara haber activado Hill Hold (con errores que tuvo que borrar), la indicación de cantidad de repostaje y un cambio en el filtrado/respuesta del acelerador. Es evidencia de un facelift, pero faltan Auto-Scan, ECU/HW/SW y el procedimiento completo del acelerador; se registra como B anecdótico en la matriz, no como prueba de MY2021 ni instrucción replicable. El mismo foro advierte que el HVAC agrupa parámetros de forma distinta al Golf; por ello no se extrapola coding de otros modelos.

El hilo describe duplicados del catálogo existente: needle sweep, Lap Timer, cantidad para repostar, logo Bolero, menú de posición de servicio del limpiaparabrisas, bloqueo automático, intermitencias acústicas, recordatorio del cinturón, cornering, limpialuneta en marcha atrás y varias funciones CH/LH. La lectura cruzada de ANKK-Vagcom añade el descenso del espejo del pasajero en marcha atrás (hallazgo 13); su procedimiento data de 2015 y muestra un módulo de puerta concreto. Para Start/Stop el hilo propone un método alternativo que cambia la configuración declarada del Gateway/PR; se excluye como procedimiento recomendado, pues puede falsear el equipamiento instalado. También afirma que la apertura de ventanillas por pulsación prolongada no funciona en este diseño Fabia; existe un catálogo comercial que la contradice, así que permanece contradictoria y no recomendada.

Todas las instrucciones del foro conservan el nivel de confianza limitado a la fuente comunitaria. En especial, el byte/bit de Hill Hold es inconsistente entre vehículos; una activación de aviso temporal no es prueba de que la función funcione correctamente. No ejecutar el procedimiento por esta guía.

## Funciones candidatas y exclusiones

- **OBDeleven One-Click Apps:** catálogo identifica nombres de funciones, pero no sus equivalentes VCDS. Se registran como E hasta que exista canal y procedimiento VCDS corroborado. No inferir codificaciones desde el nombre de la app.
- **Apertura confort desde mando:** fuentes discrepan; el hilo Briskoda dice que la arquitectura de ventanillas/cableado de este Fabia no lo permite. No recomendar sin evidencia específica de puerta, BCM y prueba de vehículo.
- **Antinieblas tras retrofit:** no es una activación de software aislada. Necesita lámparas, cableado, circuito protegido y comprobar legalidad/diagnóstico de lámparas.
- **Start/Stop:** no replicar la técnica que recodifica el Gateway como si el sistema no estuviera instalado. La ausencia de una función de confort no justifica mentir sobre configuración de hardware.
- **Hill Hold / XDS / frenos / ESC:** sistemas de dinámica y frenado; requieren evidencia exacta de hardware y software, diagnóstico y validación apropiada. Los listados de usuarios no bastan.
- **Espejo del pasajero al dar marcha atrás:** ANKK publica una receta de 2015 para módulo de puerta identificado, con requisitos de memoria de posición y selector en R. Se añadió como F13, clase C; no asumir que el facelift MY2021 tenga los mismos bits.
- **CarPlay, USB o MIB2:** dependen de unidad principal, licencias/activaciones, puertos y cableado; el coding por sí solo no garantiza disponibilidad.
- **Opciones de iluminación:** dependen de la matriz de salidas del BCM y el tipo de lámpara. No copiar números `Leuchte` entre versiones sin cotejar mapas y carga.

## Límites de la investigación

La auditoría y estado de cada fuente está en [SOURCES.md](SOURCES.md). Entre las limitaciones importantes: el hilo alemán SkodaCommunity en la página 30 devuelve 403; el manual Wirer 2.2 está en una página demasiado grande para extraer completo mediante el lector web; la categoría francesa actual enlaza procedimientos que cambian con el tiempo. Aunque se recibió un Auto-Scan, este no aporta mapas de canales ni verifica funcionalmente los tweaks. Los artículos de terceros y foros se citan como afirmaciones de esas fuentes, no como verificación en el vehículo.

## Qué datos faltan para validar el coche

Para elevar una función a A, hacen falta: Auto-Scan VCDS completo (con VIN y matrícula eliminados antes de compartir), referencias SW/HW y componente de los módulos relevantes, ASAM/ROD, mapas de adaptación/canales y coding original, equipamiento pertinente, model year real y registro de una prueba funcional con DTC posterior. Los datos identificativos y números de serie se conservan fuera del repositorio y no se publican.

## Archivos complementarios

- [Inventario y estado de las fuentes](SOURCES.md)
- [Matriz de compatibilidad](COMPATIBILITY.md)
- [Histórico de cambios](CHANGELOG.md)
- [Inventario CSV](tweaks.csv)
- [Plantilla de validación por coche](VALIDATION.md)
- [Catálogo original con tutoriales internos](Skoda_Fabia_NJ_Coding_Tweaks.md)

## Fuentes

- [BRISKODA — Definitive VCDS / OBD11 / Carista list for Fabia III](https://www.briskoda.net/forums/topic/492377-the-definitive-vcds-obd11-carista-list-for-the-fabia-iii/) — lista comunitaria publicada en 2021.
- [VAG-Coding — índice Fabia NJ](https://www.vag-coding.fr/category/skoda/fabia-nj/) — índice en francés, mutable; su procedimiento nuevo se describe arriba.
- [ANKK-Vagcom — descender el espejo al dar marcha atrás](https://ankk-vagcom.com/fabia-nj-abaisser-le-retroviseur-passager-lors-de-la-marche-arriere/) y [plegado eléctrico de espejos](https://ankk-vagcom.com/fabia-nj-rabattre-automatiquement-les-retroviseurs/) — artículos de 2015, configuraciones NJ antiguas.
- [Wirer.sk — VCDS coding Fabia III 2016 v2.2](https://wirer.sk/vcds2-2/) y [v2.1](https://wirer.sk/vcds2-1/) — manuales específicos de Fabia III, principalmente vehículo 2016.
- [Škoda Storyboard — producción del Fabia revisado](https://www.skoda-storyboard.com/en/press-releases/production-of-revised-skoda-fabia-begins-in-mlada-boleslav/) — fecha/contexto de facelift, no guía de coding.
- [Ross-Tech — Auto-Scan](https://www.ross-tech.com/vcds/tour/autoscan.php), [Adaptation](https://www.ross-tech.com/vcds/tour/adaptation_screen.html), [Control Module Maps](https://wiki.ross-tech.com/wiki/index.php/Control_Module_Maps) y [SFD](https://wiki.ross-tech.com/wiki/index.php/SFD) — procedimiento y limitaciones de herramienta.
- La lista extendida y las fuentes de acceso limitado constan en [SOURCES.md](SOURCES.md).
