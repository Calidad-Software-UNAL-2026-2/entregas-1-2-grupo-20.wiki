# Entrega 2 · Paso 4a — Ciclo PDCA

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 4 se documenta en esta página.

---

## 0. Disparo

- **Proceso crítico elegido y por qué:** **Evaluación y control del proyecto** (`[[E2-03c-KPI-Evaluacion-Control]]`, caracterizado en `[[07d-Proceso-Evaluacion-Control]]`). Se elige porque su ruta crítica reúne 14 de las 18 actividades del cronograma (`376,2 días hábiles` frente a `390 días` contractuales) con un colchón total de apenas `13,8 días hábiles` (`85,4 %` de probabilidad de cumplir el plazo, `[[06a-Intro-Estimacion]]`), y porque gobierna la activación temprana de contingencias para `#71` (`[RSG-08]`) y `#63` (`[RSG-01]`).
- **Momento del cronograma en que ocurre:** Semana 6 de ejecución de la actividad crítica **`#81` (`[ACT-11]` — Inc.3: MOD-08 Modo sin conexión y sync `[EXT-A]` + RF-37)**, correspondiente al **Incremento 3 (Hito H4, meses 11 a 14 en `[[04c-Modelo-Ciclo-Vida]]`)**.
- **KPI que cruzó su umbral de alerta:** **KPI-1: Índice de Desempeño del Cronograma (SPI)** (`[[E2-03c-KPI-Evaluacion-Control]]`).
- **Qué pasó:** Durante las semanas 5 y 6 del Incremento 3, la construcción y pruebas unitarias de `#81` (`[ACT-11]`, duración PERT de `54,00 días` en el issue / `70,33 días` en el paquete `A11` de `Estimacion.xlsx`) acumularon un atraso de **`8 días hábiles` (`14,8 %`)**. El retraso se produjo al integrar simultáneamente la resolución de conflictos de concurrencia del almacenamiento local cifrado (`MOD-08` `[EXT-A]`, `#69` `[RSG-03]`) con la sincronización inmutable de registros de auditoría (`RF-37`, `#66` `[RSG-04]`) y las pruebas contra el adaptador de sistemas de defensa (`#63` `[RSG-01]`). En la reunión semanal de seguimiento de la semana 5 el `SPI` descendió a `0,88` y en la semana 6 cayó a **`0,84`**, activando la regla de decisión definida en `[[07d-Proceso-Evaluacion-Control]]` (§4.3 y §4.5): dos semanas consecutivas con `SPI < 0,90`.
- **Valor observado del KPI (línea base del ciclo):** `SPI = 0,84` (precedido por `SPI = 0,88` en la semana 5).
- **Umbral de alerta del KPI:** `SPI < 0,90` (meta: `SPI ≥ 1,00`).
- **Por qué es una señal real de desviación y no una variación normal:**
  1. **Persistencia temporal:** el indicador se mantiene por debajo del umbral `0,90` durante **dos semanas consecutivas** (`0,88 → 0,84`), descartando un desfase puntual de corte entre reuniones semanales.
  2. **Impacto directo en ruta crítica:** `#81` (`[ACT-11]`) tiene holgura cero (`ruta-critica`), de modo que los `8 días` de atraso consumen de inmediato el **`58 %` del colchón total del proyecto (`13,8 días hábiles`)**, superando tanto el disparador de acción correctiva (`> 10 %` de atraso en actividad crítica) como el disparador del plan de contingencia de `#71` (`[RSG-08]`) establecido en `[[07d-Proceso-Evaluacion-Control]]` (§4.3) y respaldado por la Cláusula 17.2(c) de `[[08b-Contrato]]`.

---

## 1. Planificar

### 1.1 Diagrama de Ishikawa

<!-- Arrastra aquí la imagen ishikawa-pdca-geodefense.png en el editor de GitHub Wiki -->
<img width="1600" height="910" alt="image" src="https://github.com/user-attachments/assets/ea4d1cd0-b7aa-406f-905b-65eb09e71acf" />

![Diagrama de Ishikawa — Desviación de SPI en Incremento 3](ishikawa-pdca-geodefense.png)

