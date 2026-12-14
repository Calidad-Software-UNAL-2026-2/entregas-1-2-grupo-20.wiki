# Paso 7c — Proceso: Definición de necesidades y requisitos de los interesados

## 1. Identificación del proceso

- **Nombre del proceso:** Definición de necesidades y requisitos de los interesados (ISO/IEC/IEEE 12207:2017, 6.4.2; CMMI: Requirements Development y Requirements Management)
- **Líder del ejercicio:** Angel Sebastian Cuaran Cruz (P3)
- **Relacionado con (de la tabla de selección de 07a):** Calidad y Riesgos
- **Justificación de la selección:** Aparece en las tres tablas de 07a y es la causa más probable de defectos de calidad: un requisito no funcional sin umbral medible produce un sistema que cumple lo funcional pero no la calidad exigida. Enfrenta `[RSG-07]` (ambigüedad en definiciones operativas, exposición alta) y `[RSG-01]` (interfaces no definidas), y su actividad `[ACT-04]` abre la ruta crítica.

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **6.4.2.1 Purpose:** *"The purpose of the Stakeholder Needs and Requirements Definition Process is to define the stakeholder requirements for a system that can provide the capabilities needed by users and other stakeholders in a defined environment."* | **Se aplica** | Es el objetivo de las páginas `02b` a `02e` y de los issues de requisitos. |
| **Resultado a):** *"Stakeholders of the system are identified."* | **Se aplica** | Actores identificados en `02b`. |
| **Resultado d):** *"Stakeholder needs are prioritized and transformed into clearly defined stakeholder requirements."* | **Se aplica** | Las necesidades `NI-XX` de `02d` se transforman en RF y RNF, priorizados por incremento. |
| **Resultado e):** *"Critical performance measures are defined."* | **Se aplica** | Cada RNF declara métrica y umbral (tiempo menor a 2 s, 10 000 usuarios, SUS mayor o igual a 75). |
| **Resultado g):** *"Traceability of stakeholder requirements to stakeholders and their needs is established."* | **Se aplica** | Campo "Origen / Trazabilidad" en cada issue. |
| **Actividad a) Prepare for stakeholder needs and requirements definition:** *"1. Identify the stakeholders who have an interest in the system throughout its life cycle. 2. Define the stakeholder needs and requirements definition strategy. 3. Identify or maintain the resources needed to perform stakeholder needs and requirements definition activities."* | **Se aplica** | Se identifica a los interesados y se define la estrategia de elicitación (revisiones con el docente al inicio y cierre de cada incremento). |
| **Actividad b) Define stakeholder needs:** *"1. Elicit stakeholder needs from identified stakeholders. 2. Define the context of use, operational concept and scenarios for the system."* | **Se aplica** | Se parte del enunciado inicial y de las extensiones `[EXT-A]` y `[EXT-B]`. |
| **Actividad c) Develop the operational concept and other life cycle concepts:** *"1. Define operational concepts and scenarios for intended operational environments. 2. Define life cycle concepts for acquisition, deployment, operation, support, and disposal."* | **Se aplica parcialmente** | Solo el concepto de operación en campo; no se define concepto de retiro por estar fuera de alcance. |
| **Actividad d) Transform stakeholder needs into stakeholder requirements:** *"1. Identify requirements and constraints for function, performance, quality attributes, security, safety, and operational environment. 2. Transform stakeholder needs into stakeholder requirements."* | **Se aplica** | Redacción de RF con historia de usuario y de RNF con métrica cuantitativa. |
| **Actividad e) Analyze stakeholder requirements:** *"1. Analyze stakeholder requirements for clarity, completeness, consistency, feasibility, and testability. 2. Define critical performance measures."* | **Se aplica** | Revisión cruzada entre integrantes para detectar ambigüedades o contradicciones. |
| **Actividad f) Manage the stakeholder needs and requirements definition:** *"1. Obtain agreement on stakeholder requirements. 2. Maintain traceability of stakeholder requirements to stakeholder needs. 3. Maintain baseline control of stakeholder requirements."* | **Se aplica** | Control de cambios al cierre de cada incremento y mantenimiento de líneas base. |

