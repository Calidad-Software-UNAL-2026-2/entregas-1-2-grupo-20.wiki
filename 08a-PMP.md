## Plan de Gestión del Proyecto — GeoDefense

> **Estructura.** Este PMP sigue las secciones del plan de gestión de proyecto de ISO/IEC/IEEE 16326:2009: 1 Visión general, 2 Referencias, 3 Definiciones, 4 Organización del proyecto, 5 Planes de procesos de gestión, 6 Planes de procesos técnicos, 7 Planes de procesos de apoyo y 8 Planes adicionales, más la declaración de brechas. Cada sección se redacta con una síntesis propia de los Pasos 1 a 7; los enlaces son solo referencia al detalle.

## 1. Visión general del proyecto

### 1.1 Resumen del proyecto
**Propósito y alcance.** GeoDefense es una plataforma de mapas interactivos que centraliza información geoespacial para los cuerpos de defensa: permite visualizar mapas y capas en tiempo real, planificar operaciones, recibir alertas, comunicarse entre unidades y analizar patrones. Se desarrolla en 18 meses por un equipo de cinco integrantes: Tomás Cardona Espejo (P1), Juan Camilo Bastidas Alvarez (P2), Angel Sebastian Cuaran Cruz (P3), Jeison Steven Montilla Diaz (P4) y Juan Sebastian Perez Coronado (P5). El alcance incluye 9 módulos con 37 requisitos funcionales y 12 requisitos no funcionales, dos extensiones decididas por el equipo (**[EXT-A]** modo sin conexión con sincronización y **[EXT-B]** auditoría y trazabilidad) y la capacitación y el despliegue en producción; queda fuera la operación y el mantenimiento posteriores, el hardware de campo, la producción de cartografía y el análisis predictivo. Detalle: [[04b-Declaracion-Alcance]].

**Objetivos.** Centralizar la información geoespacial; acelerar las decisiones (carga menor a 2 s y alertas oportunas); apoyar la planificación y el monitoreo; coordinar unidades; proteger la información sensible; operar sin conexión; integrar con estándares abiertos y escalar a 10 000 usuarios simultáneos; entregar una solución lista para campo en 18 meses.

**Supuestos y restricciones.** El docente actúa como cliente hipotético y no hay usuarios reales; se trabaja con datos sintéticos; los datos sensibles se alojan en una nube controlada dentro del país; el presupuesto no lo define el enunciado y se estima en el Paso 6. Restricciones de tiempo (18 meses), tecnología (GIS, nube, servicios web, accesibilidad), seguridad (segundo factor y cifrado) y gestión (equipo de cinco coordinado en GitHub).

**Entregables.** PMP y contrato; línea base de requisitos; arquitectura base; cuatro incrementos de software; informes de prueba y calificación; manuales; sistema desplegado y acta de aceptación.

**Resumen de cronograma y presupuesto.** Siete hitos (Milestones) y 18 actividades; ruta crítica de 376,2 días hábiles (75,2 semanas) dentro de un plazo contractual de 390 días, con colchón de 13,8 días y 85,4 % de probabilidad de cumplir. Esfuerzo total de 1 798 personas-día; presupuesto total de COP 1 653,4 millones, de los cuales 1 581,5 son la línea base de costos. Detalle: [[06a-Intro-Estimacion]] y [[06b-Presupuesto-Curva-S]].

### 1.2 Evolución del plan
El PMP se revisa al cerrar cada incremento y cada vez que un cambio aprobado afecta alcance, cronograma o presupuesto. Los cambios a requisitos quedan registrados en el issue afectado, los de plan en el historial de esta página, y la versión vigente es la última de la wiki. La línea base se etiqueta en el repositorio al cierre de cada incremento.

## 2. Documentos de referencia
ISO/IEC/IEEE 12207:2017 (procesos del ciclo de vida); ISO/IEC/IEEE 16326:2009 (gestión de proyectos); CMMI-DEV v1.3; BABOK v3; el enunciado de GeoDefense; las páginas de la wiki `01` a `07`; los issues de requisitos, riesgos y actividades; y la hoja de cálculo `Estimacion-GeoDefense.xlsx`.

