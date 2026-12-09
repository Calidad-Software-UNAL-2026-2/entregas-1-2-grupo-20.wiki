# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

Redactar una breve introducción de cómo el equipo abordará la
estimación de esfuerzos, el cronograma y el presupuesto, mediante un
ejercicio de *tailoring* de los procesos correspondientes de la norma
de ciclo de vida (ISO/IEC/IEEE 12207:2017) y de los objetivos y
prácticas específicas y genéricas del CMMI asociados a dichos procesos.

> Este ejercicio debe ser liderado por un (1) integrante del equipo,
> distinto de quien lideró el Paso 5, de modo que — junto con los tres
> (3) procesos mínimos del Paso 7 — cada uno de los cinco integrantes
> del equipo realice un ejercicio completo e independiente de
> *tailoring* de ISO/IEC/IEEE 12207 y CMMI.

## Desarrollo del tailoring

_## Desarrollo del tailoring

* **Integrante líder de este ejercicio de tailoring:** **[Juan Bastidas — P2]** *(distribución del equipo: distinto de quien lideró el Paso 5 y de los tres integrantes que liderarán cada uno un proceso crítico en el Paso 7)*.

### 1. Propósito y documentos complementarios
Este documento define cómo se adapta (tailoring) y ejecuta el proceso de **estimación de esfuerzos, construcción del cronograma y definición del presupuesto** en **GeoDefense** (Paso 6 de la Entrega 1). Retoma directamente la actividad **6.3.1.3 b)** de la ISO/IEC/IEEE 12207:2017 y las prácticas **SP 1.4** y **SP 2.1** de CMMI PP que quedaron explícitamente pospuestas en el Paso 4 (`04a-Tailoring-Normativo-Planificacion-Proyecto`), tomando como entrada la línea base de requisitos (`02b`–`02e`), la EDT (`04b`), el ciclo de vida incremental e iterativo (`04c`) y el registro de riesgos (`[RSG-01]` a `[RSG-10]`).

| Página / artefacto | Qué contiene | Relación con este proceso |
| :--- | :--- | :--- |
| `04b-Declaracion-Alcance` | Paquetes de trabajo de la EDT (`1.1` a `1.8`) | Define los hitos (*Milestones*) y paquetes base del cronograma |
| `04c-Modelo-Ciclo-Vida` | 4 incrementos funcionales + fase inicial + cierre en 18 meses | Define la secuencia y dependencias entre los incrementos |
| Issues `[RSG-01]` a `[RSG-10]` | Riesgos priorizados y planes de mitigación/contingencia | Determina actividades preventivas y la reserva de contingencia |
| Hoja de cálculo externa (adjunta) | Cálculo detallado de FPA, Planning Poker, PERT y Curva S | Respaldo cuantitativo de esfuerzo, duración y costo |
| Issues `[ACT-XX]` + Project (*Roadmap*) | Hitos, actividades, tiempos PERT y ruta crítica | Cronograma operativo del proyecto |
| `06b-Presupuesto-Curva-S` | Presupuesto, reservas y Curva S acumulada | Línea base de costos del proyecto |

---

### 2. Adaptación de ISO/IEC/IEEE 12207:2017 — Proceso 6.3.1 Planificación del Proyecto (Actividad b)

**Contexto que justifica la adaptación.** En el Paso 4 se ejecutó la actividad *a) Definir el proyecto* (alcance, EDT y ciclo de vida). En este Paso 6 se ejecuta la actividad **b) Planificar la gestión del proyecto y la gestión técnica (*Plan project and technical management*)**, adaptando sus tareas al contexto de un equipo de 5 integrantes, 18 meses de duración y un presupuesto aún no fijado por el cliente.

* **Propósito textual de la norma (6.3.1.1):**
  > *"The purpose of the Project Planning process is to produce and communicate effective and workable plans."* (El propósito del proceso de Planificación del Proyecto es producir y comunicar planes efectivos y viables).

