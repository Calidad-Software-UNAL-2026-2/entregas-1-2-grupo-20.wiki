# Paso 5.1 — Introducción a la Gestión de Riesgos

Redactar una breve introducción de cómo el equipo abordará la gestión
de riesgos, mediante un ejercicio de *tailoring* de los procesos
correspondientes de la norma de ciclo de vida (ISO/IEC/IEEE 12207:2017)
y de los objetivos y prácticas específicas y genéricas del CMMI
asociados a dicho proceso.

> Este ejercicio debe ser liderado por un (1) integrante del equipo,
> distinto de quienes lideren los ejercicios de *tailoring* de los
> Pasos 6 y 7, de modo que — entre este paso, el Paso 6 y los tres (3)
> procesos mínimos del Paso 7 — cada uno de los cinco integrantes del
> equipo realice un ejercicio completo e independiente de *tailoring*
> de ISO/IEC/IEEE 12207 y CMMI.

## Desarrollo del tailoring

* **Integrante líder de este ejercicio de tailoring:** **[Tomás Cardona Espejo P1]** *(distribución del equipo: este integrante lidera el Paso 5, P2 lidera el Paso 6 de estimación y cronograma, y los tres integrantes restantes liderarán cada uno un proceso crítico en el Paso 7)*.

### 1. Propósito y documentos complementarios
Este documento establece cómo se adapta (tailoring) y ejecuta el proceso de **Gestión de Riesgos** en **GeoDefense** (Paso 5 de la Entrega 1). Toma como insumo la línea base de requisitos aprobada en el Paso 2, el mapa de procesos del Paso 3 y el alcance, EDT y modelo de ciclo de vida incremental e iterativo definidos en el Paso 4, y fija las reglas bajo las cuales se identifican, analizan, priorizan y tratan los riesgos en los issues `[RSG-XX]`.

| Página / artefacto | Qué contiene | Relación con este proceso |
| :--- | :--- | :--- |
| `01-Extension-Modelo-Verbal` | Extensiones `[EXT-A]` (modo sin conexión) y `[EXT-B]` (auditoría y trazabilidad) | Fuente de riesgos técnicos y de seguridad críticos |
| `02e-Requisitos-Interfaz` | Interfaces con sistemas externos (cartografía, GPS, identidad, sistemas de defensa) | Fuente de riesgos de integración y dependencias externas |
| `04b-Declaracion-Alcance` | Objetivos (`OBJ-1` a `OBJ-8`), restricciones y EDT (`1.1` a `1.8`) | Marco contra el cual se evalúa el impacto de cada riesgo |
| `04c-Modelo-Ciclo-Vida` | Modelo incremental e iterativo (4 incrementos en 18 meses) | Define los puntos de revisión y actualización del registro |
| Issues `[RSG-XX]` + Project (*Registro de Riesgos*) | Riesgos identificados, análisis cualitativo y planes de acción | Resultado operativo y línea base de riesgos del proyecto |

---

### 2. Adaptación de ISO/IEC/IEEE 12207:2017 — Proceso 6.3.4 Gestión de Riesgos (*Risk Management*)

**Contexto que justifica la adaptación.** GeoDefense opera en un dominio de defensa con restricciones críticas: manejo de información sensible, requisitos exigentes de desempeño (`RNF-01` < 2 s, `RNF-02` 10.000 usuarios) y disponibilidad (`RNF-03` ≥ 99,9 %), operación sin conectividad en campo (`[EXT-A]`) e integración con sistemas externos aún no especificados en detalle (`02e-Requisitos-Interfaz`). Se selecciona el proceso **6.3.4 Gestión de Riesgos**, adaptando sus cinco actividades al alcance de planificación inicial de un proyecto de 18 meses.

* **Propósito textual de la norma (6.3.4.1):**
  > *"The purpose of the Risk Management process is to identify, analyze, treat and monitor the risks continuously."* (El propósito del proceso de Gestión de Riesgos es identificar, analizar, tratar y monitorear los riesgos de forma continua).