## 3. Definiciones y acrónimos
**EDT:** estructura de desglose del trabajo. **RF / RNF:** requisito funcional / no funcional. **PERT:** técnica de estimación de tres valores. **SPI / CPI:** índices de desempeño del cronograma y del costo. **FPA:** análisis de puntos de función. **SUS:** escala de usabilidad. **OGC:** estándares geoespaciales abiertos. **TOTP:** contraseña de un solo uso basada en tiempo. **GNSS:** posicionamiento satelital. **[EXT-A], [EXT-B]:** extensiones del equipo.

## 4. Organización del proyecto

### 4.1 Interfaces externas
El **docente** actúa como cliente hipotético y como alta gerencia: revisa cada incremento y aprueba cambios y la reserva de gestión. Los **proveedores externos** son cartografía e imágenes, posicionamiento (GPS), notificaciones, proveedor de identidad y segundo factor, nube con centros de datos en el país y los sistemas de defensa existentes con los que se integra (detalle en [[02e-Requisitos-Interfaz]]). Sus protocolos concretos están pendientes de definir con el cliente, lo que origina el riesgo `[RSG-01]`.

### 4.2 Estructura interna
Equipo plano de cinco integrantes sin jerarquía formal, coordinado por un gerente de proyecto (Juan Camilo Bastidas Alvarez, P2) que mantiene el plan y la línea base. Las decisiones técnicas las toma el equipo con base en las decisiones registradas, y las de alcance, cronograma y presupuesto pasan por el control de cambios.

### 4.3 Roles y responsabilidades
| Integrante | Rol en el proyecto | Responsabilidades principales | Ejercicio de tailoring que lidera |
|---|---|---|---|
| P1 — Tomás Cardona Espejo | Arquitecto y seguridad | Arquitectura base, autenticación y auditoría, trazabilidad inmutable | Gestión de riesgos (Paso 5) |
| P2 — Juan Camilo Bastidas Alvarez | Gerente de proyecto | Plan, contrato, cronograma, presupuesto, rendimiento y usabilidad | Estimación, cronograma y presupuesto (Paso 6) |
| P3 — Angel Sebastian Cuaran Cruz | Integraciones y entornos | Interfaces con sistemas externos, entornos de trabajo, línea base de requisitos | Definición de requisitos (Paso 7c) |
| P4 — Jeison Steven Montilla Diaz | Alertas, datos y control | Alertas y comunicación, parámetros operativos, seguimiento semanal del cronograma | Evaluación y control (Paso 7d) |
| P5 — Juan Sebastian Perez Coronado | Modo sin conexión y calidad | Motor de sincronización, plan de verificación, calificación | Verificación (Paso 7e) |

Los responsables de cada actividad están en los issues `[ACT-XX]` y los de cada riesgo en `[RSG-XX]`. Todo artefacto tiene revisión cruzada: ningún documento es de una sola persona.

## 5. Planes de los procesos de gestión

### 5.1 Plan de arranque
**Estimación.** El esfuerzo se estima con dos técnicas independientes. Con análisis de puntos de función se obtienen 279,7 puntos ajustados y 839,2 personas-día de construcción; con Planning Poker, 343 puntos de historia y 857,5 personas-día. Se adopta el promedio, 848 personas-día, y se suman 190 de requisitos y arquitectura, 330 de pruebas, calidad y seguridad, 220 de gestión y 210 de transición, para un total de 1 798 personas-día (cerca de 4,6 personas de tiempo completo). La estimación se revisa al cierre de cada incremento.

**Personal.** Cinco integrantes durante 78 semanas. Las habilidades clave son GIS y cartografía web, seguridad (segundo factor, cifrado), sincronización de datos y pruebas de carga; las brechas se cubren con la capacitación del plan 5.1.4.

