
# Entrega 2 · Paso 3c — KPI del proceso: Evaluación y control del proyecto

## 1. Identificación del proceso

- **Proceso:** Evaluación y control del proyecto (ISO/IEC/IEEE 12207:2017, 6.3.2; CMMI: PMC)
- **Caracterización en la Entrega 1:** [[07d-Proceso-Evaluacion-Control]]
- **Por qué fue crítico:** La ruta crítica del cronograma reúne 14 de las 18 actividades (`376,2 días hábiles` frente a `390 días` contractuales) y deja un colchón total de apenas `13,8 días hábiles` (`85,4 %` de probabilidad de cumplir el plazo, `[[06a-Intro-Estimacion]]`). Una desviación no detectada a tiempo en actividades críticas (`#75` `[ACT-05]`, `#81` `[ACT-11]`, `#83` `[ACT-13]`) compromete la entrega final y retrasa la activación de contingencias para `#71` (`[RSG-08]`) y `#63` (`[RSG-01]`).

## 2. Objetivo GQM

*"Analizar el proceso de evaluación y control del proyecto con el propósito de controlarlo y mejorarlo con respecto a la detección temprana de desviaciones de cronograma y costo y la eficacia en el cierre de acciones correctivas, desde el punto de vista del líder de control (P4) y el gerente de proyecto (P2), en el contexto del proyecto GeoDefense."*

> **Objetivo:** Analizar el proceso de evaluación y control del proyecto con el propósito de controlarlo y mejorarlo con respecto a la detección oportuna de variaciones en la ruta crítica y el presupuesto y la velocidad de cierre de acciones correctivas, desde el punto de vista del líder de control (P4) y el gerente de proyecto (P2), en el contexto del proyecto GeoDefense.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿El avance físico y presupuestal del proyecto se mantiene alineado con la línea base PERT y la curva S, especialmente en los incrementos de mayor complejidad técnica como el Incremento 3? | `#71` (`[RSG-08]`), `#81` (`[ACT-11]`), `#83` (`[ACT-13]`) |
| P2 | ¿Con qué oportunidad y eficacia se resuelven las acciones correctivas abiertas cuando una actividad crítica o un riesgo alto (`[RSG-01]`, `[RSG-08]`) presenta desviación? | `#63` (`[RSG-01]`), `#71` (`[RSG-08]`), `#75` (`[ACT-05]`), `#76` (`[ACT-06]`) |
| P3 | ¿Se ejecutan disciplinadamente los rituales de seguimiento semanal y las revisiones formales de hito con el cliente hipotético según lo planificado en `07d`? | `#88` (`[ACT-16]`), `#89` (`[ACT-18]`) |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-1: Índice de Desempeño del Cronograma (SPI) en ruta crítica** | P1 | `SPI = EV / PV`<br>**EV (Valor Ganado):** Suma del presupuesto planificado de las actividades completadas en el periodo.<br>**PV (Valor Planificado):** Suma del presupuesto planificado que debía haberse ejecutado a la fecha según la curva S (`[[06b-Presupuesto-Curva-S]]`) y la vista *Roadmap*.<br>**Fuente:** Hoja `Estimacion-GeoDefense.xlsx` y estado de issues `[ACT-01]` a `[ACT-18]`.<br>**Frecuencia:** Semanal (reunión de 30 min) y al cierre de cada hito (`H1` a `H7`). | Razón (`≥ 0`) | `SPI ≥ 1,00` | `SPI < 0,90` | En `[[07d-Proceso-Evaluacion-Control]]` (§4.3 y §4.5) se fijó `SPI ≥ 0,90` como piso operativo y `SPI < 0,90` durante dos semanas consecutivas como disparador automático del plan de contingencia de `#71` (`[RSG-08]`), dado que el colchón total es de solo `13,8 días`. |
| **KPI-2: Tiempo medio de cierre de acciones correctivas** | P2 | `X = (Σ T_i) / N`<br>**T_i:** Días calendario transcurridos desde la apertura del issue de acción correctiva (por atraso `> 10 %` en ruta crítica o consumo `> 50 %` de holgura) hasta su cierre verificado.<br>**N:** Número total de acciones correctivas cerradas en el periodo.<br>**Fuente:** Issues de acción correctiva en GitHub y bitácoras de reunión semanal.<br>**Frecuencia:** Quincenal y al cierre de cada hito (`H1` a `H7`). | Razón (días) | `≤ 7 días` | `> 14 días` | En `[[07d-Proceso-Evaluacion-Control]]` (§4.4 y §4.5) se estableció explícitamente la regla de que ninguna acción correctiva permanezca abierta más de dos semanas (`14 días`), evitando que un bloqueo en `#63` (`[RSG-01]`) o `#81` (`[ACT-11]`) consuma la holgura del proyecto. |
| **KPI-3: Cumplimiento de puntos de control y revisiones de hito** | P3 | `X = (A / B) × 100`<br>**A:** Número de reuniones semanales de seguimiento (30 min) y revisiones formales de hito con el docente ejecutadas con acta/registro en la wiki.<br>**B:** Número total de sesiones de control y cierres de hito programados en el periodo.<br>**Fuente:** Historial de commits de seguimiento en wiki e issues de control (`GP 2.8` y `GP 2.10`).<br>**Frecuencia:** Mensual y al cierre de cada hito (`H1` a `H7`). | Porcentaje (`0–100 %`) | `100 %` | `< 85 %` | Materializa la práctica genérica `GP 2.8` (*Monitor and control the process against the plan*) definida en `07d`. Omitir más del `15 %` de los puntos de control deja al equipo ciego ante desviaciones en actividades críticas largas como `#75` (`[ACT-05]`, 45 días) o `#81` (`[ACT-11]`, 54 días). |