| Categoría | Causa | Explicación |
|---|---|---|
| **Personas** | Sobrecarga técnica en un solo responsable (`P5` — `Sebaxwz`) y curva de aprendizaje en sincronización offline | `#81` (`[ACT-11]`) concentró en un único paquete el almacenamiento local cifrado (`MOD-08`), la reconciliación de conflictos (`#69` `[RSG-03]`) y la sincronización de auditoría (`RF-37`), generando cuello de botella en un solo desarrollador (`#71` `[RSG-08]`). |
| **Proceso** | Granularidad monolítica de actividades críticas largas y medición binaria del Valor Ganado (`EV`) | `#81` (`[ACT-11]`) se planificó como un bloque continuo de `54 días` sin hitos internos quincenales; además, el seguimiento semanal de `[[07d-Proceso-Evaluacion-Control]]` (§4.2) evaluaba el issue completo (`Abierto`/`Cerrado`), ocultando el retraso real hasta la semana 5. |
| **Herramientas** | Ausencia de simulación multi-cliente automatizada en CI para paquetes offline de `50 MB` | Las pruebas unitarias locales se ejecutaban con un único cliente simulado; al probar reconexiones simultáneas de múltiples dispositivos en campo (`#53` `[RNF-04]`), falló la reconciliación de colas y obligó a retrabajo manual. |
| **Método / Arquitectura** | Acoplamiento fuerte entre la cola operativa de `MOD-08` y el encadenamiento de hashes de `RF-37` | La sincronización operativa y la bitácora de auditoría (`[EXT-B]`) compartían el mismo lote transaccional, provocando colisiones de marcas de tiempo (`#66` `[RSG-04]`) y bloqueos por indefinición de esquemas externos (`#63` `[RSG-01]`). |

### 1.2 Cinco porqués

Causa seleccionada del Ishikawa: **Granularidad monolítica de `#81` (`[ACT-11]`) y validación tardía de colisiones concurrentes en sincronización offline (`MOD-08` + `RF-37`)**.

| # | ¿Por qué? | Respuesta |
|---|---|---|
| 1 | ¿Por qué cayó el `SPI` a `0,84` durante dos semanas seguidas en el Incremento 3? | Porque `#81` (`[ACT-11]`) acumuló `8 días hábiles` de atraso frente a su línea base PERT en la semana 6. |
| 2 | ¿Por qué se acumularon `8 días` de atraso en `#81` (`[ACT-11]`)? | Porque al integrar `MOD-08` (`[EXT-A]`) con `RF-37` (`[EXT-B]`) surgieron colisiones de estado y ruptura en el encadenamiento de hashes de auditoría durante reconexiones simultáneas, exigiendo rediseñar la cola de sincronización. |
| 3 | ¿Por qué esas colisiones se descubrieron recién en las semanas 5–6 y no en las primeras dos semanas de la actividad? | Porque `#81` se ejecutó como un bloque monolítico de `54 días` con pruebas locales de un solo cliente, dejando las pruebas de concurrencia offline (`#69` `[RSG-03]`) para el final de la construcción. |
| 4 | ¿Por qué el equipo ejecutó una actividad crítica de `54 días` sin cortes verificables intermedios? | Porque el monitoreo semanal en `[[07d-Proceso-Evaluacion-Control]]` (§4.2) medía el progreso por cierre de issues completos (`[ACT-XX]`) en lugar de exigir sub-entregables quincenales con evidencia de prueba en CI. |
| 5 | ¿Por qué el proceso de evaluación y control no exigía sub-entregables quincenales en actividades críticas largas? | Porque la regla de control de `[[07d-Proceso-Evaluacion-Control]]` (§4.3) fijó umbrales de alerta sobre la duración total de cada `[ACT-XX]` (`> 10 %` de atraso), sin establecer descomposición obligatoria en iteraciones internas de `≤ 2 semanas` para actividades críticas mayores a `30 días` (**causa raíz**). |

### 1.3 Hipótesis de causa raíz