| Actividad y tarea de 6.3.4.3 | Decisión | Cita textual y justificación de la adaptación |
| :--- | :--- | :--- |
| **a) Planificar la gestión de riesgos (*Plan risk management*)** — tareas 1 y 2 | **Se aplica** | *"1) Define the risk management strategy. 2) Define and record the context of the risk management process."* Se define en esta página la estrategia, las cuatro categorías de riesgo, la matriz cualitativa $3 \times 3$ (*Baja/Media/Alta* × *Bajo/Medio/Alto*), los umbrales de exposición y las responsabilidades antes de registrar riesgos. |
| **b) Gestionar el perfil de riesgos (*Manage the risk profile*)** — tareas 1, 2 y 3 | **Se aplica** | *"1) Define and record the risk thresholds and conditions. 2) Establish and maintain a risk profile. 3) Periodically provide the relevant risk profile to stakeholders."* Se fijan umbrales (Bajo, Medio, Alto, Crítico), se mantiene el perfil en los issues `[RSG-XX]` y se revisa con el cliente hipotético (docente) al cierre de cada incremento. |
| **c) Analizar los riesgos (*Analyze risks*)** — tareas 1, 2, 3 y 4 | **Se aplica** | *"1) Identify risks in the categories described in the risk management context. 2) Estimate the likelihood of occurrence and consequence of each identified risk. 3) Evaluate each risk against its risk thresholds. 4) Define and record recommended treatment strategies and measures."* Cada riesgo se documenta con causa, efecto, calificación cualitativa de probabilidad e impacto, nivel de exposición y estrategia de respuesta. |
| **d) Tratar los riesgos (*Treat risks*)** — tareas 1, 2, 3 y 4 | **Se aplica parcialmente** | *"1) Identify recommended alternatives for risk treatment. 2) Implement risk treatment alternatives. 3) Monitor high-priority risks. 4) Coordinate management actions for selected risk treatments."* En esta entrega de planificación se diseñan los planes preventivos y de contingencia y se asignan responsables (tarea 1); su ejecución efectiva (tareas 2 a 4) queda programada dentro de los incrementos y respaldada por reservas en el Paso 6. |
| **e) Monitorear los riesgos (*Monitor risks*)** — tareas 1, 2 y 3 | **Se aplica parcialmente** | *"1) Continually monitor all risks and the risk management context for changes and evaluate the risks when their state changes. 2) Implement and monitor measures to evaluate the effectiveness of risk treatments. 3) Continuously monitor for the emergence of new risks and sources throughout the life cycle."* Se establece el protocolo de revisión obligatoria al cierre de cada uno de los 4 incrementos (`04c-Modelo-Ciclo-Vida`), sin ejecución operativa real por ser planificación inicial. |

---

### 3. Adaptación de CMMI — Objetivo genérico (GG 2) y Área de proceso Gestión de Riesgos (RSKM)

#### 3.1 Objetivo y prácticas genéricas (GG 2 *Institutionalize a Managed Process*)

| Práctica genérica | Cita textual y aplicación en el proyecto |
| :--- | :--- |
| **GP 2.2 *Plan the Process*** | *"Establish and maintain the plan for performing the process."* El plan del proceso queda definido en esta página (`05a`), fijando pasos, escala cualitativa $3 \times 3$ y criterio de salida (línea base de riesgos aprobada). |
| **GP 2.3 *Provide Resources*** | *"Provide adequate resources for performing the process, developing the work products, and providing the services of the process."* Se disponen los 5 integrantes del equipo, GitHub Issues (formulario `Riesgo`), el GitHub Project (*Registro de Riesgos*) y los artefactos de los Pasos 1 a 4. |
| **GP 2.4 *Assign Responsibility*** | *"Assign responsibility and authority for performing the process, developing the work products, and providing the services of the process."* Un integrante lidera este tailoring y cada issue `[RSG-XX]` tiene un responsable único (*Assignee*) encargado de monitorearlo y activar su plan de acción. |
| **GP 2.6 *Manage Configurations*** | *"Place designated work products of the process under appropriate levels of control."* El registro de riesgos consolidado constituye la línea base de riesgos en GitHub; toda actualización posterior queda registrada en el historial de cada issue. |
| **GP 2.7 *Identify and Involve Relevant Stakeholders*** | *"Identify and involve the relevant stakeholders of the process as planned."* Se involucra al docente como cliente hipotético para validar supuestos técnicos y riesgos derivados de integraciones externas. |
| **GP 2.10 *Review Status with Higher Level Management*** | *"Review the activities, status, and results of the process with higher level management and resolve issues."* El equipo presenta el registro de riesgos y las acciones sobre riesgos críticos al docente/monitor antes de consolidar la línea base. |

