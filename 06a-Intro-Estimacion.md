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

* **Integrante líder de este ejercicio de tailoring:** **Juan Camilo Bastidas Alvarez — P2** *(distribución del equipo: distinto de quien lideró el Paso 5 y de los tres integrantes que liderarán cada uno un proceso crítico en el Paso 7)*.

### 1. Propósito y artefactos de entrada
Esta página define cómo se adapta y ejecuta el proceso de **estimación de esfuerzos, cronograma y presupuesto** de GeoDefense. Toma como entradas la línea base de requisitos (`02b` a `02e` e issues), la EDT (`04b`), el ciclo de vida incremental e iterativo (`04c`) y el registro de riesgos (`[RSG-01]` a `[RSG-10]`).

| Artefacto | Qué contiene | Relación con este proceso |
| :--- | :--- | :--- |
| `04b-Declaracion-Alcance` | EDT `1.1` a `1.8` | Los 8 paquetes de nivel 2 se agrupan en 7 Milestones (1.1 y 1.2 forman el primero); los de nivel 3 son las 18 actividades |
| `04c-Modelo-Ciclo-Vida` | 4 incrementos + fase inicial + cierre en 18 meses | Define la secuencia y las ventanas de tiempo |
| Issues `[RSG-01]` a `[RSG-10]` | Riesgos y planes | Justifican las reservas y los colchones |
| Hoja `Estimacion-GeoDefense.xlsx` (adjunta) | FPA, Planning Poker, PERT, ruta crítica, presupuesto y curva S | Respaldo cuantitativo |
| Issues `[ACT-XX]` + Project (Roadmap) | Actividades, PERT, ruta crítica | Cronograma operativo |
| `06b-Presupuesto-Curva-S` | Presupuesto, reservas y curva S | Línea base de costos |

### 2. ISO/IEC/IEEE 12207:2017 — Proceso 6.3.1 Project Planning
* **Propósito (6.3.1.1):** "The purpose of the Project Planning Process is to produce and coordinate effective and workable plans."
* **Actividad 6.3.1.3 b) "Plan project and technical management"**. En el Paso 4 se ejecutó la actividad a) (definir el proyecto); aquí se ejecuta la b).

| Tarea de 6.3.1.3 b) | Decisión | Cita y justificación |
| :--- | :--- | :--- |
| 1 | Se aplica | "Define and maintain a project schedule based on management and technical objectives." Cronograma en GitHub Projects (Roadmap), con PERT y ruta crítica dentro de los 18 meses. |
| 2 | Se aplica | "Define project achievements and achievement criteria." Cada paquete de nivel 2 de la EDT es un Milestone (1.1 y 1.2 se agrupan en H1) con criterios de cierre de `04c`. |
| 3 | Se aplica | "Define project costs and establish a budget." Presupuesto con reservas de contingencia y de gestión en `06b`. |
| 4 | Se aplica | "Define roles, responsibilities, and authorities." Cada `[ACT-XX]` tiene responsable (P1 a P5), coherente con módulos y riesgos. |
| 5 | Parcial | "Define the infrastructure and services required." Se presupuestan nube y entornos; no se detalla hardware (fuera de alcance, `04b`). |
| 6 | No se aplica | "Define acquisition needs." Cartografía y GPS los provee el cliente o proveedores estándar (`02e`). |
| 7 | Parcial | "Generate and communicate the integrated project management plan." Los artefactos alimentan el PMP del Paso 8. |

### 3. CMMI-DEV v1.3
#### 3.1 Objetivo y prácticas genéricas (GG 2: "The process is institutionalized as a managed process.")
| Práctica | Cita y aplicación |
| :--- | :--- |
| GP 2.2 Plan the Process | "Establish and maintain the plan for performing the process." Secuencia: FPA → Planning Poker → consolidación → PERT y ruta crítica → presupuesto y curva S. |
| GP 2.3 Provide Resources | "Provide adequate resources for performing the process, developing the work products, and providing the services of the process." Equipo de 5, hoja de cálculo, GitHub Issues y Project. |
| GP 2.4 Assign Responsibility | "Assign responsibility and authority for performing the process, developing the work products, and providing the services of the process." P2 lidera; cada actividad tiene responsable. |
| GP 2.6 Manage Configurations | "Place designated work products of the process under appropriate levels of control." Hoja, cronograma y línea base versionados en repositorio y wiki. |
| GP 2.7 Identify and Involve Relevant Stakeholders | "Identify and involve the relevant stakeholders of the process as planned." Todo el equipo participa en el Planning Poker y se validan supuestos con el docente. |
| GP 2.10 Review Status with Higher Level Management | "Review the activities, status, and results of the process with higher level management and resolve issues." Revisión con el docente antes de fijar la línea base. |

*No seleccionadas:* GP 2.1, 2.5, 2.8 y 2.9 (por las mismas razones organizacionales documentadas en el Paso 5). GG 3 se excluye por ser de nivel organizacional.

