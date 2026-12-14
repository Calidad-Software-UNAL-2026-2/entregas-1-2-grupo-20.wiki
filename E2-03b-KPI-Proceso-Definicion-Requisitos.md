# Entrega 2 · Paso 3b — KPI del proceso: Definición de necesidades y requisitos de los interesados

## 1. Identificación del proceso

- **Proceso:** Definición de necesidades y requisitos de los interesados (ISO/IEC/IEEE 12207:2017, 6.4.2; CMMI: RD y REQM)
- **Caracterización en la Entrega 1:** [[07c-Proceso-Definicion-Requisitos]]
- **Por qué fue crítico:** Aparece transversalmente en la gestión de calidad, riesgos y ruta crítica (`[[07a-Aplicacion-Normativa]]`). Es la causa raíz más probable de defectos de calidad en GeoDefense: un requisito no funcional sin umbral medible o una definición operativa ambigua (`#67` `[RSG-07]`) produce un sistema que cumple lo funcional pero falla en desempeño, seguridad o interoperabilidad (`#63` `[RSG-01]`). Además, su actividad de cierre (`#73` `[ACT-02]` / paquete EDT 1.2.1) abre la ruta crítica del proyecto.

## 2. Objetivo GQM

*"Analizar el proceso de definición de necesidades y requisitos de los interesados con el propósito de controlarlo y mejorarlo con respecto a la precisión de umbrales medibles, la trazabilidad y la estabilidad de la línea base, desde el punto de vista del líder de requisitos (P3) y el gerente de proyecto (P2), en el contexto del proyecto GeoDefense."*

> **Objetivo:** Analizar el proceso de definición de necesidades y requisitos de los interesados con el propósito de controlarlo y mejorarlo con respecto a la completitud de criterios verificables, la trazabilidad bidireccional y la estabilidad de la línea base entre incrementos, desde el punto de vista del líder de requisitos (P3) y el gerente de proyecto (P2), en el contexto del proyecto GeoDefense.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿En qué medida los requisitos no funcionales y definiciones operativas abiertas se especifican con métricas y umbrales cuantitativos validados con el cliente antes de iniciar el diseño o construcción de cada incremento? | `#50` (`[RNF-01]`), `#51` (`[RNF-02]`), `#53` (`[RNF-04]`), `#67` (`[RSG-07]`) |
| P2 | ¿Se mantiene la trazabilidad bidireccional completa entre las necesidades de negocio/interesados, los requisitos en issues y las interfaces externas sin dejar requisitos huérfanos o sin origen? | `#60` (`[RNF-11]`), `#63` (`[RSG-01]`), `#73` (`[ACT-02]`) |
| P3 | ¿Qué tan estable permanece la línea base de requisitos durante la ejecución de los incrementos, evitando retrabajo por cambios no controlados o ambigüedades tardías? | `#67` (`[RSG-07]`), `#71` (`[RSG-08]`), `#73` (`[ACT-02]`) |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-1: Cobertura de requisitos con criterios verificables y parámetros cerrados** | P1 | `X = (A / B) × 100`<br>**A:** Número de requisitos (RF con criterios de aceptación completos y RNF con métrica y umbral numérico definido) validados con el docente antes de iniciar el incremento.<br>**B:** Número total de requisitos planificados para el incremento.<br>**Fuente:** Issues `[RF-XX]` y `[RNF-XX]` en vista *Registro de Requisitos* y actas de revisión de hito.<br>**Frecuencia:** Al inicio y cierre de cada incremento (`H1` a `H5`). | Porcentaje (`0–100 %`) | `100 %` | `< 95 %` | Como se definió en `[[07c-Proceso-Definicion-Requisitos]]`, un RNF sin umbral numérico o un parámetro operativo abierto (`#67` `[RSG-07]`) impide verificar la calidad en `H6`. Se exige `100 %` como meta y se alerta por debajo del `95 %` (equivalente a más de 2 requisitos con ambigüedad). |
| **KPI-2: Índice de trazabilidad bidireccional de requisitos** | P2 | `X = (A / B) × 100`<br>**A:** Número de requisitos activos (`[RF-XX]` y `[RNF-XX]`) que cuentan simultáneamente con origen trazado (`N-X` / `NI-XX` / `[EXT-A/B]`), módulo padre asignado (`[MOD-XX]`) y actividad asociada (`[ACT-XX]`).<br>**B:** Total de requisitos activos en el repositorio.<br>**Fuente:** Auditoría de campos en GitHub Issues y vista *Registro de Requisitos*.<br>**Frecuencia:** En cada cierre de hito (`H1` a `H7`). | Porcentaje (`0–100 %`) | `100 %` | `< 98 %` | Responde directamente a CMMI `REQM SP 1.4` e ISO 6.4.2.3 g). Cualquier requisito sin origen o sin actividad asignada rompe el control de alcance (`04b`) y expone al proyecto a omisiones de interfaz (`#63` `[RSG-01]`). |
| **KPI-3: Tasa de volatilidad de requisitos por incremento** | P3 | `X = (C_add + C_mod + C_del) / B × 100`<br>**C_add / C_mod / C_del:** Número de requisitos agregados, modificados sustancialmente o eliminados después de aprobada la línea base del incremento.<br>**B:** Total de requisitos en la línea base vigente al inicio del incremento.<br>**Fuente:** Historial de comentarios y ediciones en issues `[RF-XX]` / `[RNF-XX]` y control de cambios del PMP (`08a` §5.3).<br>**Frecuencia:** Al cierre de cada incremento (`H2` a `H5`). | Porcentaje (`≥ 0 %`) | `≤ 5 %` | `> 10 %` | En `[[08b-Contrato]]` (Cláusula 10.3), los cambios acumulados superiores al `5 %` del esfuerzo desbordan la reserva de contingencia y exigen renegociación. Mantener la volatilidad `≤ 5 %` protege el colchón de `13,8 días` de la ruta crítica (`#73` `[ACT-02]`). |
