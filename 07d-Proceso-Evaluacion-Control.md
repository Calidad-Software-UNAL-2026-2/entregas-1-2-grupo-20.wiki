# Paso 7d — Proceso: Evaluación y control del proyecto

## 1. Identificación del proceso

- **Nombre del proceso:** Evaluación y control del proyecto (ISO/IEC/IEEE 12207:2017, 6.3.2; CMMI: Project Monitoring and Control)
- **Líder del ejercicio:** Jeison Steven Montilla Diaz (P4)
- **Relacionado con (de la tabla de selección de 07a):** Ruta crítica y Riesgos
- **Justificación de la selección:** La ruta crítica reúne 14 de las 18 actividades del cronograma y su colchón es de solo 13,8 días (85,4 % de probabilidad de cumplir el plazo de 390 días): una desviación no detectada a tiempo llega a la entrega final. Es además el proceso que activa las contingencias de `[RSG-08]` (cuello de botella del Incremento 3) y `[RSG-01]` (interfaces con sistemas de defensa).

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **6.3.2.1 Purpose:** *"The purpose of the Project Assessment and Control process is to assess if the plans are aligned and feasible; determine the status of the project, technical and process performance; and direct execution to help ensure that the performance is according to plans and schedules, within projected budgets, to satisfy technical objectives."* | **Se aplica** | Se aplica sobre el cronograma, esfuerzo y presupuesto del Paso 6. |
| **6.3.2.2 Outcomes:** *"1. Performance measures or assessment results are available. 2. Adequacy of roles, responsibilities, accountabilities, and authorities is assessed. 3. Adequacy of resources is assessed. 4. Technical progress reviews are performed. 5. Deviations in project performance from plans are investigated and analyzed. 6. Affected stakeholders are informed of project status. 7. Corrective action is defined and directed, when project achievement is not meeting targets. 8. Project replanning is initiated, as necessary. 9. Project action to progress (or not) from one scheduled milestone or event to the next is authorized. 10. Project objectives are achieved."* | **Se aplica** | Se priorizan las mediciones de desempeño, el análisis de desviaciones, las acciones correctivas y la autorización de avance por hito. |
| **Actividad a) Plan for project assessment and control:** *"1. Define the project assessment and control strategy."* | **Se aplica** | Se establece la estrategia de control: reunión semanal de seguimiento de 30 min y revisión formal al cierre de cada Milestone. |
| **Actividad b) Assess the project:** *"1. Assess alignment of project objectives and plans with the project context. 2. Assess management and technical plans against objectives to determine adequacy and feasibility. 3. Assess project and technical status against appropriate plans to determine actual and projected cost, schedule, and performance variances. 4. Assess the adequacy of roles, responsibilities, accountabilities, and authorities. 5. Assess the adequacy and availability of resources. 6. Assess progress using measured achievement and milestone completion. 7. Conduct required management and technical reviews, audits and inspections. 8. Monitor critical processes and new technologies. 9. Analyze measurement results and make recommendations. 10. Record and provide status and findings from assessment tasks. 11. Monitor process execution within the project."* | **Se aplica** | Se compara semanalmente el avance real contra el inicio y fin más tempranos en el Roadmap de GitHub, calculando el SPI y CPI. |
| **Actividad c) Control the project:** *"1. Initiate necessary actions needed to address identified issues. 2. Authorize the project to proceed toward the next milestone or event, if justified."* | **Se aplica** | Se definen umbrales automáticos para abrir Issues de Acción Correctiva y se evalúa la continuidad al cerrar cada incremento. |

---