| Tarea de la actividad 6.3.1.3 b) | Decisión | Cita textual y justificación de la adaptación |
| :--- | :--- | :--- |
| **b) tarea 1: Definir y mantener un cronograma basado en objetivos de gestión y técnicos** | **Se aplica** | *"1) Define and maintain a project schedule based on management and technical objectives."* Se construye en GitHub Projects (*Roadmap*) a partir de los 8 paquetes de nivel 2 de la EDT (`1.1` a `1.8`), aplicando estimación PERT de tres valores y determinando la ruta crítica dentro del límite de 18 meses. |
| **b) tarea 2: Definir logros/hitos y criterios de éxito** | **Se aplica** | *"2) Define project achievements and achievement criteria."* Cada paquete de nivel 2 de la EDT se configura como un *Milestone* en GitHub con criterios verificables de cierre alineados con `04c-Modelo-Ciclo-Vida`. |
| **b) tarea 3: Definir costos del proyecto y elaborar un presupuesto** | **Se aplica** | *"3) Define project costs and establish a budget."* Se calcula el costo base a partir del esfuerzo estimado (FPA y Planning Poker) más infraestructura, incorporando reservas de contingencia y de gestión en `06b-Presupuesto-Curva-S`. |
| **b) tarea 4: Definir roles, responsabilidades y autoridades** | **Se aplica** | *"4) Define roles, responsibilities, and authorities."* Cada actividad `[ACT-XX]` tiene asignado un responsable (`P1` a `P5`) coherente con la distribución de módulos y riesgos. |
| **b) tarea 5: Definir infraestructura y servicios necesarios** | **Se aplica parcialmente** | *"5) Define the infrastructure and services required."* Se incluyen los entornos de nube, pruebas y herramientas habilitantes en el presupuesto, sin detallar adquisiciones reales de hardware por estar fuera de alcance (`04b`). |
| **b) tarea 6: Definir necesidades de adquisición** | **No se aplica** | *"6) Define acquisition needs."* Los servicios externos (cartografía, GPS) se asumen provistos por el cliente o mediante estándares abiertos (`02e`), sin gestionar licitaciones de compra en esta entrega. |
| **b) tarea 7: Generar y comunicar el plan integrado** | **Se aplica parcialmente** | *"7) Generate and communicate the integrated project management plan."* Los artefactos generados aquí quedan listos para integrarse en el PMP consolidado del Paso 8 (`08a-PMP`). |

---

### 3. Adaptación de CMMI — Objetivo genérico (GG 2) y Área de proceso Planificación del Proyecto (PP)

#### 3.1 Objetivo y prácticas genéricas (GG 2 *Institutionalize a Managed Process*)

| Práctica genérica | Cita textual y aplicación en el proyecto |
| :--- | :--- |
| **GP 2.2 *Plan the Process*** | *"Establish and maintain the plan for performing the process."* Se sigue la secuencia: estimación paramétrica (FPA) → estimación por consenso (Planning Poker) → red PERT y ruta crítica → presupuesto y Curva S. |
| **GP 2.3 *Provide Resources*** | *"Provide adequate resources for performing the process, developing the work products, and providing the services of the process."* Equipo de 5 integrantes, hoja de cálculo de estimación, GitHub Issues (`Actividad`) y vista *Roadmap* del Project. |
| **GP 2.4 *Assign Responsibility*** | *"Assign responsibility and authority for performing the process, developing the work products, and providing the services of the process."* `P2` lidera este tailoring y cada actividad `[ACT-XX]` queda asignada a un integrante responsable. |
| **GP 2.6 *Manage Configurations*** | *"Place designated work products of the process under appropriate levels of control."* La hoja de cálculo adjunta, el cronograma y la línea base de costos quedan versionados en el repositorio y la wiki. |
| **GP 2.7 *Identify and Involve Relevant Stakeholders*** | *"Identify and involve the relevant stakeholders of the process as planned."* Todo el equipo participa en las rondas de Planning Poker y valida los supuestos de productividad con el docente (cliente hipotético). |
| **GP 2.10 *Review Status with Higher Level Management*** | *"Review the activities, status, and results of the process with higher level management and resolve issues."* El equipo revisa la ruta crítica y el presupuesto total con el docente/monitor antes de consolidar la línea base. |

*Prácticas genéricas no seleccionadas:* **GP 2.1**, **GP 2.5**, **GP 2.8** y **GP 2.9**, omitidas por las mismas razones organizacionales documentadas en el Paso 5.

#### 3.2 Área de proceso Planificación del Proyecto (*Project Planning — PP*)