---

## 3. Caracterización según CMMI

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **Requirements Development (RD):** *"The purpose of Requirements Development (RD) is to elicit, analyze, and establish customer, product, and product component requirements."* | **Aplica** | Núcleo de este proceso. |
| **SG 1:** *"Stakeholder needs, expectations, constraints, and interfaces are collected and translated into customer requirements."* | **Aplica** | Es lo que se documenta en `02c`, `02d` y `02e`. |
| **SP 1.1:** *"Elicit stakeholder needs, expectations, constraints, and interfaces for all phases of the product lifecycle."* | **Aplica** | Se amplía el enunciado con las extensiones del equipo. |
| **SP 1.2:** *"Transform stakeholder needs, expectations, constraints, and interfaces into prioritized customer requirements."* | **Aplica** | Priorización por incremento (`04c`). |
| **SG 3:** *"The requirements are analyzed and validated."* | **Aplica** | Se analizan y validan con el docente. |
| **SP 3.2:** *"Establish and maintain a definition of required functionality and quality attributes."* | **Aplica** | Origen de los RNF medibles. |
| **SP 3.3:** *"Analyze requirements to ensure that they are necessary and sufficient."* | **Aplica** | Revisión cruzada entre integrantes. |
| **SP 3.5:** *"Validate requirements to ensure the resulting product will perform as intended in the user's environment using multiple techniques as appropriate."* | **Aplica parcialmente** | Escenarios y revisión con el docente; no hay usuarios reales. |
| **SG 2, SP 3.1 y SP 3.4** | **No aplica** | Requisitos cubiertos en análisis posterior; fuera de alcance de esta fase. |
| **Requirements Management (REQM):** *"The purpose of Requirements Management (REQM) is to manage requirements of the project's products and product components and to ensure alignment between those requirements and the project's plans and work products."* | **Aplica** | Mantiene la alineación de requisitos con el plan. |
| **SG 1:** *"Requirements are managed and inconsistencies with project plans and work products are identified."* | **Aplica** | Base de la gestión de cambios. |
| **SP 1.1:** *"Develop an understanding with the requirements providers on the meaning of the requirements."* | **Aplica** | Parametrización de definiciones abiertas (`[RSG-07]`). |
| **SP 1.2:** *"Obtain commitment to the requirements from project participants."* | **Aplica** | Línea base aprobada por el equipo. |
| **SP 1.3:** *"Manage changes to the requirements as they evolve during the project."* | **Aplica** | Cambios registrados en el issue afectado. |
| **SP 1.4:** *"Maintain bidirectional traceability among requirements and work products."* | **Aplica** | Sub-issues, campo de origen y vínculos a `[ACT-XX]`. |
| **SP 1.5:** *"Ensure that project plans and work products remain aligned with the requirements."* | **Aplica** | Revisión de impactos en cronograma y reservas. |
| **GG 2:** *"The process is institutionalized as a managed process."* | **Aplica** | Institucionalización de la práctica. |
| **GP 2.2:** *"Establish and maintain the plan for performing the process."* | **Aplica** | Plan breve del proceso en la wiki. |
| **GP 2.4:** *"Assign responsibility and authority for performing the process, developing the work products, and providing the services of the process."* | **Aplica** | P3 lidera la ejecución. |
| **GP 2.6:** *"Place designated work products of the process under appropriate levels of control."* | **Aplica** | Historial de wiki e issues en GitHub. |
| **GP 2.7:** *"Identify and involve the relevant stakeholders of the process as planned."* | **Aplica** | El docente actúa como cliente hipotético. |
| **GP 2.10:** *"Review the activities, status, and results of the process with higher level management and resolve issues."* | **Aplica** | Revisión con el docente antes de dar la línea base por cerrada. |
| **GP 2.1, 2.3, 2.5, 2.8, 2.9 y GG 3** | **No aplican** | Aspectos organizacionales o de nivel de madurez superior. |

---

## 4. Narrativa de implementación consolidada