## 3. Caracterización según CMMI

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **Project Monitoring and Control (PMC):** *"The purpose of Project Monitoring and Control (PMC) is to provide an understanding of the project's progress so that appropriate corrective actions can be taken when the project's performance deviates significantly from the plan."* | **Aplica** | Núcleo del proceso de control. |
| **SG 1:** *"Actual performance and progress of the project are monitored against the project plan."* | **Aplica** | Base para el monitoreo semanal. |
| **SP 1.1:** *"Monitor the actual values of the project planning parameters against the project plan."* | **Aplica** | Fechas, esfuerzo y costo reales frente a PERT y a la curva S. |
| **SP 1.2:** *"Monitor commitments against those identified in the project plan."* | **Aplica** | Hitos acordados con el docente. |
| **SP 1.3:** *"Monitor risks against those identified in the project plan."* | **Aplica** | Revisión del registro de riesgos en la misma reunión. |
| **SP 1.4:** *"Monitor the management of project data against the project plan."* | **Aplica parcialmente** | Control de datos en Wiki, Issues y hojas de cálculo. |
| **SP 1.5:** *"Monitor stakeholder involvement against the project plan."* | **Aplica parcialmente** | Participación del docente en las revisiones de hito. |
| **SP 1.6:** *"Periodically review the project's progress, performance, and issues."* | **Aplica** | Reunión semanal de sincronización. |
| **SP 1.7:** *"Review the accomplishments and results of the project at selected project milestones."* | **Aplica** | Revisión al cerrar cada Milestone. |
| **SG 2:** *"Corrective actions are managed to closure when the project's performance or results deviate significantly from the plan."* | **Aplica** | Gestión de desviaciones. |
| **SP 2.1:** *"Collect and analyze the issues and determine the corrective actions necessary to address the issues."* | **Aplica** | Análisis causa-raíz de retrasos. |
| **SP 2.2:** *"Take corrective action on identified issues."* | **Aplica** | Asignación directa de tareas de corrección. |
| **SP 2.3:** *"Manage corrective actions to closure."* | **Aplica** | Issues de acción correctiva rastreados hasta su cierre formal. |
| **GG 2:** *"The process is institutionalized as a managed process."* | **Aplica** | Institucionalización del proceso. |
| **GP 2.2:** *"Establish and maintain the plan for performing the process."* | **Aplica** | Calendario y reglas de decisión de control. |
| **GP 2.4:** *"Assign responsibility and authority for performing the process, developing the work products, and providing the services of the process."* | **Aplica** | P4 lidera la ejecución. |
| **GP 2.6:** *"Place designated work products of the process under appropriate levels of control."* | **Aplica** | Informes de estado y líneas base versionados. |
| **GP 2.8:** *"Monitor and control the process against the plan for performing the process and take appropriate corrective action."* | **Aplica** | Verificación del cumplimiento de las reuniones de control. |
| **GP 2.10:** *"Review the activities, status, and results of the process with higher level management and resolve issues."* | **Aplica** | El docente actúa como alta gerencia en las revisiones de hito. |
| **GP 2.1, 2.3, 2.5, 2.7, 2.9 y GG 3** | **No aplican** | Aspectos organizacionales o de nivel de madurez superior. |

---

## 4. Narrativa de implementación consolidada

> **Caso ilustrativo.** El equipo de GeoDefense ya tiene la línea base del Paso 6: 18 actividades, una ruta crítica de 376,2 días hábiles frente a un plazo de 390, y el presupuesto con sus reservas. P4 lidera este proceso. Entre paréntesis se indica la cláusula que respalda cada decisión.

**4.1 Planificar el control.** Para cumplir el propósito de saber dónde está el proyecto y dirigir la ejecución para que cumpla plazos y presupuesto (ISO 6.3.2.1), P4 escribió primero un plan breve de control: una reunión semanal de 30 minutos, una revisión formal al cerrar cada Milestone y reglas de decisión explícitas (actividad a) "Plan for project assessment and control", **GP 2.2**). Se asignó como responsable del proceso (**GP 2.4**) y dejó los informes de estado y las líneas base versionados en la wiki y el repositorio (**GP 2.6**).

**4.2 Evaluar el avance.** Cada semana, P4 abre la vista Roadmap del Project y revisa las actividades con el label `ruta-critica`. Compara la fecha real con el inicio y fin más tempranos (**PMC SP 1.1**, actividad b) "Assess the project"). Por ejemplo, si ACT-07, la construcción del Incremento 1, lleva diez días de atraso, sabe que el atraso se traslada a toda la cadena porque no tiene holgura. También actualiza en la hoja el esfuerzo y costo real para calcular SPI y CPI. En la misma reunión se revisan los hitos comprometidos (**SP 1.2**), el registro de riesgos (**SP 1.3**, por ejemplo `[RSG-08]`), el uso de datos del proyecto (**SP 1.4**, parcial) y la participación del docente (**SP 1.5**, parcial), todo como revisión periódica del progreso y los problemas (**SP 1.6**, **SG 1**).

**4.3 Controlar y corregir.** Las reglas de decisión del equipo son: si una actividad crítica se atrasa más del 10 % de su duración esperada, o una actividad no crítica consume más de la mitad de su holgura, se abre un issue de acción correctiva con responsable y fecha. Se analiza el problema y se decide la acción (**SP 2.1**, actividad c) "Control the project"), se ejecuta (**SP 2.2**) y se sigue hasta cerrarla (**SP 2.3**, **SG 2**). Si el SPI baja de 0,9 dos semanas seguidas, se activa el plan de contingencia de `[RSG-08]`: dividir el Incremento 3 en dos iteraciones internas y reforzar con P1 y P2. La reserva de contingencia la usa el gerente de proyecto con registro del motivo; la de gestión necesita aprobación del docente.

**4.4 Revisar en cada hito.** Al terminar un incremento, el equipo presenta al docente los logros frente a lo planificado (**PMC SP 1.7**) y le pide la decisión de continuar. P4 revisa además que las propias reuniones se estén haciendo y que no haya acciones abiertas más de dos semanas, tomando medidas si no (**GP 2.8**), y presenta el estado del proceso al docente, que actúa como alta gerencia (**GP 2.10**).

**4.5 Resultado y medición.** Se espera SPI y CPI mayores o iguales a 0,9 por Milestone, ninguna acción correctiva abierta más de dos semanas y cada incremento terminado dentro de su ventana de meses de la `04c`. Como el colchón es de 13,8 días, la regla es simple: se prefiere corregir pronto y poco, no tarde y mucho.
