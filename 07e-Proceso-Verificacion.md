# Paso 7e — Proceso: Verificación

## 1. Identificación del proceso

- **Nombre del proceso:** Verificación (ISO/IEC/IEEE 12207:2017, 6.4.9; CMMI: Verification)
- **Líder del ejercicio:** Juan Sebastian Perez Coronado (P5)
- **Relacionado con (de la tabla de selección de 07a):** Calidad y Riesgos
- **Justificación de la selección:** Es el proceso que aporta la evidencia de los requisitos de mayor riesgo técnico: rendimiento, concurrencia, sincronización y trazabilidad. Si se hace tarde, los defectos aparecen en la calificación (EDT 1.7), cuando corregirlos es más costoso: `[RSG-02]` (tiempo de carga con alta concurrencia), `[RSG-03]` (conflictos de sincronización) y `[RSG-04]` (trazabilidad de auditoría sin conexión) solo se descubren probando.

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **6.4.9.1 Purpose:** *"The purpose of the Verification process is to provide objective evidence that a system or system element fulfills its specified requirements and characteristics."* | **Se aplica** | Evidencia objetiva de que los RF y RNF se cumplen en cada incremento y en la calificación final. |
| **6.4.9.2 Outcomes:** *"a) Constraints of verification that influence the requirements, architecture, or design are identified. b) Any enabling systems or services needed for verification are available. c) The system or system element is verified. d) Data providing information for corrective actions is reported. e) Objective evidence that the realized system fulfills the requirements, architecture and design is provided. f) Verification results and anomalies are identified. g) Traceability of the verified system elements is established."* | **Se aplica** | Se identifican restricciones al diseñar la arquitectura base (EDT 1.2.2), se dispone del entorno de pruebas (EDT 1.2.3), se verifican los incrementos y la calificación (EDT 1.7), se reportan defectos como issues, se archivan informes como evidencia y se mantiene trazabilidad prueba-requisito. |
| **Actividad a) Prepare for verification:** *"1. Define the verification strategy, which includes the following: i) Identify the verification scope, including the software system, element, or artifact, the properties to be verified, and the expected results. ii) Identify the constraints that potentially limit the feasibility of verification actions. iii) Identify verification priorities. 2. Identify constraints from the verification strategy to be incorporated in the system/software requirements, architecture, or design. 3. Define the purpose, conditions and conformance criteria for each verification action. 4. Select appropriate verification methods or techniques and associated criteria for verification actions, such as inspection, analysis, demonstration, or testing. 5. Identify and plan for the necessary enabling systems or services needed to support verification. 6. Obtain or acquire access to the enabling systems or services to be used to support verification."* | **Se aplica con ajuste** | Se elabora la matriz de verificación por RF/RNF (métodos: inspección, demostración y prueba dinámica), las prioridades sobre riesgos altos (`[RSG-02]`, `[RSG-03]`, `[RSG-04]`) y el entorno de pruebas (EDT 1.2.3). Se adapta el alcance de cobertura: se prioriza por riesgo y RNF críticos en lugar de exigir 100 % de cobertura de código. |
| **Actividad b) Perform verification:** *"1. Define the verification procedures, each supporting one or a set of verification actions. 2. Perform the verification procedures."* | **Se aplica** | Se definen procedimientos reproducibles (incluyendo scripts de carga y sincronización offline) y se ejecutan en el entorno controlado al cierre de cada incremento y en calificación. |
| **Actividad c) Manage results of verification:** *"1. Review verification results and anomalies encountered and identify follow-up actions. 2. Record incidents and problems during verification and track their resolution. 3. Obtain stakeholder agreement that the software system or element meets the specified requirements. 4. Maintain traceability of the verified software system elements. 5. Provide key artifacts and information items that have been selected for baselines."* | **Se aplica con ajuste** | Se analizan anomalías, se registran defectos como issues hasta su re-verificación, se mantiene trazabilidad bidireccional y se versionan los informes. Se adapta el rigor: sin verificación independiente externa por ser un equipo de cinco integrantes; la revisión cruzada la hace otro integrante distinto al autor. |

---