#### 3.2 Project Planning (PP) — "The purpose of Project Planning (PP) is to establish and maintain plans that define project activities."
| Objetivo / práctica | Decisión | Cita y justificación |
| :--- | :--- | :--- |
| SG 1 Establish Estimates | Aplica | "Estimates of project planning parameters are established and maintained." |
| SP 1.2 | Aplica | "Establish and maintain estimates of the attributes of the work products and tasks." Tamaño con FPA y complejidad relativa con Planning Poker. |
| SP 1.4 | Aplica | "Estimate the project effort and cost for the work products and tasks based on estimation rationale." Se convierte el tamaño en personas-día y se calcula el costo. |
| SG 2 Develop a Project Plan | Aplica | "A project plan is established and maintained as the basis for managing the project." |
| SP 2.1 | Aplica | "Establish and maintain the project's budget and schedule." PERT, ruta crítica, Gantt, presupuesto y curva S. |
| SP 2.2 | Aplica | "Identify and analyze project risks." Se remite al Paso 5; origina las reservas. |
| SP 2.4 | Aplica | "Plan for necessary resources to perform the project." Asignación de los 5 roles a las actividades. |
| SP 2.7 | Se pospone al Paso 8 | "Establish and maintain the overall project plan." Se integra en `08a-PMP`. |

### 4. Narrativa de implementación
1. **Triangulación de esfuerzo (SP 1.2 y SP 1.4).** Para no depender de una sola técnica en un sistema de 18 meses con seguridad crítica, auditoría `[EXT-B]` y modo sin conexión `[EXT-A]`, se usan dos técnicas en la hoja adjunta.
   * **FPA:** a partir de las funciones de datos (9 ILF, 4 EIF) y transaccionales (13 EI, 7 EO, 8 EQ) se obtienen **252 puntos sin ajustar**. Las 14 características generales suman 46, por lo que el factor de ajuste es **1,11** y los puntos ajustados son **279,7**. Con **24 horas por punto** (sistema crítico, geoespacial y seguro; 8 horas por persona-día) el esfuerzo de construcción es **839,2 personas-día**.
   * **Planning Poker:** los 5 integrantes votan por módulo con escala Fibonacci y se llega a consenso: **343 puntos de historia** sobre los 9 módulos (37 RF). Con **2,5 personas-día por punto** el esfuerzo es **857,5 personas-día**.
   * **Consolidación:** la diferencia entre técnicas es de 2,2 %. Se adopta el promedio, **848 personas-día de construcción**. Sumando requisitos y arquitectura (190), pruebas, calidad y seguridad (330), gestión (220) y transición (210), el **esfuerzo total es 1 798 personas-día** (≈ 4,6 personas de tiempo completo durante 78 semanas).
2. **Cronograma PERT y ruta crítica (SP 2.1).** Los 8 paquetes de nivel 2 de la EDT se agrupan en 7 Milestones (1.1 y 1.2 forman H1) y los 18 de nivel 3 son actividades `[ACT-XX]` (label `actividad`). Cada una tiene tiempo optimista, más probable y pesimista, y su duración esperada es tₑ = (O + 4M + P)/6. La ruta crítica dura **376,2 días hábiles (75,2 semanas)**; con el plazo de 390 días queda un colchón de 13,8 días y una probabilidad de 85,4 % de cumplirlo (σ de la ruta = 13,1 días). Cada fase termina dentro de la ventana de meses del `04c`.
3. **Presupuesto (SP 2.1).** Esfuerzo × tarifa más costos directos, con reserva de contingencia (10 %) y de gestión (5 %); se distribuye en 18 meses (`06b`).

---

## Estimación de esfuerzos (FPA + Planning Poker)

El detalle completo (funciones de datos y transaccionales, factores de ajuste, votos de cada integrante por módulo, PERT, ruta crítica y presupuesto) está en la hoja de cálculo adjunta `Estimacion-GeoDefense.xlsx`.

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | 252 PF sin ajustar × VAF 1,11 = **279,7 PF** ajustados | 9 ILF, 4 EIF, 13 EI, 7 EO y 8 EQ; 14 características generales (suma 46); 24 horas por PF y 8 horas por persona-día → **839,2 personas-día** de construcción |
| Planning Poker | **343 puntos de historia** | Consenso en escala Fibonacci sobre los 9 módulos (37 RF); 2,5 personas-día por punto → **857,5 personas-día** de construcción |
| Consolidado | **848 personas-día** de construcción (promedio) | Diferencia entre ambas técnicas: 2,2 % |
| Esfuerzo total | **1 798 personas-día** | 848 de construcción + 190 de requisitos y arquitectura + 330 de pruebas, calidad y seguridad + 220 de gestión + 210 de transición (≈ 4,6 personas de tiempo completo durante 78 semanas) |

<!-- Arrastra aquí el archivo de Excel con el detalle completo -->
[Estimacion.xlsx](https://github.com/user-attachments/files/36271914/Estimacion.xlsx)

### Diagrama de Gantt (referencia)

Las barras rojas son la ruta crítica; las mismas fechas están en la vista Roadmap del Project.

<img width="2025" height="1200" alt="gantt-geodefense" src="https://github.com/user-attachments/assets/a4e5bdd4-3af0-4107-856d-eda329e7e652" />


---

> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap". El presupuesto y la curva S
> se documentan en [[06b-Presupuesto-Curva-S]].