La caída del `SPI` a `0,84` se origina en la combinación de **dos factores estructurales**: (a) la ausencia de descomposición en iteraciones internas quincenales dentro de `[[07d-Proceso-Evaluacion-Control]]` para actividades críticas superiores a `30 días` (`#81` `[ACT-11]`), lo que retrasó la visibilidad del avance real y concentró la carga en `P5`; y (b) el acoplamiento de la cola de datos offline (`MOD-08`) con la bitácora de auditoría (`RF-37`) sin un entorno automatizado de reconexión multi-cliente en GitHub Actions. Se postula que **dividir `#81` en dos iteraciones internas de 2 semanas con refuerzo de `P1` y `P2`, desacoplar ambas colas y automatizar pruebas de concurrencia offline en CI** detendrá la pérdida de cronograma, recuperará al menos `6` de los `8 días` perdidos y devolverá el `SPI` a `≥ 1,00` antes del cierre del Incremento 3 (`H4`, `#83` `[ACT-13]`).

### 1.4 Plan de acción

| Acción | Responsable | Plazo |
|---|---|---|
| **A1. Activar el plan de contingencia de `#71` (`[RSG-08]`):** dividir `#81` (`[ACT-11]`) en dos iteraciones internas de 2 semanas (**Iteración 3.1:** motor local cifrado y resolución determinista de conflictos de `MOD-08`; **Iteración 3.2:** cola independiente de solo anexado para `RF-37`) y reasignar apoyo técnico de `P1` (`tcardonaes21`, auditoría/hashes) y `P2` (`Basly7`, optimización de consultas) hacia `P5` (`Sebaxwz`). | Jeison Steven Montilla Diaz (`P4`) y Juan Camilo Bastidas Alvarez (`P2`) | `2 días hábiles` (inmediato tras reunión semanal 6) |
| **A2. Descomponer actividades críticas largas (`> 25 días`) en sub-issues semanales:** crear sub-tareas verificables en GitHub Issues para `#81` (`[ACT-11]`), `#83` (`[ACT-13]`) y `#84` (`[ACT-14]`) con criterio de terminado binario para calcular `EV` semanal real. | Jeison Steven Montilla Diaz (`P4`) | `3 días hábiles` |
| **A3. Automatizar simulación de reconexión concurrente en CI:** incorporar en GitHub Actions un flujo de prueba con 50 clientes offline sincronizando paquetes de `50 MB` y registros de auditoría (`#53` `[RNF-04]`, `#56` `[RNF-07]`) en cada *pull request*. | Juan Sebastian Perez Coronado (`P5`) y Tomás Cardona Espejo (`P1`) | `5 días hábiles` |
| **A4. Formalizar uso de reserva de contingencia:** registrar en el issue de acción correctiva la asignación de `18,0 M COP` de la reserva de contingencia (`[[06b-Presupuesto-Curva-S]]`) para respaldar el esfuerzo adicional de refuerzo sin alterar la línea base de costos. | Juan Camilo Bastidas Alvarez (`P2`) | `4 días hábiles` |

- **Valor del KPI que se espera alcanzar:** `SPI ≥ 0,96` al completar `#81` (`[ACT-11]`) y **`SPI ≥ 1,00`** al cierre del Incremento 3 (`H4`, `#83` `[ACT-13]`), cerrando la acción correctiva en `≤ 7 días` (cumpliendo también `KPI-2` de `[[E2-03c-KPI-Evaluacion-Control]]`).

---

## 2. Hacer

El plan se ejecutó de forma controlada durante las semanas 7 a 10 del Incremento 3 como intervención piloto sobre el paquete crítico `H4`:

1. **Reorganización inmediata (días 1–3):** `P4` abrió el issue de acción correctiva vinculado a `#81` (`[ACT-11]`) y `#71` (`[RSG-08]`), dividió el trabajo pendiente en **6 sub-issues semanales** (3 para la Iteración 3.1 y 3 para la Iteración 3.2) y `P2` aprobó el uso documentado de `18,0 M COP` de la reserva de contingencia.
2. **Ejecución en paralelo por iteración interna (semanas 7–10):**
   - En la **Iteración 3.1 (semanas 7–8)**, `P5` y `P2` aislaron el motor de almacenamiento local cifrado (`MOD-08`) y sustituyeron la sincronización monolítica por una cola de eventos con resolución determinista por marca de tiempo lógica y prioridad de rol. Paralelamente, `P1` y `P5` desplegaron el escenario de prueba de 50 clientes concurrentes en GitHub Actions (`A3`).
   - En la **Iteración 3.2 (semanas 9–10)**, `P1` implementó la cola independiente de solo anexado para `RF-37` (`[EXT-B]`), eliminando la contención de escritura con las capas geoespaciales.