**Adquisición de recursos.** Tras la firma del contrato se contratan la infraestructura en la nube dentro del país, las fuentes de cartografía e imágenes, la auditoría externa de seguridad y los dispositivos de prueba. Su costo está en el presupuesto. Los proveedores aprobados por el cliente se formalizan con acuerdos de nivel de servicio (mitigación de `[RSG-10]`).

**Capacitación del personal.** En la fase inicial se dedica tiempo a: estándares geoespaciales (OGC), autenticación de dos factores con TOTP, diseño de sincronización sin conexión y herramientas de prueba de carga y accesibilidad. Se presupuesta dentro de capacitación, viajes y piloto de campo.

### 5.2 Plan de trabajo
**Actividades de trabajo.** La EDT tiene 8 paquetes de nivel 2 y 18 de nivel 3 (gestión, requisitos y arquitectura, cuatro incrementos, calificación y transición). Cada paquete de nivel 3 es una actividad `[ACT-XX]` con estimación PERT. Detalle: [[04b-Declaracion-Alcance]].

**Cronograma.** Los 8 paquetes de nivel 2 se agrupan en 7 hitos. La fase inicial termina hacia el mes 3; el Incremento 1 hacia el 7; el 2 hacia el 10; el 3 hacia el 14; el 4 hacia el 16; y la calificación y la transición hacia el 18, siempre dentro de las ventanas del modelo de ciclo de vida. La ruta crítica reúne 14 de las 18 actividades. Inicio planificado: 31 de mayo de 2027; fin planificado: noviembre de 2028. Detalle: [[06a-Intro-Estimacion]] y la vista Roadmap del Project.

**Asignación de recursos.** Cada actividad tiene un responsable (P1 a P5) coherente con el rol de la sección 4.3 y con los responsables de los riesgos.

**Asignación de presupuesto.** Costo directo de COP 1 437,7 millones (mano de obra 1 168,7; nube 96,0; cartografía e imágenes 60,0; auditoría de seguridad 45,0; dispositivos de prueba 38,0; capacitación y piloto 30,0); reserva de contingencia de 143,8 (10 %), línea base de 1 581,5; reserva de gestión de 71,9 (5 %); total de 1 653,4. Distribuido mensualmente en la curva S. Detalle: [[06b-Presupuesto-Curva-S]].

### 5.3 Plan de control
**Control de requisitos.** Los requisitos son issues con trazabilidad hacia la necesidad que los origina. Los cambios se registran en el issue afectado, se evalúan contra cronograma y reservas y solo se incorporan al cierre de un incremento. Las definiciones que el enunciado deja abiertas se tratan como parámetros configurables. Detalle: [[07c-Proceso-Definicion-Requisitos]].

**Control del cronograma.** Cada semana se compara el avance real con las fechas más tempranas de las actividades críticas. Si una actividad crítica se atrasa más del 10 % de su duración esperada, o una no crítica consume más de la mitad de su holgura, se abre una acción correctiva con responsable y fecha. Detalle: [[07d-Proceso-Evaluacion-Control]].

**Control del presupuesto.** Se calcula el índice de desempeño del costo (CPI) por hito. La reserva de contingencia la usa el gerente con registro del motivo; la de gestión requiere aprobación del docente.

**Control de calidad.** Un incremento no se cierra si un requisito no funcional aplicable incumple su umbral. Los umbrales son: carga menor a 2 s en el 95 % de las consultas, 10 000 usuarios simultáneos, disponibilidad de 99,9 %, sincronización sin pérdida en menos de 60 s, segundo factor para el 100 % de los usuarios, trazabilidad completa y SUS mayor o igual a 75.

**Plan de informes.** Informe de estado semanal en la reunión del equipo; revisión formal con el docente al cierre de cada hito; actualización de la línea base del PMP al cierre de cada incremento.