| Objetivo / Práctica específica | Decisión | Cita textual y justificación |
| :--- | :--- | :--- |
| **SG 1 *Establish Estimates*** | **Aplica** | Completa la estimación cuantitativa de tamaño, esfuerzo y costo iniciada preliminarmente en el Paso 4. |
| **SP 1.2 *Estimate Attributes of Work Products and Tasks*** | **Aplica** | *"Establish and maintain estimates of the attributes of the work products and tasks."* Se mide el tamaño funcional del software mediante **Análisis de Puntos de Función (FPA / IFPUG)** y la complejidad relativa mediante **Planning Poker (Story Points)**. |
| **SP 1.4 *Estimate Project Effort and Cost*** | **Aplica** | *"Estimate the project effort and costs for the work products and tasks based on estimation rationale."* Se convierte el tamaño estimado en horas-persona y se calcula el costo directo de mano de obra e infraestructura. |
| **SG 2 *Develop a Project Plan*** | **Aplica** | Formaliza el cronograma y el presupuesto del proyecto. |
| **SP 2.1 *Establish the Budget and Schedule*** | **Aplica** | *"Establish and maintain the project's budget and schedule."* Se construye el cronograma con estimación **PERT** ($t_e = \frac{O + 4M + P}{6}$), dependencias y ruta crítica en GitHub Projects, y el presupuesto escalonado (Curva S) con reservas en `06b`. |
| **SP 2.4 *Plan Needed Knowledge and Skills / Resources*** | **Aplica** | *"Plan for resources needed to perform the project."* Se asignan los 5 roles del equipo a las actividades según su carga horaria mensual disponible. |
| **SP 2.7 *Establish the Project Plan*** | **Se pospone al Paso 8** | *"Establish and maintain the overall project plan content."* La integración documental completa se realiza en `08a-PMP` siguiendo la ISO 16326:2009. |

---

### 4. Narrativa de implementación

1. **Triangulación de esfuerzo (SP 1.2 y SP 1.4):** Para evitar sesgos de una única técnica en un sistema de 18 meses con requisitos críticos de seguridad (`[EXT-B]`) y operación sin conexión (`[EXT-A]`), el equipo aplica dos métodos complementarios en la hoja de cálculo adjunta:
   * **Análisis de Puntos de Función (FPA):** Se clasifican las funciones transaccionales (`EI`, `EO`, `EQ`) y de datos (`ILF`, `EIF`) derivadas de los 37 RF, obteniendo **293 Puntos de Función Sin Ajustar (PFSA)**. Aplicando las 14 Características Generales del Sistema (con peso alto en rendimiento, concurrencia de 10.000 usuarios, seguridad y procesamiento distribuido offline), se obtiene un Factor de Ajuste de **1,13**, resultando en **331 Puntos de Función Ajustados (PFA)**. Con una tasa de entrega de **24 horas-persona/PFA** (ciclo completo: análisis, arquitectura, desarrollo, pruebas y gestión), el esfuerzo estimado es de **7.944 horas-persona**.
   * **Planning Poker:** Los 5 integrantes estiman en rondas de consenso (escala Fibonacci modificada) los 37 RF y las historias técnicas asociadas a los 12 RNF, obteniendo **272 Story Points (SP)**. Con una velocidad histórica de referencia de **30 horas-persona/SP** (ciclo completo), el esfuerzo estimado es de **8.160 horas-persona**.
   * **Consolidación:** La diferencia entre ambas técnicas es inferior al **2,7 %**, por lo que se adopta el promedio (**8.052 horas-persona**, redondeado a **8.050 horas-persona**) como esfuerzo más probable ($M$) para alimentar las actividades `[ACT-XX]` y el presupuesto.
2. **Cronograma PERT y Ruta Crítica (SP 2.1):** Cada paquete de trabajo de la EDT (`1.1` a `1.8`) se desglosa en actividades `[ACT-XX]` en GitHub Issues (label `actividad`), definiendo predecesoras y duraciones **Optimista ($O$)**, **Más Probable ($M$)** y **Pesimista ($P$)** para calcular la duración esperada $t_e = (O + 4M + P)/6$ y trazar la ruta crítica hasta el mes 18.
_

---

## Estimación de esfuerzos (FPA + Planning Poker)

_Desarrollar en una hoja de cálculo externa (Excel/Sheets) y adjuntarla
arrastrándola a este editor. Debajo, agregar la tabla-resumen con los
resultados finales de ambas técnicas._

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | | |
| Planning Poker | | |

<!-- Arrastra aquí el archivo de Excel con el detalle completo -->

---

> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap". El presupuesto y la curva S
> se documentan en [[06b-Presupuesto-Curva-S]].
