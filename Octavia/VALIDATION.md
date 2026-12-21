# Octavia 5E validation record

[First scan](Advanced_VCDS_Diagnostics.md#primera-conexión) · [Save and restore](Skoda_Octavia_5E_Coding_Tweaks.md#save-and-restore)

## Pruebas del 19 de diciembre de 2026

[Barrido](#barrido-de-agujas) · [Cronómetro](#cronómetro) · [Climatronic](#climatronic) · [Retrovisores](#retrovisores) · [Luces de giro](#luces-de-giro) · [Centralitas y compatibilidad](COMPATIBILITY.md)

El Auto-Scan de las 11:19 con VCDS 26.9.0.3 es anterior a las capturas. Permite cotejar los bytes de partida. Las capturas muestran lo que se seleccionó en el asistente o se leyó en la centralita. El propietario comunicó el resultado de las pruebas 020 y 055. Faltan la relectura de los valores finales y el escaneo posterior. Los valores hexadecimales de esta página corresponden a esta sesión.

### Cuadro

#### Barrido de agujas

Al dar contacto, las agujas del cuentarrevoluciones y del velocímetro recorren las dos escalas y vuelven a cero. La comparación del [ajuste 001](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-001) sincroniza el encendido de los testigos en ambas tomas.

![Antes, las agujas permanecen en cero. Después, ambas suben hasta el final de la escala y vuelven al inicio.](images/2026-12-19/001-barrido.gif)

#### Cronómetro

El [ajuste 004](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-004) añade la opción **Cronómetro** al menú del cuadro. Al pulsar **Inicio** aparece **Vuelta 1**. La cuenta se detiene en 2,9 segundos y el menú ofrece **Continuar**.

![Selección de Cronómetro, inicio y pausa de la primera vuelta en 00:02.9](images/2026-12-19/004-cronometro.gif)

#### Codificación del cuadro

En **17 → Coding – 07 → Long Coding Helper**, el [barrido de agujas (001)](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-001) y el [cronómetro (004)](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-004) comparten el byte 1. En este cuadro el cronómetro figura como `Lap counter` en la codificación larga.

**Inicial · A4** — Ambos campos desmarcados.

![Byte 1 del cuadro antes de la prueba, Staging y Lap counter desmarcados](images/2026-12-19/17-original.png)

**Barrido · A5** — Se marcó el bit 0, `Staging`.

![Bit 0 marcado y bit 3 todavía desmarcado](images/2026-12-19/17-staging.png)

**Barrido y cronómetro · AD** — Se añadió el bit 3 sin perder el barrido.

![Byte 1 con Staging y Lap counter seleccionados](images/2026-12-19/17-lap-counter.png)

Si se quiere retirar solo el cronómetro, revisar el bit 3 y conservar el estado actual de los demás bits.

### Climatronic

Al pulsar **AUTO** en el mando derecho, el testigo se enciende en ambas tomas. Antes del ajuste se apagan las barras del mando central. Después, las barras permanecen visibles y muestran la velocidad del ventilador en modo automático.

![Comparación al pulsar AUTO. En la toma inferior siguen encendidos los segmentos del mando central.](images/2026-12-19/012-auto.gif)

En **08 → Coding – 07 → Long Coding Helper**, las [barras del ventilador en AUTO (012)](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-012) se eligen en un desplegable de los bits 6–7 del byte 11. El valor del campo pasó de `00` a `40` en el asistente. El byte completo pasó de `08` a `48`.

![Campo de visualización del ventilador en AUTO inicialmente desactivado](images/2026-12-19/08-auto-off.png)

![Selección 40 para visualizar el ventilador en AUTO](images/2026-12-19/08-auto-on.png)

La prueba muestra el paso de regulación manual a AUTO. Queda por comprobar cómo varían las barras al cambiar la temperatura solicitada.

### Retrovisores

**Plegado con el mando · [018](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-018) y [019](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-019)**. En 42 y 52 el byte 4 ya era `D0`. La captura de 52 muestra marcados el plegado instalado (bit 4) y el plegado de confort (bit 6). En 09 aparecen los canales de plegado, modo y menú. Falta leer el modo para distinguir pulsación corta de mantenida.

![Canales de plegado remoto, modo de pulsación y menú en el BCM](images/2026-12-19/09-folding.png)

**[Bajada en marcha atrás (020)](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-020)**. En la puerta del acompañante (52) los bits 2 y 3 de ese mismo byte estaban desmarcados. La captura identifica ambos campos. No consta una segunda lectura de 52.

![Puerta del acompañante con bajada y memoria en marcha atrás desmarcadas y plegado activo](images/2026-12-19/52-mirror.png)

En **09 → Adaptation – 10 → Spiegelverstellung** se seleccionó `active` para la bajada en marcha atrás y para mostrar su opción en el menú. Ambos valores guardados figuraban como `not active`. La segunda captura llega hasta la solicitud de confirmación.

![Bajada en marcha atrás con valor guardado inactivo y nuevo valor activo](images/2026-12-19/09-reverse.png)

![VCDS solicita confirmar el cambio del menú de bajada del retrovisor](images/2026-12-19/09-menu.png)

**Resultado de 020 · Sin efecto.** El propietario confirmó que el retrovisor del acompañante no bajó al poner la marcha atrás. Se desconoce qué valores quedaron guardados en 52 y 09. Este resultado es independiente del plegado con el mando (018 y 019).

### Luces de giro

En **09 → Adaptation – 10** se consultaron las dos salidas del [alumbrado de giro (055)](Skoda_Octavia_5E_Coding_Tweaks.md#tweak-055). Las lecturas se hicieron con unos dos minutos de diferencia.

**Izquierda** — `Leuchte12NL LB45`, función B 12 libre en la lectura.

![Lichtfunktion B 12 con valor guardado not active](images/2026-12-19/09-left.png)

**Derecha** — `Leuchte13NL RB5`, función B 13 ya asignada a giro derecho.

![Lichtfunktion B 13 con valor guardado Abbiegelicht rechts](images/2026-12-19/09-right.png)

**Resultado de 055 · Sin efecto.** El propietario confirmó que los antinieblas no funcionaron como luces de giro. Las capturas no muestran el estado final de ambas salidas a la vez ni permiten atribuir el resultado a la diferencia entre B 12 y B 13. Antes de plantear cambios, comparar en un mismo mapa las funciones A–H de ambos grupos y comprobar qué hace cada lado. La receta que requiere las dos posiciones B libres no se puede aplicar tal cual.

## Template for future changes

Copy this block for each change. Keep raw scans, full coding strings and identifying numbers in a private backup. Share only redacted observations.

- Date, guide ID and title
- Generation, body, year, relevant PR equipment and market
- Controller address, part number, HW/SW, ASAM and subsystem
- VCDS version, function and access accepted
- Original faults and operating conditions
- Exact field, original value and unit, requested value and readback
- Additional fields in write order and menu choices
- Ignition cycle or restart and functional test
- Post-change faults and side effects
- Rollback values in reverse order, readback and repeat test
- Outcome and evidence (pending, verified, unavailable, rejected or reverted)

A successful write confirms acceptance. Verify the feature after a restart and check related functions before marking it verified.