*Prácticas genéricas no seleccionadas:* **GP 2.1** (política organizacional), **GP 2.5** (entrenamiento formal), **GP 2.8** (monitoreo y control de proceso en ejecución real) y **GP 2.9** (evaluación objetiva de adherencia por auditor externo), omitidas por corresponder a una estructura organizacional permanente fuera del alcance de este ejercicio académico.

#### 3.2 Área de proceso Gestión de Riesgos (*Risk Management — RSKM*)

| Objetivo / Práctica específica | Decisión | Cita textual y justificación |
| :--- | :--- | :--- |
| **SG 1 *Prepare for Risk Management*** | **Aplica** | Prepara el marco metodológico antes de identificar riesgos. |
| **SP 1.1 *Determine Risk Sources and Categories*** | **Aplica** | *"Determine risk sources and categories."* Se establecen 4 categorías: Técnicos/Arquitectura, Seguridad/Datos Sensibles, Integración Externa y Gestión/Cronograma. |
| **SP 1.2 *Define Risk Parameters*** | **Aplica** | *"Define parameters used to analyze and categorize risks and to control the risk management effort."* Se define la matriz cualitativa $3 \times 3$ de **Probabilidad** (*Baja, Media, Alta*) × **Impacto** (*Bajo, Medio, Alto*) y sus umbrales de acción. |
| **SP 1.3 *Establish a Risk Management Strategy*** | **Aplica** | *"Establish and maintain the strategy to be used for risk management."* Se adoptan las estrategias del formulario (*Evitar, Mitigar, Transferir, Aceptar*) y las reglas de escalamiento. |
| **SG 2 *Identify and Analyze Risks*** | **Aplica** | Identifica, evalúa y prioriza los riesgos concretos de GeoDefense. |
| **SP 2.1 *Identify Risks*** | **Aplica** | *"Identify and document the risks."* Cada riesgo se registra en un issue `[RSG-XX]` bajo la estructura *Causa → Riesgo → Efecto*. |
| **SP 2.2 *Evaluate, Categorize, and Prioritize Risks*** | **Aplica** | *"Evaluate, categorize, and prioritize each identified risk using the defined risk parameters."* Se clasifica cada riesgo en la matriz $3 \times 3$ para priorizar aquellos de exposición Crítica y Alta. |
| **SG 3 *Mitigate Risks*** | **Aplica parcialmente** | Establece los planes de acción para riesgos prioritarios. |
| **SP 3.1 *Develop Risk Mitigation Plans*** | **Aplica** | *"Develop a risk mitigation plan for the most important risks to the project, as defined by the risk management strategy."* Todo riesgo incluye su plan de acción concreto (preventivo, de evitación, transferencia o contingencia). |
| **SP 3.2 *Implement Risk Mitigation Plans*** | **Aplica parcialmente** | *"Monitor the status of each risk periodically and implement the risk mitigation plan as appropriate."* Al tratarse de planificación inicial, se define el protocolo de monitoreo por incremento y se enlazan las acciones preventivas con las actividades del cronograma (Paso 6). |

---

### 4. Narrativa de implementación en GeoDefense