**Recolección de métricas.** SPI y CPI por hito; tiempo de carga y concurrencia en las pruebas; disponibilidad medida en las pruebas de calificación; puntaje SUS; defectos encontrados por revisión y por prueba; número de cambios de requisitos por incremento.

### 5.4 Plan de gestión de riesgos
El registro tiene 10 riesgos con causa, efecto, responsable, probabilidad e impacto en matriz de 3×3, estrategia y plan de acción (`[RSG-01]` a `[RSG-10]`). El tailoring está en [[05a-Intro-Gestion-Riesgos]]. Los riesgos de exposición alta o crítica son: indefinición de interfaces con sistemas de defensa (`[RSG-01]`), degradación del tiempo de carga (`[RSG-02]`), conflictos de sincronización sin conexión (`[RSG-03]`), fallo del segundo factor sin conectividad (`[RSG-05]`), ambigüedad en definiciones operativas (`[RSG-07]`) y cuello de botella en el Incremento 3 (`[RSG-08]`). Se revisan cada semana en la reunión de seguimiento y al cierre de cada incremento. Los costos de los planes de mitigación se cargan a la reserva de contingencia.

### 5.5 Plan de cierre
Se ejecutan las pruebas de calificación del sistema completo; se despliega en producción; se entregan manuales y se capacita a los roles operativos; el docente firma el acta de aceptación. Se documentan las lecciones aprendidas, se liberan los recursos contratados y se entrega el repositorio y la documentación. La operación y el mantenimiento posteriores quedan fuera del alcance y, si se desean, se contratan aparte. Detalle: EDT 1.7 y 1.8 en [[04b-Declaracion-Alcance]].

## 6. Planes de los procesos técnicos

### 6.1 Modelo de proceso
Ciclo de vida incremental e iterativo con una fase inicial de requisitos y arquitectura, cuatro incrementos funcionales, pruebas de calificación y transición. Se eligió porque los requisitos son parcialmente inciertos, los umbrales de calidad exigen probarse pronto y la integración con sistemas externos es una fuente conocida de riesgo. Se descartaron cascada y modelo paralelo por las razones de [[04c-Modelo-Ciclo-Vida]]. Los procesos de la norma ISO/IEC/IEEE 12207 aplicables están en [[03a-Mapa-Procesos-Caracterizacion]].

### 6.2 Métodos, herramientas y técnicas
Estándares OGC (WMS, WMTS, WFS) y GeoJSON; teselas vectoriales y caché para el rendimiento; TOTP (RFC 6238) para el segundo factor sin conexión; bitácora de eventos y cola de reconciliación para la sincronización; almacenamiento de solo anexado con encadenamiento por hash para la auditoría; revisión por pares; pruebas de carga, seguridad y accesibilidad automatizadas; estimación con FPA, Planning Poker y PERT; GitHub (wiki, issues y Project) para la gestión.

### 6.3 Plan de infraestructura
Entornos de desarrollo, integración y pruebas (actividad `[ACT-06]`); nube con centros de datos dentro del país, con opción de despliegue en nube privada; repositorio y automatización de pruebas en GitHub; dispositivos móviles y tabletas de prueba. El hardware de campo del usuario final queda fuera del alcance.

### 6.4 Plan de aceptación del producto
El producto se acepta incremento por incremento. Un incremento es aceptable si sus requisitos funcionales cumplen sus criterios de aceptación y los requisitos no funcionales aplicables alcanzan su umbral, el docente lo revisó y la versión quedó etiquetada. La aceptación final ocurre tras las pruebas de calificación (EDT 1.7).

## 7. Planes de los procesos de apoyo

### 7.1 Gestión de la configuración
Un único repositorio con control de versiones, ramas por cambio y revisión previa a la integración. Cada incremento se etiqueta como línea base. La wiki conserva el historial de cada página y los issues, el de cada requisito, riesgo y actividad. Los cambios de requisitos pasan por el control de cambios de la sección 5.3.