## 3. Caracterización según CMMI

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **Verification (VER):** *"The purpose of Verification (VER) is to ensure that selected work products meet their specified requirements."* | **Aplica** | Núcleo de este proceso. |
| **SG 1:** *"Preparation for verification is conducted."* | **Aplica** | Planificación temprana de qué se verifica, cómo y en qué entorno. |
| **SP 1.1:** *"Select the work products to be verified and the verification methods that will be used for each."* | **Aplica** | Matriz de verificación por requisito no funcional. |
| **SP 1.2:** *"Establish and maintain the environment needed to support verification."* | **Aplica** | Entorno de pruebas (EDT 1.2.3). |
| **SP 1.3:** *"Establish and maintain verification procedures and criteria for the selected work products."* | **Aplica** | Los umbrales numéricos de cada RNF definen los criterios de aceptación. |
| **SG 2:** *"Peer reviews are performed on selected work products."* | **Aplica con ajuste** | Revisión cruzada obligatoria entre integrantes. |
| **SP 2.1:** *"Prepare for peer reviews of selected work products."* | **Aplica** | Toda solicitud de integración (*pull request*) la revisa otro integrante. |
| **SP 2.2:** *"Conduct peer reviews of selected work products and identify issues resulting from these reviews."* | **Aplica** | Hallazgos registrados en el PR o como issues antes de integrar. |
| **SP 2.3:** *"Analyze data about the preparation, conduct, and results of the peer reviews."* | **Aplica parcialmente** | Se analizan los hallazgos al cierre de cada incremento. |
| **SG 3:** *"Selected work products are verified against their specified requirements."* | **Aplica** | Ejecución sistemática por incremento y en calificación. |
| **SP 3.1:** *"Perform verification on the selected work products."* | **Aplica** | Ejecución de pruebas funcionales, de carga, seguridad y sincronización. |
| **SP 3.2:** *"Record the results of verification activities."* | **Aplica** | Registro de resultados, evidencias y defectos en issues e informes. |
| **GG 2:** *"The process is institutionalized as a managed process."* | **Aplica** | Institucionalización del proceso. |
| **GP 2.2:** *"Establish and maintain the plan for performing the process."* | **Aplica** | Plan de verificación. |
| **GP 2.3:** *"Provide adequate resources for performing the process, developing the work products, and providing the services of the process."* | **Aplica** | Entorno y herramientas de prueba. |
| **GP 2.4:** *"Assign responsibility and authority for performing the process, developing the work products, and providing the services of the process."* | **Aplica** | P5 lidera. |
| **GP 2.6:** *"Place designated work products of the process under appropriate levels of control."* | **Aplica** | Informes y evidencias versionados. |
| **GP 2.9:** *"Objectively evaluate adherence of the process and selected work products against the process description, standards, and procedures, and address noncompliance."* | **Aplica** | Revisión de que se sigue el plan de verificación antes de cerrar cada incremento. |
| **GP 2.1, 2.5, 2.7, 2.8, 2.10 y GG 3** | **No aplican** | Aspectos organizacionales, ya cubiertos por el proceso de evaluación y control, o de nivel de madurez superior. |

---

## 4. Narrativa de implementación consolidada

> **Caso ilustrativo.** El equipo de GeoDefense tiene sus requisitos no funcionales con umbral. P5 lidera la verificación. Entre paréntesis se indica la cláusula que respalda cada decisión.

**4.1 Preparar la verificación.** Para cumplir el propósito de dar **evidencia objetiva** de que el sistema cumple sus requisitos (ISO 6.4.9.1), P5 escribió un plan breve del proceso (**GP 2.2**), se hizo responsable (**GP 2.4**) y pidió los recursos: el entorno de pruebas de la EDT 1.2.3 y herramientas de carga, seguridad y accesibilidad (**GP 2.3**, **VER SP 1.2**, resultado b) de ISO). Con la arquitectura base identificó las restricciones de verificación que condicionan el diseño: por ejemplo, para poder probar la sincronización hacía falta que la bitácora de eventos registrara las marcas de tiempo (resultado a), actividad a) "Prepare for verification").

**4.2 Elegir qué verificar y cómo.** P5 armó una matriz de verificación: para cada requisito no funcional, el producto de trabajo, el método y el criterio (**VER SG 1**, **SP 1.1**, **SP 1.3**). Por ejemplo, el tiempo de carga menor a 2 s en el 95 % de las consultas se verifica con una prueba de carga con capas pesadas, desde el cierre del Incremento 1; la sincronización sin pérdida, con desconexiones y reconexiones intermitentes con paquetes de hasta 50 MB; la trazabilidad, intentando alterar un registro y comprobando que el encadenamiento lo detecta. Se priorizaron los que cubren `[RSG-02]`, `[RSG-03]` y `[RSG-04]`.

**4.3 Revisión por pares.** Ningún cambio entra a la rama principal sin la revisión de otro integrante (**SP 2.1** y **SP 2.2**, **SG 2**). Los comentarios quedan en la solicitud de integración y al cerrar cada incremento P5 revisa cuántos defectos se encontraron por revisión y cuántos por prueba, para ajustar la práctica (**SP 2.3**, parcial).

**4.4 Verificar y registrar.** En el paquete de integración de cada incremento se ejecutan las pruebas planificadas (**SG 3**, **SP 3.1**, actividad b) "Perform verification", resultado c)). Los defectos se registran como issues enlazados al requisito que incumplen y se cierran solo con una nueva verificación (**SP 3.2**, resultados d) y f), actividad c) "Manage results of verification"). Las evidencias (informes) demuestran que el sistema cumple los requisitos, la arquitectura y el diseño (resultado e)), y cada prueba cita el requisito que verifica, de modo que se puede trazar qué se verificó (resultado g)).

**4.5 Control de calidad del propio proceso.** P5 guarda planes, matrices e informes en la wiki y el repositorio con control de versiones (**GP 2.6**) y, al cierre de cada incremento, evalúa si se siguió el plan de verificación y trata las desviaciones (**GP 2.9**), como pruebas omitidas o requisitos sin método asignado.

**4.6 Resultado y medición.** Se espera 100 % de RNF con método de verificación asignado, ningún defecto crítico en la calificación que debió detectarse antes y 100 % de los cambios revisados por pares. Un incremento no se cierra si un RNF aplicable incumple su umbral, porque la evidencia es el criterio de cierre del modelo de ciclo de vida (`04c`).