1. **Categorización de fuentes (SP 1.1):** El líder del tailoring convoca al equipo para revisar el enunciado, las extensiones `[EXT-A]` y `[EXT-B]`, las interfaces (`02e`) y la EDT (`04b`), clasificando los riesgos en cuatro categorías:
   * *Técnicos y de Arquitectura:* Desempeño de mapas (`RNF-01`), concurrencia de 10.000 usuarios (`RNF-02`), portabilidad móvil (`RNF-10`) y conflictos de sincronización sin conexión (`MOD-08` `[EXT-A]`, `RNF-04`).
   * *Seguridad y Datos Sensibles:* Exposición de información militar clasificada (`RNF-06`), fallos en 2FA sin conexión (`RF-02`) o alteración de registros de auditoría (`MOD-09` `[EXT-B]`, `RNF-07`).
   * *Integración y Dependencias Externas:* Retrasos o incompatibilidades con sistemas de defensa existentes y proveedores de cartografía/GPS no definidos aún por el cliente (`02e-Requisitos-Interfaz`, `RNF-11`).
   * *Gestión, Alcance y Cronograma:* Desviaciones en los 18 meses de ejecución, ambigüedad en definiciones del enunciado (como "casi en tiempo real") o cuellos de botella en el equipo de 5 personas.

2. **Escala cualitativa $3 \times 3$ y umbrales de exposición (SP 1.2):** En coherencia exacta con los campos del formulario de GitHub Issues, cada riesgo se evalúa cualitativamente según su **Probabilidad de ocurrencia** y su **Impacto (Severidad)**:
   * **Probabilidad de ocurrencia:**
     * `Baja` (< 30 %): Evento poco frecuente o que requiere condiciones excepcionales para ocurrir.
     * `Media` (30 % – 60 %): Evento plausible que puede presentarse durante el desarrollo o integración si no se controla.
     * `Alta` (> 60 %): Evento altamente probable dadas las restricciones o ambigüedades actuales del dominio.
   * **Impacto (Severidad):**
     * `Bajo`: Desviación menor absorbible dentro del mismo incremento sin afectar hitos ni umbrales de RNF.
     * `Medio`: Afecta un módulo o exige ajustes en alcance/cronograma de un incremento sin comprometer el plazo total.
     * `Alto`: Compromete la seguridad de datos clasificados, incumple umbrales críticos de RNF o pone en riesgo el plazo global de 18 meses.

   **Matriz de exposición y umbral de respuesta ($P \times I$):**

   | Probabilidad \ Impacto | **Impacto Bajo** | **Impacto Medio** | **Impacto Alto** |
   | :--- | :--- | :--- | :--- |
   | **Probabilidad Alta** | **Medio** | **Alto** | **Crítico** |
   | **Probabilidad Media** | **Bajo** | **Medio** | **Alto** |
   | **Probabilidad Baja** | **Bajo** | **Bajo** | **Medio** |

   * **Crítico (`Alta × Alto`):** Intolerable. Exige acciones preventivas o de evitación desde la arquitectura base / Incremento 1 y plan de contingencia explícito.
   * **Alto (`Alta × Medio` o `Media × Alto`):** Exige acciones obligatorias de mitigación/evitación vinculadas a actividades del cronograma y respaldo en la reserva de contingencia (Paso 6).
   * **Medio (`Alta × Bajo`, `Media × Medio` o `Baja × Alto`):** Requiere plan de mitigación, evitación o transferencia y revisión obligatoria al cierre de cada incremento.
   * **Bajo (`Media × Bajo`, `Baja × Medio` o `Baja × Bajo`):** Se acepta bajo monitoreo pasivo al cierre de cada incremento.

3. **Registro y trazabilidad (SP 1.3, SG 2, SG 3):** Cada riesgo se documenta como un issue `[RSG-XX]` con label `riesgo` completando los campos estructurados del repositorio: *Causa (El origen)*, *Efecto (El impacto en el proyecto)*, *Probabilidad de ocurrencia*, *Impacto (Severidad)*, *Estrategia de respuesta* (`Evitar`, `Mitigar`, `Transferir` o `Aceptar`), *Plan de acción (Preventivo o de Contingencia)* y *Responsable (`Assignee`)* del equipo (`P1` a `P5`). Al cierre de cada uno de los **4 incrementos** (`04c-Modelo-Ciclo-Vida`), el equipo revisa el estado de los riesgos activos y actualiza el registro antes de iniciar el siguiente incremento.

---

> El Registro de Riesgos completo (causa, efecto, responsable, análisis
> cualitativo, estrategia, plan de acción) se lleva como **Issues** con
> label `riesgo` — ver vista "Registro de Riesgos" en el Project.
