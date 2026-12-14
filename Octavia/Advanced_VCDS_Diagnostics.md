# Diagnóstico con VCDS · Octavia III 5E facelift

[Inicio](README.md) · [Ajustes VCDS](Skoda_Octavia_5E_Coding_Tweaks.md) · [Ficha de validación](VALIDATION.md)

**Referencia de 2017.** Liftback Like 1.0 TSI de 115 CV, DSG de siete velocidades con levas, Bolero y cuadro analógico. El primer Auto-Scan permitirá confirmar códigos de motor y caja, variante de los sensores y versiones de las centralitas. Los identificadores IDE son pistas de búsqueda observadas en registros VAG. Comprueba siempre el nombre, la unidad y el estado de validez que muestre tu coche.

## Índice

- [Primera conexión](#primera-conexión) — Identificar el coche y guardar la configuración.
- [Lecturas y registros](#lecturas-y-registros) — Crear un CSV reproducible.
- [Aceite y temperaturas](#aceite-y-temperaturas) — Nivel, calidad, calentamiento y cuadro.
- [Motor y turbo](#motor-y-turbo) — Fallos de encendido, mezcla, presión y respuesta.
- [DSG y embragues](#dsg-y-embragues) — Registrar cambios y valorar el desgaste.
- [Batería y carga](#batería-y-carga) — Tensión, carga estimada y sustitución.
- [Luces y aparcamiento](#luces-y-aparcamiento) — Parpadeo H7, sensores y cámara.
- [Desgaste y mantenimiento](#desgaste-y-mantenimiento) — Frenos, filtros, revisiones y kilometraje.
- [Dinámica y potencia](#dinámica-y-potencia) — XDS, asistencia y comparación de parámetros.

## Primera conexión

1. Aparca con la caja en P y el freno de estacionamiento puesto. Conecta el cable, da contacto y abre **Options → Test → Save**. Para una sesión larga con motor parado utiliza una fuente de apoyo adecuada.
2. En **Auto-Scan** elige **Auto Detect** si está disponible o el chasis del Octavia 5E. Activa los datos de entorno de averías, pulsa **Start** y después **Save**. Conserva los fallos, sus fechas y los kilómetros registrados antes de borrarlos o realizar cambios.
3. En **Select → 19 → Installation List** anota las direcciones instaladas. De cada una interesa la referencia de software y hardware, versión, componente, ASAM/ROD y subsistemas. En 01 y 02 apunta la identificación del motor y la transmisión. En 09 busca el sensor de lluvia y el limpiaparabrisas. En 5F anota también la versión de Bolero en Información del sistema.
4. Abre **Applications → Controller Channels Map**. Introduce una dirección, selecciona **Adaptations**, salida CSV y **Go**. Repite con **Measuring Values** o la opción equivalente. Prioriza 01, 02, 03, 08, 09, 10, 17, 19, 42, 44, 52 y 5F según la lista. Incluye 6C si existe. En UDS, un fichero ROD ausente o una interfaz incompatible pueden limitar el mapa. Guarda manualmente los valores importantes que falten.
5. Conserva originales y mapas en una carpeta privada fuera del repositorio. Antes de compartir extractos, elimina VIN, matrícula, números de serie, identificadores del equipo de diagnosis, ubicaciones y nombres personales. Revisa cabeceras, pies, nombres de archivo y datos congelados. La [ficha de validación](VALIDATION.md) indica qué datos técnicos son útiles.

[Auto-Scan de Ross-Tech](https://www.ross-tech.com/vcds/tour/autoscan.php) · [Mapas de centralitas](https://wiki.ross-tech.com/wiki/index.php/Control_Module_Maps) · [↑ Índice](#índice)

## Lecturas y registros

1. Entra en **Select → dirección → Advanced Measuring Values**. Filtra por las palabras indicadas en cada apartado y marca las señales. En UDS utiliza los nombres disponibles. Guarda una primera captura con el motor frío y otra en caliente cuando proceda.
2. Pulsa **Log**, elige una ruta privada y un nombre descriptivo, por ejemplo `02_DSG_caliente_D.csv`. Pulsa **Start**. Marca el momento del síntoma con **Marker** si está disponible. Con el coche en movimiento, un acompañante maneja el equipo.
3. Pulsa **Stop → Done, Close**. Abre el CSV y revisa marcas de tiempo, unidades, frecuencia real y huecos. Si la frecuencia resulta baja, repite con menos valores. En UDS prueba **Group UDS requests** si la centralita lo admite.
4. Guarda por separado 01 y 02. El registro normal consulta una centralita por sesión. Para comparar, repite el tramo en condiciones similares y anota marcha, temperatura, modo D/S y demanda de climatización. El CSV contiene muestras de diagnóstico de los parámetros seleccionados. VCDS no entrega una captura pasiva de todas las tramas CAN en formato PCAP.

[Valores avanzados](https://www.ross-tech.com/vcds/tour/adv-meas-blocks.php) · [Registro CSV](https://www.ross-tech.com/vcds/tour/logging.php) · [↑ Índice](#índice)

## Aceite y temperaturas

**Nivel.** Con el coche horizontal y el motor a temperatura de servicio, apaga el motor, espera unos minutos, limpia la varilla, introdúcela hasta el tope y vuelve a leerla. Anota el resultado. Con contacto y motor parado consulta 01 y, si allí falta, 17. Busca `Oil fill level`, `Oil level`, `Ölstand`, estado del sensor y validez. En algunos mapas aparece `IDE00151` en mm. Si el valor solo es válido bajo otras condiciones, sigue las que indique la centralita. Compara lecturas con la misma inclinación, temperatura y tiempo de reposo. Un estado correcto/bajo o un campo ausente no permiten calcular litros. Para el nivel de llenado manda la varilla. [Manual de mayo de 2017](https://www.manualzz.com/doc/o/12fc79/skoda-octavia--2017-05--owner-manual-general-maintenance)

**Calidad.** En 17 → Adaptation busca `IDE00515 – ESI: oil quality` y sal sin guardar. Es un parámetro de la estrategia de mantenimiento. Las opciones de calidad buena o mala no miden viscosidad, combustible diluido ni vida útil en porcentaje. Usa historial, especificación e intervalo de servicio. Un análisis de laboratorio puede determinar contaminación. [Ejemplo de ESI en Ross-Tech](https://forums.ross-tech.com/index.php?threads%2F45303%2F=)

**Calentamiento.** En 01 registra las señales de esta tabla desde el arranque en frío. Al principio compara con el ambiente tras varias horas parado. Al circular, observa cómo evolucionan el refrigerante y el aceite por separado. Un valor fijo, imposible o intermitente exige revisar el estado de la señal y las averías. Si el cuadro muestra presión de aceite insuficiente, detén el motor y sigue el manual.

| Buscar en 01 | Identificador de ejemplo | Qué observar |
|---|---|---|
| Engine oil temperature | IDE00196 | Temperatura de aceite en °C. El cuadro puede mostrar guiones en frío. |
| Coolant temperature | IDE00025 | Temperatura en el motor y evolución durante el calentamiento. |
| Coolant temperature at radiator outlet | IDE00192 | Si existe, compara la salida del radiador con la señal del motor. |
| Intake air temperature | IDE00348 | Temperatura de admisión, sensible al calor acumulado al ralentí. |

Para ver la temperatura en el cuadro comprueba primero los datos de viaje del Bolero y el menú del volante. El procedimiento 002 requiere la etiqueta correspondiente en 17. [Ficha 002](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-002) · [Ejemplo de mapa de otra ECU VAG](https://forums.ross-tech.com/index.php?threads%2F42834%2F=) · [↑ Índice](#índice)

## Motor y turbo

En **01 → Advanced Measuring Values** separa las lecturas en tres registros breves.

- **Encendido.** Selecciona `Engine speed`, `Misfire recognition` y los contadores de los cilindros 1, 2 y 3. Anota si son acumulados o de la ventana actual. Compara un minuto al ralentí estable con una conducción normal en caliente. Un contador que aumenta siempre en el mismo cilindro justifica revisar los DTC y sus datos de entorno antes de atribuirlo a una bobina, bujía o inyector. [Diagnóstico de fallos de encendido](https://wiki.ross-tech.com/wiki/index.php/Misfire_Diagnosis)
- **Mezcla y combustible.** Busca `lambda specified/actual`, `short term`, `long term`, `mixture adaptation` y `fuel high pressure specified/actual`. Compara ralentí y carga estable en lazo cerrado. En correcciones porcentuales, un valor positivo indica que se añade combustible y uno negativo que se retira. Distingue un factor centrado en 1 de un porcentaje centrado en 0. Si la desviación persiste, contrasta fugas, presión, sensores y encendido. Los tiempos de inyección por sí solos no miden suciedad. [Fuel Trim Info](https://wiki.ross-tech.com/wiki/index.php/Fuel_Trim_Info)
- **Turbo.** Registra revoluciones `IDE00021`, presión solicitada `IDE00190`, real `IDE00191` y atmosférica `IDE00361` cuando coincidan las etiquetas. Con motor parado contrasta presión real absoluta y ambiente. En una aceleración suave y sostenida compara curvas, con la misma unidad y referencia. Si ambas son absolutas, 1.650 hPa reales menos 980 hPa ambientales equivalen a 0,67 bar relativos. Una diferencia momentánea al cambiar de marcha requiere contexto. Busca desviaciones sostenidas y DTC asociados. [Ejemplo de etiquetas UDS](https://forums.ross-tech.com/index.php?threads%2F42834%2F=)

[↑ Índice](#índice)

## DSG y embragues

**Identifica la caja.** El conjunto 1.0 TSI de 85 kW se ofreció con DSG de siete marchas. DQ200/0CW es una hipótesis de trabajo hasta leer 02. Anota el componente y el ASAM. Si aparece otra familia, usa sus canales y mantenimiento específicos. [Ficha técnica de Škoda](https://cdn.skoda-storyboard.com/2016/06/SKODA_OCTAVIA_Model_Year_2017_en.pdf#page=1)

1. En **02 → Fault Codes** guarda fallos y datos de entorno. Después abre **Advanced Measuring Values**. Con la caja en P busca `Transmission temperature`, `Control module temperature`, `Clutch temperature` y `Hydraulic pressure`. Diferencia temperatura de la mecatrónica, del fluido y estimaciones térmicas de cada embrague. Registra solo señales disponibles y válidas.
2. Crea un registro corto con `Clutch 1 actual position`, `Clutch 2 actual position`, `Gear`, `Engine speed` y `Vehicle speed`. Anota si el tirón sucede en frío o caliente, en una transición concreta, al maniobrar o al reducir. Repite el recorrido con carga comparable. [Registro DQ200 de un propietario de Octavia](https://www.briskoda.net/forums/topic/463504-dsg-7-dq200-gear-change-logging-via-vcds-for-info/)
3. En otra pasada busca `input shaft speed 1/2`, `clutch slip` y posición solicitada y real. En DQ200, K1 atiende las marchas impares y K2 las pares y la marcha atrás. Evalúa el embrague que transmite par en ese momento. Durante una salida, maniobra o cambio puede existir deslizamiento deliberado. Interesa la repetición con marcha ya engranada y carga estable.
4. Para una referencia de desgaste, filtra `clutch 1`, `clutch 2`, `adaptation`, `kiss point`, `characteristic curve` y `end position`. Guarda los puntos disponibles con sus unidades y la temperatura. Repite en las mismas condiciones para comparar tendencia. Contadores de adaptaciones, recorridos en mm y porcentajes de desgaste son magnitudes diferentes.
5. Algunas guías anteriores utilizan bloques 95–97 y 115–117. En UDS no traslades sus restas ni umbrales a campos de nombre parecido. Sin la documentación del dataset faltan las equivalencias para calcular una reserva o vida restante. **Basic Settings** puede iniciar un reaprendizaje. Para medir basta con leer y registrar. [Método histórico](https://www.team-bhp.com/news/diy-checking-clutch-wear-volkswagen-dsg-dq200) · [Procedimiento específico 0AM](https://wiki.ross-tech.com/wiki/index.php/7-Speed_Direct_Shift_Gearbox_%28DSG/0AM%29)

[↑ Índice](#índice)

## Batería y carga

En **19 → Advanced Measuring Values** busca `Battery voltage` (IDE01834), `Battery current` (IDE01836), `Battery temperature` (IDE01838), `Battery charge level` (IDE01839) y `Battery internal resistance` (IDE01841). Si existen, añade carga útil en Ah (IDE01842) y tensión en reposo calculada (IDE01843). Son ejemplos de otra plataforma VAG. Confirma los nombres en tu gateway. [Mapa de ejemplo](https://forums.ross-tech.com/index.php?threads%2F43825%2F=)

1. Tras varias horas parado, registra el primer valor con contacto y pocos consumidores. Abrir el coche y dar contacto ya lo despierta. Distingue tensión actual y tensión en reposo almacenada.
2. Compara al ralentí y con luneta térmica encendida. Mira cómo cambia la corriente para identificar la convención de signos. La carga inteligente puede variar la tensión del alternador.
3. Anota temperatura y estado de carga tras un recorrido normal. Si el SOC vuelve a caer, contrasta la capacidad de arranque con un comprobador de baterías y revisa consumos en reposo. Un 0% fijo en el cuadro puede indicar una función retirada. El SOC mide carga estimada y no certifica el estado de salud. [Experiencia en Octavia](https://www.briskoda.net/forums/topic/423978-checking-battery-state/)
4. Después de sustituirla, registra capacidad, tecnología, fabricante y serie cuando el gateway ofrezca la adaptación. [Ficha 085](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-085) · [Ross-Tech](https://wiki.ross-tech.com/wiki/index.php/Battery_Replacement)

[↑ Índice](#índice)

## Luces y aparcamiento

**H7 delanteras.** El propietario indica halógenas de 65 W y parpadeos previos con LED Philips. Esa potencia describe el montaje actual. Para determinar la especificación de origen consulta el marcado del faro y el manual. Los LED traseros se gestionan por circuitos distintos.

1. Lee averías de 09 y conserva su frecuencia y estado. Anota si el parpadeo ocurría solo al despertar el coche, con luces encendidas, al arrancar o al variar el régimen. Un pulso de comprobación, la regulación de la salida y el controlador electrónico de la lámpara son hipótesis diferentes.
2. En el mapa de 09 busca `Abblendlicht`, `ABL`, `Lasttyp`, `Dimmwert` y las funciones de ambos lados. Identifica la salida de cruce por su función y el esquema del faro. Comprueba conector, alimentación y masa si también fallan las halógenas. Sin la referencia Philips y el mapa real no hay un ajuste confirmado. Los valores de matrícula, DRL o antinieblas corresponden a otros circuitos. [Experiencias con H7 en 5E](https://www.briskoda.net/forums/topic/441927-has-anyone-fitted-h7-led/)
3. Para el aparcamiento, con el vehículo inmovilizado revisa 10 y busca distancias de cada sensor trasero. Compara las cuatro lecturas ante un objeto fijo, sin nadie detrás al seleccionar R. Revisa en 19 si figura 6C. Una cámara integrada en 5F puede funcionar sin dirección propia. Guarda el comportamiento actual de las líneas y del gráfico antes de cambiar nada. [Cámara y PDC](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-047)

[↑ Índice](#índice)

## Desgaste y mantenimiento

- **Frenos.** En 03 lee DTC y compara velocidades de rueda durante una trayectoria recta. En 17 o 09 busca el estado del aviso de pastillas si lo lleva. El contacto de desgaste da un aviso de umbral. El espesor de pastillas y discos requiere medición física.
- **Filtros.** Comprueba historial y estado del filtro de aire y habitáculo. Para otros 5E TDI con DPF, en 01 busca diferencia de presión, masa de hollín calculada y medida (IDE00434/435), ceniza y tiempo desde regeneración (IDE00432). Compara a igual caudal y temperatura y registra si regenera. No extrapoles estos canales diésel al 1.0 TSI. [Registro de ejemplo TDI](https://forums.ross-tech.com/index.php?threads%2F56332%2Fpage-3=)
- **Aceite e inspección.** Anota en 17 los valores ESI, distancia y días desde inspección. Tras realizar el servicio correspondiente selecciona **SRI Reset**, espera la lectura, elige solo la operación realizada, revisa valores y pulsa **Perform SRI**. Vuelve a leer el intervalo. Si el cuadro exige adaptación manual, confirma su procedimiento y distingue el reinicio ESI de los contadores de inspección. [Ross-Tech SRI](https://wiki.ross-tech.com/wiki/index.php/SRI_Reset_Procedure)
- **Kilometraje.** Compara el cuadro, el Auto-Scan, los kilómetros de datos congelados, ITV y facturas por orden de fecha. Si hay horas acumuladas verificables, comprueba la plausibilidad del promedio. Las centralitas pueden compartir el mismo dato y los componentes se sustituyen. La función EDC15/16 de VCDS corresponde a determinadas ECU diésel. [Alcance de EDC15/16](https://www.ross-tech.com/vcds/tour/EDC-15-Mileage.php)

[↑ Índice](#índice)

## Dinámica y potencia

En 03 consulta [Hill Start Assist](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-068) y [XDS](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-069). En 44 distingue la [curva de asistencia](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-070) de la [transición de perfiles](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-071). La última se suele anunciar como respuesta del acelerador. Las experiencias son subjetivas y el canal pertenece a la dirección.

Para una comparación, en 01 registra régimen, posición del pedal en %, demanda de par, par estimado y ángulo de mariposa si aparecen. Repite con igual marcha, temperatura, pendiente y modo de la caja. Compara las curvas a igual posición de pedal y anota las reducciones de marcha. Un campo de tensión en mV requiere su propia escala. VCDS permite observar demandas y ajustes admitidos por cada módulo. Las fuentes revisadas no demuestran una ganancia de potencia mediante un canal de caudal de aire, XDS o ajustes de 44 en este 1.0 TSI.

[↑ Índice](#índice)