3. **Desviaciones menores durante la ejecución:** En la semana 8 surgió un desfase de `1 día hábil` al calibrar la tolerancia de desincronización de reloj (*clock skew*) entre dispositivos móviles sin red y el servidor central para validar tanto el TOTP (`#54` `[RNF-05]`) como el orden de hashes de auditoría (`#56` `[RNF-07]`). Al contar con el corte de la Iteración 3.1 y el pipeline automatizado de CI, el ajuste se resolvió dentro de la misma semana sin trasladarse a `#83` (`[ACT-13]`).

---

## 3. Verificar

| Línea base | Meta | Valor nuevo (simulado) |
|---|---|---|
| `SPI = 0,84` (semana 6 de `#81` `[ACT-11]`) | `SPI ≥ 1,00` | **`SPI = 0,98`** al cierre de `#81` (`[ACT-11]`) y **`SPI = 1,01`** al cierre del Incremento 3 (`H4`, `#83` `[ACT-13]`) |

- **Comparación con la línea base y con la meta:** El indicador incrementó en **`+0,17` puntos** respecto a la línea base (`0,84 → 1,01`), superando tanto el umbral de alerta (`0,90`) como la meta contractual (`1,00`) al cierre del Hito `H4`. De los `8 días hábiles` de atraso acumulados en la semana 6, el trabajo en paralelo de las iteraciones internas permitió recuperar **`6 días` en `#81`** y **`2 días` adicionales en `#83` (`[ACT-13]`)** gracias a que las pruebas de reconexión ya estaban automatizadas en CI, preservando intacto el colchón de `13,8 días` hacia la calificación (`H6`). Adicionalmente, la acción correctiva se cerró en **`6 días calendario`** (cumpliendo la meta `≤ 7 días` de `KPI-2`).
- **¿Se confirma la hipótesis?** **Sí, se confirma plenamente.** Descomponer las actividades críticas de larga duración en iteraciones internas de 2 semanas con sub-issues verificables y desacoplar las colas de `MOD-08` y `RF-37` bajo simulación concurrente automatizada eliminó el cuello de botella técnico (`#71` `[RSG-08]`) y devolvió la predictibilidad al cronograma.

---

## 4. Actuar

Dado que la mejora alcanzada (`SPI = 1,01`) supera la meta fijada (`SPI ≥ 1,00`) y demuestra eficacia operativa, se **estandarizan** los siguientes cambios para el resto del proyecto (Incremento 4, calificación `H6` y transición `H7`):

| Artefacto (definición del proceso de la Entrega 1, sección del PMP, plantilla o práctica del equipo) | Cambio que se estandariza |
|---|---|
| `[[07d-Proceso-Evaluacion-Control]]` (§4.2 y §4.3) | Se incorpora como regla permanente que toda actividad de la `ruta-critica` con duración PERT **`> 25 días hábiles`** (aplicable a `#84` `[ACT-14]`) debe descomponerse obligatoriamente en sub-issues quincenales con criterios de terminado verificables antes de iniciar su ejecución. |
| `[[08a-PMP]]` (§5.2 y §5.3 — Plan de trabajo y control del cronograma) | Se actualiza el protocolo de seguimiento semanal de `P4` para calcular el `EV` semanal a partir de sub-entregables verificados en GitHub Issues y se establece la reasignación preventiva de refuerzo entre roles (`P1`–`P5`) desde la primera semana en que `SPI < 0,92` en ruta crítica. |
| `[[E2-03c-KPI-Evaluacion-Control]]` (Definición operativa de `KPI-1`) | Se formaliza en la definición operativa de `KPI-1` el cálculo de `EV` sobre sub-issues semanales para actividades críticas largas y la trazabilidad explícita hacia el registro de consumo de reserva de contingencia en `[[06b-Presupuesto-Curva-S]]`. |
| `[[07e-Proceso-Verificacion]]` (§4.2 y §4.4 — Matriz de verificación) | Se estandariza el *workflow* de simulación multi-cliente (50 dispositivos concurrentes con paquetes de `50 MB` y validación de hashes de auditoría) como puerta de calidad obligatoria en *pull requests* antes de integrar cualquier cambio sobre `MOD-08` o `MOD-09`. |