### 7.2 Verificación y validación
Matriz de verificación por requisito no funcional, con método, herramienta, umbral y momento de prueba (carga desde el Incremento 1, sincronización y trazabilidad en el Incremento 3, calificación del sistema en 1.7). La validación de usabilidad y accesibilidad se hace con escenarios de campo y el cuestionario SUS. Detalle: [[07e-Proceso-Verificacion]].

### 7.3 Plan de documentación
La documentación del proyecto está en la wiki (índice en [[04b-Declaracion-Alcance]]); la de producto (manuales técnico y de usuario) se elabora en la actividad de capacitación y documentación (EDT 1.8.2).

### 7.4 Aseguramiento de la calidad
Se verifica que se siguen los procesos definidos y que los entregables cumplen sus criterios mediante lista de chequeo por entregable y revisión cruzada entre integrantes. Las no conformidades se registran como issues. Los procesos críticos y su caracterización están en las páginas `07c`, `07d` y `07e`.

### 7.5 Revisiones y auditorías
Revisión semanal del avance; revisión formal con el docente al cierre de cada hito; revisión cruzada de todo artefacto antes de consolidarlo; auditoría externa de seguridad antes de la calificación.

### 7.6 Resolución de problemas
Los problemas se registran como issues enlazados al requisito, riesgo o actividad afectada, con responsable y fecha. Las desviaciones críticas generan una acción correctiva que se sigue hasta su cierre.

### 7.7 Gestión de subcontratistas y proveedores
No hay subcontratistas de desarrollo. Los proveedores externos (nube, cartografía, notificaciones, identidad) se seleccionan con criterios de disponibilidad, soporte de estándares abiertos y ubicación de los datos, y se formalizan con acuerdos de nivel de servicio. La caché local de teselas mitiga la caída del proveedor de cartografía (`[RSG-10]`).

### 7.8 Mejora de procesos
Al cierre de cada incremento se hace una retrospectiva breve; las mejoras acordadas se aplican en el incremento siguiente y se registran en la wiki.

## 8. Planes adicionales
Capacidad y rendimiento: pruebas de carga con 10 000 usuarios y diseño con teselas vectoriales y caché. Seguridad de la información: segundo factor, cifrado en tránsito y en reposo, mínimo privilegio y auditoría inmutable. Transición y capacitación: despliegue y formación en 1.8.

## 9. Brechas y adaptaciones declaradas

Estas son las secciones de la norma que el proyecto cubre de forma parcial o adaptada, y por qué:

| Sección de la norma | Brecha o adaptación | Razón |
|---|---|---|
| 4.1 Interfaces externas | No hay cliente ni usuarios reales; los sistemas de defensa concretos no están definidos | Proyecto académico; riesgo `[RSG-01]` |
| 5.1 Plan de arranque (personal y capacitación) | Plan mínimo, sin perfiles formales ni costos detallados de formación | Equipo fijo de cinco estudiantes |
| 5.3 Control (presupuesto) | No hay datos reales de costo; el costo real se simula con valores planificados | La entrega es de planificación, no de ejecución |
| 5.4 Gestión de riesgos | Solo análisis cualitativo, sin simulación cuantitativa | La rúbrica lo permite |
| 5.5 Cierre | No se planifica la operación ni el mantenimiento posteriores | Fuera de alcance |
| 6.4 Aceptación | La validación con usuarios de campo se simula con escenarios y el cuestionario SUS | Sin usuarios reales |
| 7.4 y 7.5 Calidad y auditorías | La independencia del aseguramiento de la calidad se sustituye por revisión cruzada | Equipo de cinco, sin área independiente |
| 7.7 Proveedores | Sin proceso formal de selección ni licitación | Fuera del alcance de la entrega |
| 7.8 Mejora de procesos | Retrospectivas simples, sin programa de mejora continua | Nivel organizacional |
| CMMI | Se excluye el objetivo genérico GG 3 | Nivel organizacional |
| Valores económicos | Tarifa y costos directos son supuestos del equipo | El enunciado no los define |