> **Caso ilustrativo.** El equipo de GeoDefense, cinco integrantes (P1 a P5) con el docente como cliente hipotético, ya tiene el enunciado y las dos extensiones del Paso 1. P3 lidera este proceso. Entre paréntesis se indica la cláusula que respalda cada decisión.

**4.1 Un proceso planificado y con responsable.** P3 escribió en la wiki un plan breve del proceso, con pasos, orden y criterio de salida: una línea base de requisitos aprobada (**GP 2.2**). Se asignó a sí mismo la responsabilidad y la autoridad para ejecutarlo (**GP 2.4**), y dejó claro que todo lo producido viviría en la wiki y en issues con historial, bajo control de versiones (**GP 2.6**). Para cumplir el propósito de **definir los requisitos de un sistema que dé a los usuarios las capacidades que necesitan en un entorno definido** (ISO 6.4.2.1), preparó la tarea: identificó a los interesados (actividad a) de 6.4.2.3, resultado a)) y definió cómo los involucraría, con el docente como cliente hipotético, en una revisión al inicio y otra al cierre de cada incremento (**GP 2.7**).

**4.2 Entender las necesidades.** Con los actores definidos, el equipo recogió las necesidades del negocio y de los interesados a partir del enunciado y de las extensiones de modo sin conexión y auditoría (**RD SP 1.1**, actividad b) "Define stakeholder needs"). Por ejemplo, de la necesidad del operador de campo de seguir trabajando sin señal salió el modo offline. También se elaboró el concepto de operación en campo, sin definir el retiro del sistema, que está fuera de alcance (actividad c) de 6.4.2.3, aplicada parcialmente). Con esas entradas se cumplió **RD SG 1**: necesidades, restricciones e interfaces recogidas y traducidas a requisitos del cliente.

**4.3 Convertir necesidades en requisitos medibles.** P3 transformó cada necesidad en un requisito: los funcionales como historias de usuario con criterios de aceptación, y los de calidad con característica, enunciado y umbral (**RD SP 1.2**, actividad d) y resultado d) de ISO). Aquí está el centro del proceso: no bastaba con escribir "el mapa debe cargar rápido"; la definición de funcionalidad y atributos de calidad (**RD SP 3.2**) obligó a fijar "menos de 2 s en el 95 % de las consultas", "10 000 usuarios simultáneos" y "SUS mayor o igual a 75" (resultado e), medidas críticas de desempeño). Cada requisito quedó enlazado a su necesidad en el campo "Origen / Trazabilidad" (resultado g) y **REQM SP 1.4**).

**4.4 Analizar y validar.** Un revisor distinto del autor leyó cada requisito para comprobar que fuera necesario y suficiente (**RD SP 3.3**, actividad e) "Analyze stakeholder requirements"). Detectaron que el enunciado no precisa la vigencia de las capas ni los umbrales de actividad inusual, así que decidieron tratarlos como parámetros configurables y acordar su valor con el docente (**REQM SP 1.1**, que busca un entendimiento común del significado de los requisitos), con lo que se mitiga `[RSG-07]`. Después presentaron la propuesta al docente para validar que el producto se comportaría como se espera en el entorno de campo, con escenarios porque no hay usuarios reales (**RD SP 3.5**, aplicado parcialmente), y obtuvieron la aprobación de la línea base (**REQM SP 1.2**, resultado f) de ISO, parcial).

**4.5 Mantener la línea base.** Al cerrar cada incremento, el equipo revisa si hay requisitos nuevos o cambios. Cada cambio se registra en el issue afectado (**REQM SP 1.3**) y se evalúa contra el cronograma y las reservas del Paso 6, para que el plan y los productos sigan alineados con los requisitos (**REQM SP 1.5**, **REQM SG 1**, actividad f) "Manage the stakeholder needs and requirements definition"). Antes de dar por cerrada la línea base inicial, P3 presentó al docente el estado, las decisiones y las preguntas abiertas (**GP 2.10**).

**4.6 Resultado y medición.** Se espera 100 % de requisitos con origen trazado, 100 % de los RNF con umbral numérico y un registro del número de cambios por incremento. Si un RNF llega a la calificación sin método de verificación, el proceso se considera fallido y se corrige en el siguiente incremento.