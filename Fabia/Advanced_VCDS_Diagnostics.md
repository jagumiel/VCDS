# Diagnóstico avanzado con VCDS · Fabia III NJ facelift

**MY2021 · 1.0 TSI DKLD · Swing MIB**  
La [guía del coche](Guia_Avanzada_VCDS_Fabia_NJ_MY2021.md#lectura-de-datos-en-vivo) recoge del Auto-Scan el motor `04C 906 025 AR` y el ABS `6C0 907 379 R`, ESP9.0i H04 0006. El propietario identifica la radio como Swing y ha seleccionado XDS Strong. Para otro NJ, comprueba primero las referencias de tu unidad.

**Cómo leer esta guía.** Las palabras en inglés sirven para filtrar. Los identificadores IDE son pistas de búsqueda pendientes de validar en este coche. Si falta un canal, anota «no localizado». Si aparece sin lectura válida, anota el estado literal. Ninguno de los dos casos equivale a cero. Las comprobaciones son de lectura y no requieren introducir códigos de acceso por adelantado.

## Índice

- [01 · Sesión inicial](#sesión-inicial) — Conservar averías y obtener los mapas.
- [02 · Registro de ruta](#registro-de-ruta) — Crear CSV útiles y comparar dos recorridos.
- [03 · Aceite y temperaturas](#aceite-y-temperaturas) — Nivel, calidad, cuadro y calentamiento.
- [04 · Motor DKLD](#motor-dkld) — Tirones, encendido, mezcla y presión de combustible.
- [05 · Turbo y respuesta](#turbo-y-respuesta) — Comparar consigna y presión real.
- [06 · Batería y Start/Stop](#batería-y-startstop) — Carga, arranque e inhibiciones.
- [07 · Frenos y dirección](#frenos-y-dirección) — ESP9.0i, XDS y velocidades de rueda.
- [08 · Swing y carrocería](#swing-y-carrocería) — Logo, iluminación y climatización.
- [09 · Desgaste y mantenimiento](#desgaste-y-mantenimiento) — Qué se puede medir y cómo guardar el historial.

## Sesión inicial

1. Aparca, inmoviliza el coche y da contacto con el motor parado. Conecta la interfaz y abre **Options → Test → Save**. Para una sesión larga utiliza alimentación de apoyo adecuada.
2. En **Auto-Scan** selecciona el chasis correspondiente al NJ o la detección automática si funciona. Pulsa **Start → Save**. Conserva el original en privado antes de borrar nada. Anota kilometraje, fecha, referencias SW/HW, componente, ASAM y ROD.
3. En **Select → módulo → Fault Codes – 02** guarda el código completo y, cuando estén disponibles, estado, frecuencia, kilometraje y datos congelados. Para una avería intermitente busca las condiciones en las que ocurrió antes de intentar reproducirla.
4. Vuelve a **Applications → Controller Channels Map**. Introduce una dirección individual, primero `01`. Elige **Measuring Values** o **Measuring Blocks** según versión, salida **CSV** y **Go**. Repite con **Adaptations** para consultar ajustes. Busca los archivos en la carpeta de registros de VCDS.
5. Prioriza `03` para frenos y `17` para instrumentos. Añade `19`, `09`, `44`, `5F` y `08` según figuren en el escaneo. En UDS, si falta el ROD adecuado o la interfaz no admite el mapa, documenta esa limitación. Un mapa es una instantánea y puede omitir señales.
6. Guarda los CSV por fecha y dirección. Busca por fragmentos de nombre y conserva la fila completa con su unidad. Elimina identificadores personales y números de serie de cualquier extracto que compartas.

[Ross-Tech · Auto-Scan](https://www.ross-tech.com/vcds/tour/autoscan.php) · [Mapas y requisitos UDS](https://wiki.ross-tech.com/wiki/index.php/Control_Module_Maps) · [Índice](#índice)

## Registro de ruta

1. En **Select → 01 – Engine → Advanced Measuring Values** marca un grupo pequeño de señales del apartado correspondiente. Comprueba unidades y que los valores se actualizan.
2. Pulsa **Log → Browse**, elige un nombre nuevo, por ejemplo `01_frio_2026-12-14.csv`, y pulsa **Start**. Registra unos segundos antes del evento. Usa **Marker** para señalarlo si está disponible.
3. Durante la marcha, un acompañante maneja el equipo. Si vas solo, inicia y termina el registro estacionado y deja el portátil sujeto. Al terminar pulsa **Stop → Done, Close**.
4. Abre el CSV conservando las cabeceras, unidades y marcas de tiempo. Si hay pocos puntos durante el síntoma, repite con menos señales. Cada sesión recoge los valores solicitados a esa centralita. Dos CSV de módulos distintos pueden tener tiempos de inicio diferentes.
5. Para comparar, repite en condiciones similares de temperatura, marcha, pendiente y carga. Anota si estaba conectado el aire acondicionado. Conserva también un tramo sin el síntoma.

[Ross-Tech · Selección de medidas](https://www.ross-tech.com/vcds/tour/adv-meas-blocks.php) · [Registro CSV](https://www.ross-tech.com/vcds/tour/logging.php) · [Índice](#índice)

## Aceite y temperaturas

1. **Nivel físico.** En terreno horizontal sigue las condiciones de comprobación del manual del coche. Con el motor apagado deja escurrir el aceite, limpia la varilla, insértala a fondo y vuelve a leerla. Anota la posición entre las marcas y el tiempo de espera.
2. **Nivel electrónico.** Con contacto busca en `01` y después en `17` los términos `oil level`, `oil fill`, `Ölstand` y `validity`. Si aparece una lectura en mm, registra también la validez y las condiciones exigidas. Un estado binario solo permite observar el aviso. No hay conversión documentada de mm a litros para este cárter.
3. **Swing.** Consulta el mapa de adaptaciones de `5F` buscando `menu_display_oil_level`. El [caso de Ross-Tech](https://forums.ross-tech.com/index.php?threads/48762/) corresponde a un Tiguan II. Ni ese ejemplo ni una etiqueta de menú demuestran que el Swing muestre un nivel numérico.
4. **Calidad.** En el mapa de `17` filtra `ESI`, `oil quality` y `FIX`. Guarda por separado la configuración de servicio y los días y distancias desde la revisión o hasta ella, según el nombre exacto. `Good/Poor` configura el régimen de mantenimiento. Para conocer dilución, viscosidad o metales hace falta analizar una muestra.
5. **Calentamiento.** Tras una noche parado, registra en `01` las rpm, `coolant temperature` (`IDE00025`), `engine oil temperature` (`IDE00196`) e `intake air temperature`. Anota la temperatura ambiente antes de arrancar. Repite al final del trayecto. Una señal calculada puede diferir de una medida directa. Si el aceite aparece más tarde, comprueba cuándo pasa a válido.
6. Si una temperatura parece anómala, guarda los DTC y repite en frío. Distingue la salida del radiador (`radiator outlet`) del refrigerante del motor. El cuadro puede mostrar una indicación estabilizada. Para investigar una diferencia usa siempre el mismo punto de medida.

[Referencias de aceite y servicio](Guia_Avanzada_VCDS_Fabia_NJ_MY2021.md#aceite-y-temperaturas) · [Índice](#índice)

## Motor DKLD

En **01 → Advanced Measuring Values** haz tres registros separados. Guarda los fallos antes de arrancar. Si el motor acusa fallos intensos o parpadea el testigo de motor, interrumpe la prueba de carga.

| Síntoma | Señales que buscar | Procedimiento |
|---|---|---|
| Ralentí irregular | `engine speed`, `misfire` de cilindros 1, 2 y 3, estado de detección | Registra el primer minuto en frío y otro minuto en caliente. Anota los incrementos de cada contador mientras la detección esté activa. Comprueba si se reinician al cambiar de ciclo. |
| Consumo o mezcla anómalos | `lambda specified`, `lambda actual`, `short term`, `long term`, estado de regulación | Con motor caliente y regulación activa, compara ralentí estable y marcha sostenida. Distingue lambda, porcentaje y factor. Separa las retenciones con corte de combustible. |
| Tirón al acelerar | `fuel high pressure specified`, `actual`, rpm y pedal | Compara las dos presiones del mismo circuito y en la misma unidad alrededor del tirón. Repite para determinar si el desfase coincide con el síntoma. |

Si aumentan los fallos de un cilindro, conserva el DTC y las condiciones de aparición. Encendido, inyección y compresión son hipótesis que requieren comprobaciones independientes. Los contadores no indican el porcentaje de desgaste de una bujía ni la suciedad de un inyector.

El [catálogo de la referencia 04C906025AR](https://diagnostics.vis4vag.com/en/engines/uds-engines-by-part-number/a-7223-01-01-engine-ev-ecm10tfs01104c906025ar-003003/?pn=04C906025AR) identifica una variante ASAM. Comprueba su versión en el escaneo antes de usarla como referencia. Las rutinas posteriores a una sustitución no constituyen una limpieza periódica.

[Índice](#índice)

## Turbo y respuesta

1. En `01` selecciona rpm, posición del pedal, `charge air pressure specified` y `actual` (posibles `IDE00190` y `IDE00191`) y presión ambiente. Distingue la presión del colector de la de sobrealimentación.
2. Con contacto y motor parado compara las presiones absolutas con la atmosférica local. Comprueba si el canal ya expresa presión relativa antes de restar nada.
3. Con motor caliente registra un tramo de aceleración progresiva y otro de carga estable. Representa consigna y lectura frente al tiempo. Si ambas son absolutas, calcula la diferencia como real menos solicitada. Para obtener sobrepresión resta la atmosférica a la absoluta.
4. Ejemplo ilustrativo con 1.600 mbar absolutos reales, 1.650 solicitados y 980 ambientales. La desviación es −50 mbar y la sobrepresión es 620 mbar. Estas cifras solo ilustran el cálculo.
5. Si el desfase se repite bajo carga estable, guarda los DTC y busca en otra pasada `charge pressure actuator` solicitado y real. Un desfase aislado al soltar el pedal no identifica una avería del turbo.

Para estudiar la respuesta registra pedal, mariposa y par solicitado si existe. Sus escalas pueden diferir. El registro no mide potencia en banco. [Dinámica y límites de VCDS](Guia_Avanzada_VCDS_Fabia_NJ_MY2021.md#dinámica-y-potencia) · [Índice](#índice)

## Batería y Start/Stop

1. Localiza en el escaneo el gestor o subsistema de batería. Empieza por `19 – CAN Gateway`. Filtra `battery`, `voltage`, `current`, `charge level`, `temperature` e `internal resistance`. Si solo hay tensión de alimentación en `01` o `09`, identifícala como tal.
2. Guarda una captura antes de arrancar. Abrir el coche y dar contacto despierta consumidores. Para medir tensión de reposo real usa un multímetro en bornes con el vehículo en reposo.
3. Registra el arranque y el ralentí. Con el motor en marcha conecta y desconecta la luneta térmica. Observa tensión y corriente, comprobando la convención del signo. El muestreo de VCDS puede perder el mínimo de arranque.
4. Si Start/Stop no interviene, busca en `01` los términos `start/stop`, `inhibit`, `prevent` y `restart`. Guarda el motivo literal en la parada y distingue impedimento de parada de petición de rearranque. Contrasta con carga, temperatura y demanda de climatización.
5. El SOC estima la carga presente. Para decidir una sustitución contrasta con una prueba de batería ajustada a su tecnología y corriente nominal. El registro de batería nueva se reserva para el reemplazo.

[Registro F15](Skoda_Fabia_NJ_Coding_Tweaks.md#forum-15) · [Ross-Tech · Batería](https://wiki.ross-tech.com/wiki/index.php/Battery_Replacement) · [Índice](#índice)

## Frenos y dirección

1. En **03 → Fault Codes** guarda incidencias del ESP9.0i. En medidas busca las cuatro `wheel speed`. En parado comprueba que indiquen cero. Registra después un tramo recto a velocidad baja y constante. Si una rueda pierde señal repetidamente, anota cuál y cuándo. Las diferencias en curva son esperables.
2. Para documentar [XDS 43](Skoda_Fabia_NJ_Coding_Tweaks.md#tweak-43), filtra el mapa de adaptaciones de `03` por `XDS`, `expanded electronic differential lock` o `Differenzialsperre`. Guarda la fila si existe. El propietario indicó Strong. La sensación de frenado en curva por sí sola no identifica qué función intervino.
3. En `03` o `44`, según disponibilidad, busca `steering angle` y `steering torque`. Con las ruedas rectas registra la referencia y observa si la lectura cambia de forma continua con pequeños movimientos. Una desviación requiere comprobar centrado, geometría y DTC antes de plantear ajustes básicos.
4. Para revisar [pedal 45](Skoda_Fabia_NJ_Coding_Tweaks.md#tweak-45) y [dirección 46](Skoda_Fabia_NJ_Coding_Tweaks.md#tweak-46), conserva el nombre del módulo y el valor leído. Un canal de asistencia en `44` no permite deducir el mapa de par del DKLD.

[Índice](#índice)

## Swing y carrocería

- **Logo Monte Carlo.** En `5F` guarda componente, software, coding y DTC. Localiza en el historial privado el cambio a `07` y su valor previo. Compara el arranque tras reposo con un simple encendido de pantalla. Si sigue igual, registra «sin cambio visible». El valor aceptado no demuestra que el Swing incluya el gráfico de Bolero.
- **Luces.** En `09` guarda el fallo y su lado. Busca en medidas `light switch` y el nombre de la función. Con el coche parado compara orden, estado comunicado y lámpara real. Si falta una de esas señales, anota lo observable. Evita trasladar asignaciones de salidas del 5E.
- **Climatización.** Si aparece `08`, registra temperatura exterior, evaporador, petición del compresor y motivo de desconexión si existen. Con ventilación fija compara A/C apagado y encendido. Una petición activa no acredita por sí sola la carga correcta de refrigerante.

[Índice](#índice)

## Desgaste y mantenimiento

| Elemento | Evidencia útil | Comprobación complementaria |
|---|---|---|
| Pastillas y discos | Aviso si equipa sensor, DTC de frenos | Medir espesores y comparar con los límites de la referencia instalada. |
| Embrague y transmisión | Identificar la caja antes de seleccionar una rutina. Si es manual, comparar rpm y velocidad en la misma marcha ya acoplada. | Investigar variaciones repetidas sin cambio de marcha ni pérdida de adherencia. No aplicar valores de embragues DSG del Octavia. |
| Filtros | Identificar primero el componente y sus sensores. Para partículas buscar `particle filter` y presión diferencial solo si corresponde al equipamiento. | Confirmar instalación y plan de mantenimiento. No extrapolar masas de hollín ni rutinas de regeneración de un TDI. |
| Kilometraje | Comparar lectura actual, escaneos previos y kilometraje de averías fechadas si existe. | Contrastar con ITV y facturas. Varias unidades pueden compartir el mismo dato. |

**Ficha para repetir la sesión**

```text
Fecha y km | condiciones ambientales | motor frío/caliente
Dirección | SW/HW | ASAM y versión | ROD
Nombre exacto e IDE | unidad | validez | valor inicial y final
Síntoma | segundo del CSV | DTC y condiciones | siguiente comprobación
```

[Operaciones de mantenimiento](Guia_Avanzada_VCDS_Fabia_NJ_MY2021.md#mantenimiento-con-vcds) · [Índice](#índice)
