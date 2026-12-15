## Historial de revisiones

| Versión | Fecha | Secciones que cambiaron | Por qué |
|---|---|---|---|
| **1.0** | 9 de diciembre de 2026 | Versión inicial completa (secciones 1 a 9) | Cierre de la Entrega 1: definición de línea base de alcance, requisitos, riesgos, cronograma PERT, presupuesto, tailoring de procesos críticos y contrato. |
| **2.0** | 14 de diciembre de 2026 | **1.2** Evolución del plan; **2** Documentos de referencia; **3** Definiciones y acrónimos; **5.2** Plan de trabajo; **5.3** Plan de control (cronograma, calidad y recolección de métricas); **6.4** Plan de aceptación del producto; **7.2** Verificación y validación; **7.4** Aseguramiento de la calidad; **7.5** Revisiones y auditorías; **7.8** Mejora de procesos; **8** Planes adicionales. | Actualización por cierre de la Entrega 2 (Plan de Calidad): incorporación del modelo de medición ISO/IEC 25010, 25022 y 25023 (`[CAR-01..03]`, `[MED-01..10]` y calidad en uso), KPI operativos bajo enfoque GQM para los tres procesos críticos, estandarización de acciones derivadas del ciclo PDCA sobre el Incremento 3 (descomposición de actividades críticas `> 25 días` en sub-issues quincenales y simulación multi-cliente en CI) y adopción formal de cuatro prácticas de mejora continua. |

---

## Plan de Gestión del Proyecto — GeoDefense

> **Estructura.** Este PMP sigue las secciones del plan de gestión de proyecto de ISO/IEC/IEEE 16326:2009: 1 Visión general, 2 Referencias, 3 Definiciones, 4 Organización del proyecto, 5 Planes de procesos de gestión, 6 Planes de procesos técnicos, 7 Planes de procesos de apoyo y 8 Planes adicionales, más la declaración de brechas. Cada sección se redacta con una síntesis propia de los Pasos 1 a 7 de la Entrega 1 y los Pasos 1 a 5 de la Entrega 2; los enlaces son solo referencia al detalle.

## 1. Visión general del proyecto

### 1.1 Resumen del proyecto
**Propósito y alcance.** GeoDefense es una plataforma de mapas interactivos que centraliza información geoespacial para los cuerpos de defensa: permite visualizar mapas y capas en tiempo real, planificar operaciones, recibir alertas, comunicarse entre unidades y analizar patrones. Se desarrolla en 18 meses por un equipo de cinco integrantes: Tomás Cardona Espejo (P1), Juan Camilo Bastidas Alvarez (P2), Angel Sebastian Cuaran Cruz (P3), Jeison Steven Montilla Diaz (P4) y Juan Sebastian Perez Coronado (P5). El alcance incluye 9 módulos con 37 requisitos funcionales y 12 requisitos no funcionales, dos extensiones decididas por el equipo (**[EXT-A]** modo sin conexión con sincronización y **[EXT-B]** auditoría y trazabilidad) y la capacitación y el despliegue en producción; queda fuera la operación y el mantenimiento posteriores, el hardware de campo, la producción de cartografía y el análisis predictivo. Detalle: [[04b-Declaracion-Alcance]].

**Objetivos.** Centralizar la información geoespacial; acelerar las decisiones (carga menor a 2 s y alertas oportunas); apoyar la planificación y el monitoreo; coordinar unidades; proteger la información sensible; operar sin conexión; integrar con estándares abiertos y escalar a 10 000 usuarios simultáneos; entregar una solución lista para campo en 18 meses.

**Supuestos y restricciones.** El docente actúa como cliente hipotético y no hay usuarios reales; se trabaja con datos sintéticos; los datos sensibles se alojan en una nube controlada dentro del país; el presupuesto no lo define el enunciado y se estima en el Paso 6. Restricciones de tiempo (18 meses), tecnología (GIS, nube, servicios web, accesibilidad), seguridad (segundo factor y cifrado) y gestión (equipo de cinco coordinado en GitHub).

**Entregables.** PMP y contrato; línea base de requisitos; arquitectura base; cuatro incrementos de software; plan de medición de calidad de producto y en uso; informes de prueba y calificación; manuales; sistema desplegado y acta de aceptación.

**Resumen de cronograma y presupuesto.** Siete hitos (Milestones) y 18 actividades; ruta crítica de 376,2 días hábiles (75,2 semanas) dentro de un plazo contractual de 390 días, con colchón de 13,8 días y 85,4 % de probabilidad de cumplir. Esfuerzo total de 1 798 personas-día; presupuesto total de COP 1 653,4 millones, de los cuales 1 581,5 son la línea base de costos. Detalle: [[06a-Intro-Estimacion]] y [[06b-Presupuesto-Curva-S]].

### 1.2 Evolución del plan
El PMP se revisa al cerrar cada incremento, cada vez que un cambio aprobado afecta alcance, cronograma o presupuesto, y como resultado de las estandarizaciones aprobadas en un ciclo formal de mejora PDCA ([[E2-04a-Ciclo-PDCA]]). Los cambios a requisitos quedan registrados en el issue afectado, los de plan en el historial de revisiones al inicio de esta página, y la versión vigente es la última de la wiki. La línea base se etiqueta en el repositorio al cierre de cada incremento.

## 2. Documentos de referencia
ISO/IEC/IEEE 12207:2017 (procesos del ciclo de vida); ISO/IEC/IEEE 16326:2009 (gestión de proyectos); ISO/IEC 25010:2011 (modelo de calidad de producto y en uso); ISO/IEC 25022:2016 (medición de calidad en uso); ISO/IEC 25023:2016 (medición de calidad de producto); CMMI-DEV v1.3; BABOK v3; el enunciado de GeoDefense; las páginas de la wiki `01` a `08` (Entrega 1) y `E2-01a` a `E2-05a` (Entrega 2); los issues de requisitos, riesgos, actividades, características y medidas de calidad (`[CAR-XX]`, `[MED-XX]`); y la hoja de cálculo `Estimacion-GeoDefense.xlsx`.

## 3. Definiciones y acrónimos
**EDT:** estructura de desglose del trabajo. **RF / RNF:** requisito funcional / no funcional. **PERT:** técnica de estimación de tres valores. **SPI / CPI:** índices de desempeño del cronograma y del costo. **FPA:** análisis de puntos de función. **SUS:** escala de usabilidad (*System Usability Scale*). **OGC:** estándares geoespaciales abiertos. **TOTP:** contraseña de un solo uso basada en tiempo. **GNSS:** posicionamiento satelital. **GQM:** enfoque *Goal-Question-Metric* para definición de medidas y KPI. **KPI:** indicador clave de desempeño de proceso. **PDCA:** ciclo *Plan-Do-Check-Act* de mejora formal. **DRE:** eficiencia de eliminación temprana de defectos (*Defect Removal Efficiency*). **MTBF:** tiempo medio entre fallos. **[EXT-A], [EXT-B]:** extensiones del equipo.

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

Los responsables de cada actividad están en los issues `[ACT-XX]` y los de cada riesgo en `[RSG-XX]`. Todo artefacto tiene revisión cruzada: ningún documento ni medida de calidad es de una sola persona.

## 5. Planes de los procesos de gestión

### 5.1 Plan de arranque
**Estimación.** El esfuerzo se estima con dos técnicas independientes. Con análisis de puntos de función se obtienen 279,7 puntos ajustados y 839,2 personas-día de construcción; con Planning Poker, 343 puntos de historia y 857,5 personas-día. Se adopta el promedio, 848 personas-día, y se suman 190 de requisitos y arquitectura, 330 de pruebas, calidad y seguridad, 220 de gestión y 210 de transición, para un total de 1 798 personas-día (cerca de 4,6 personas de tiempo completo). La estimación se revisa al cierre de cada incremento.

**Personal.** Cinco integrantes durante 78 semanas. Las habilidades clave son GIS y cartografía web, seguridad (segundo factor, cifrado), sincronización de datos y pruebas de carga; las brechas se cubren con la capacitación del plan 5.1.4.

**Adquisición de recursos.** Tras la firma del contrato se contratan la infraestructura en la nube dentro del país, las fuentes de cartografía e imágenes, la auditoría externa de seguridad y los dispositivos de prueba. Su costo está en el presupuesto. Los proveedores aprobados por el cliente se formalizan con acuerdos de nivel de servicio (mitigación de `[RSG-10]`).

**Capacitación del personal.** En la fase inicial se dedica tiempo a: estándares geoespaciales (OGC), autenticación de dos factores con TOTP, diseño de sincronización sin conexión y herramientas de prueba de carga y accesibilidad. Se presupuesta dentro de capacitación, viajes y piloto de campo.

### 5.2 Plan de trabajo
**Actividades de trabajo.** La EDT tiene 8 paquetes de nivel 2 y 18 de nivel 3 (gestión, requisitos y arquitectura, cuatro incrementos, calificación y transición). Cada paquete de nivel 3 es una actividad `[ACT-XX]` con estimación PERT. Como regla estandarizada tras el ciclo PDCA ([[E2-04a-Ciclo-PDCA]]), toda actividad de la ruta crítica con duración esperada superior a **25 días hábiles** (`[ACT-05]`, `[ACT-11]`, `[ACT-14]`) se descompone en sub-issues quincenales con criterios de terminado verificables antes de iniciar su ejecución. Detalle: [[04b-Declaracion-Alcance]].

**Cronograma.** Los 8 paquetes de nivel 2 se agrupan en 7 hitos. La fase inicial termina hacia el mes 3; el Incremento 1 hacia el 7; el 2 hacia el 10; el 3 hacia el 14; el 4 hacia el 16; y la calificación y la transición hacia el 18, siempre dentro de las ventanas del modelo de ciclo de vida. La ruta crítica reúne 14 de las 18 actividades. Inicio planificado: 31 de mayo de 2027; fin planificado: noviembre de 2028. Detalle: [[06a-Intro-Estimacion]] y la vista Roadmap del Project.

**Asignación de recursos.** Cada actividad tiene un responsable (P1 a P5) coherente con el rol de la sección 4.3 y con los responsables de los riesgos, con protocolo de reasignación preventiva de refuerzo entre integrantes cuando se active una alerta temprana en ruta crítica.

**Asignación de presupuesto.** Costo directo de COP 1 437,7 millones (mano de obra 1 168,7; nube 96,0; cartografía e imágenes 60,0; auditoría de seguridad 45,0; dispositivos de prueba 38,0; capacitación y piloto 30,0); reserva de contingencia de 143,8 (10 %), línea base de 1 581,5; reserva de gestión de 71,9 (5 %); total de 1 653,4. Distribuido mensualmente en la curva S. Detalle: [[06b-Presupuesto-Curva-S]].

### 5.3 Plan de control
**Control de requisitos.** Los requisitos son issues con trazabilidad hacia la necesidad que los origina. Los cambios se registran en el issue afectado, se evalúan contra cronograma y reservas y solo se incorporan al cierre de un incremento. Antes de iniciar cada incremento se audita que el 100 % de los requisitos aplicables tengan origen trazado, actividad asignada y parámetros operativos cerrados con el docente ([[E2-03b-KPI-Proceso-Definicion-Requisitos]] y [[E2-05a-Practicas-Mejora-Continua]]). Detalle: [[07c-Proceso-Definicion-Requisitos]].

**Control del cronograma.** Cada semana en sesión de 30 minutos liderada por P4 se compara el avance real con las fechas más tempranas de las actividades críticas, calculando el Valor Ganado (`EV`) semanal a partir de los sub-issues verificados en GitHub Issues. Si una actividad crítica se atrasa más del 10 % de su duración esperada, una no crítica consume más de la mitad de su holgura, o el `SPI` cae por debajo de `0,90` (alerta temprana preventiva desde `SPI < 0,92`), se abre una acción correctiva con responsable y plazo máximo de cierre de **7 días calendario** (`≤ 14 días` como umbral límite) y se activa el refuerzo técnico entre roles. Detalle: [[07d-Proceso-Evaluacion-Control]], [[E2‐03c‐KPI‐Evaluacion‐Control]] y [[E2-04a-Ciclo-PDCA]].

**Control del presupuesto.** Se calcula el índice de desempeño del costo (CPI) por hito. La reserva de contingencia la usa el gerente con registro del motivo en el issue de acción correctiva o riesgo correspondiente; la reserva de gestión requiere aprobación formal del docente.

**Control de calidad.** Un incremento no se cierra si un requisito no funcional aplicable o una medida prioritaria de calidad incumple su umbral. El plan de calidad integra tres niveles de medición bajo el enfoque GQM:
1. **Calidad de producto (ISO/IEC 25010 y 25023 — vista *Plan de Medición*):** tres características prioritarias (`[CAR-01]` Eficiencia de desempeño, `[CAR-02]` Fiabilidad y `[CAR-03]` Seguridad) evaluadas mediante diez medidas (`[MED-01]` a `[MED-10]`), incluyendo tanto los umbrales de RNF (`< 2 s` en 95 % de consultas, `10 000` usuarios concurrentes, disponibilidad `≥ 99,9 %`, sincronización `< 60 s` con `0` datos perdidos en paquetes `≤ 50 MB`, `100 %` 2FA, `100 %` cifrado y `100 %` retención inmutable de auditoría) como tres medidas derivadas de necesidades implícitas (`[MED-03]` uso medio de RAM móvil `≤ 70 %`, `[MED-06]` `MTBF ≥ 168 h` y `[MED-10]` `100 %` de firma digital para no repudio). Detalle: [[E2-01a-Seleccion-Caracteristicas]].
2. **Calidad en uso (ISO/IEC 25022):** evaluada en tres escenarios operativos (`ESC-01` operador en campo sin conexión, `ESC-02` comandante planificando en puesto de mando y `ESC-03` auditor verificando trazabilidad) sobre Efectividad (`Ef-1-G ≥ 0,95` de tareas completadas), Eficiencia (`Ey-1-G ≤ 90 s` por plan operativo) y Satisfacción (`SUs-1-G`, puntaje `SUS ≥ 75`). Detalle: [[E2-02a-Calidad-En-Uso]].
3. **Desempeño de procesos críticos (KPI):** seguimiento continuo de cobertura de requisitos verificables (`100 %`), trazabilidad bidireccional (`100 %`), volatilidad de requisitos (`≤ 5 %`), `SPI ≥ 1,00` (alerta `< 0,90`), tiempo medio de cierre de acciones correctivas (`≤ 7 días`), cumplimiento de puntos de control (`100 %`), cobertura de verificación de RNF (`100 %`), revisión por pares en *pull requests* (`100 %`) y eficiencia de contención temprana de defectos `DRE ≥ 90 %`. Detalle: [[E2-03b-KPI-Proceso-Definicion-Requisitos]], [[E2‐03c‐KPI‐Evaluacion‐Control]] y [[E2-03d-KPI-Verificacion]].

**Plan de informes.** Informe de estado semanal en la reunión del equipo; revisión formal con el docente al cierre de cada hito con reporte de KPI y medidas de calidad; actualización de la línea base del PMP al cierre de cada incremento y tras cada ciclo PDCA.

**Recolección de métricas.**
- *De proceso:* `SPI` y `CPI` semanales y por hito; tiempo de cierre de acciones correctivas; asistencia y actas de puntos de control; porcentaje de requisitos trazados y parametrizados; tasa de volatilidad por incremento; porcentaje de *pull requests* revisados por pares; cobertura de RNF con evidencia; y `DRE` por incremento.
- *De producto y calidad en uso:* tiempo medio y percentil 95 de carga cartográfica (`k6`/`JMeter`); usuarios concurrentes soportados; porcentaje de uso de RAM móvil; disponibilidad sintética (`Prometheus`); `MTBF` en pruebas de estabilidad; verificación criptográfica TLS/AES, 2FA TOTP, hash de auditoría y firma digital; tasa de completitud de sincronización offline; tasa de tareas completadas (`Ef-1-G`), tiempo de tarea (`Ey-1-G`) y puntaje `SUS` (`SUs-1-G`).

### 5.4 Plan de gestión de riesgos
El registro tiene 10 riesgos con causa, efecto, responsable, probabilidad e impacto en matriz de 3×3, estrategia y plan de acción (`[RSG-01]` a `[RSG-10]`). El tailoring está en [[05a-Intro-Gestion-Riesgos]]. Los riesgos de exposición alta o crítica son: indefinición de interfaces con sistemas de defensa (`[RSG-01]`), degradación del tiempo de carga (`[RSG-02]`), conflictos de sincronización sin conexión (`[RSG-03]`), fallo del segundo factor sin conectividad (`[RSG-05]`), ambigüedad en definiciones operativas (`[RSG-07]`) y cuello de botella en el Incremento 3 (`[RSG-08]`). Se revisan cada semana en la reunión de seguimiento y al cierre de cada incremento. Los costos de los planes de mitigación se cargan a la reserva de contingencia.

### 5.5 Plan de cierre
Se ejecutan las pruebas de calificación del sistema completo; se despliega en producción; se entregan manuales y se capacita a los roles operativos; el docente firma el acta de aceptación. Se documentan las lecciones aprendidas, se liberan los recursos contratados y se entrega el repositorio y la documentación. La operación y el mantenimiento posteriores quedan fuera del alcance y, si se desean, se contratan aparte. Detalle: EDT 1.7 y 1.8 en [[04b-Declaracion-Alcance]].

## 6. Planes de los procesos técnicos

### 6.1 Modelo de proceso
Ciclo de vida incremental e iterativo con una fase inicial de requisitos y arquitectura, cuatro incrementos funcionales, pruebas de calificación y transición. Se eligió porque los requisitos son parcialmente inciertos, los umbrales de calidad exigen probarse pronto y la integración con sistemas externos es una fuente conocida de riesgo. Se descartaron cascada y modelo paralelo por las razones de [[04c-Modelo-Ciclo-Vida]]. Los procesos de la norma ISO/IEC/IEEE 12207 aplicables están en [[03a-Mapa-Procesos-Caracterizacion]].

### 6.2 Métodos, herramientas y técnicas
Estándares OGC (WMS, WMTS, WFS) y GeoJSON; teselas vectoriales y caché para el rendimiento; TOTP (RFC 6238) para el segundo factor sin conexión; bitácora de eventos y cola de reconciliación desacoplada para la sincronización; almacenamiento de solo anexado con encadenamiento por hash SHA-256 y firma digital para auditoría y no repudio; revisión por pares con listas de chequeo; pruebas automatizadas en GitHub Actions (carga con `k6`/`JMeter`, simulación de 50 clientes offline concurrentes, inspección TLS/OWASP ZAP y accesibilidad); estimación con FPA, Planning Poker y PERT; GitHub (wiki, issues y Project) para la gestión y medición.

### 6.3 Plan de infraestructura
Entornos de desarrollo, integración y pruebas (actividad `[ACT-06]`); nube con centros de datos dentro del país, con opción de despliegue en nube privada; repositorio y automatización de pruebas en GitHub Actions; dispositivos móviles y tabletas de prueba. El hardware de campo del usuario final queda fuera del alcance.

### 6.4 Plan de aceptación del producto
El producto se acepta incremento por incremento. Un incremento es aceptable si sus requisitos funcionales cumplen sus criterios de aceptación, los requisitos no funcionales y medidas ISO/IEC 25023/25022 aplicables alcanzan su umbral sin defectos críticos abiertos, el docente lo revisó y la versión quedó etiquetada. La aceptación final ocurre tras las pruebas de calificación (EDT 1.7) y la validación operativa en `ESC-01` a `ESC-03`.

## 7. Planes de los procesos de apoyo

### 7.1 Gestión de la configuración
Un único repositorio con control de versiones, ramas por cambio y revisión previa a la integración. Cada incremento se etiqueta como línea base. La wiki conserva el historial de cada página y los issues, el de cada requisito, riesgo, actividad, característica y medida de calidad. Los cambios de requisitos pasan por el control de cambios de la sección 5.3.

### 7.2 Verificación y validación
Matriz de verificación por requisito no funcional y medida de calidad (`[MED-01]` a `[MED-10]`), con método, herramienta, umbral y momento de prueba (*Shift-Left Verification*: carga y seguridad desde el Incremento 1, simulación multi-cliente de 50 dispositivos offline y trazabilidad en el Incremento 3, calificación integral del sistema en EDT 1.7). La validación de calidad en uso (`Ef-1-G`, `Ey-1-G` y `SUs-1-G`) y accesibilidad (`WCAG 2.1 AA`) se ejecuta mediante pilotos estructurados con los escenarios `ESC-01` a `ESC-03` y el cuestionario SUS. Detalle: [[07e-Proceso-Verificacion]], [[E2-01a-Seleccion-Caracteristicas]] y [[E2-02a-Calidad-En-Uso]].

### 7.3 Plan de documentación
La documentación del proyecto está en la wiki (índice en [[04b-Declaracion-Alcance]] y secciones de Entrega 2 en `Home`); la de producto (manuales técnico y de usuario) se elabora en la actividad de capacitación y documentación (EDT 1.8.2).

### 7.4 Aseguramiento de la calidad
Se verifica que se siguen los procesos definidos y que los entregables cumplen sus criterios mediante lista de chequeo por entregable, puertas automáticas en GitHub Actions y revisión cruzada obligatoria entre integrantes. Las no conformidades se registran como issues. Los procesos críticos, su caracterización y sus KPI están en las páginas `07c`–`07e` y `E2-03b`–`E2-03d`.

### 7.5 Revisiones y auditorías
Revisión semanal del avance y ruta crítica; revisión cruzada de todo artefacto de wiki e issues antes de consolidarlo; revisión formal con el docente al cierre de cada hito; análisis de hallazgos de revisión por pares al cierre de cada incremento; auditoría externa de seguridad antes de la calificación.

### 7.6 Resolución de problemas
Los problemas se registran como issues enlazados al requisito, medida, riesgo o actividad afectada, con responsable y fecha. Las desviaciones críticas generan una acción correctiva que se sigue hasta su cierre en máximo 7 días calendario.

### 7.7 Gestión de subcontratistas y proveedores
No hay subcontratistas de desarrollo. Los proveedores externos (nube, cartografía, notificaciones, identidad) se seleccionan con criterios de disponibilidad, soporte de estándares abiertos y ubicación de los datos, y se formalizan con acuerdos de nivel de servicio. La caché local de teselas mitiga la caída del proveedor de cartografía (`[RSG-10]`).

### 7.8 Mejora de procesos
La mejora del proyecto opera en dos niveles complementarios:
- **Mejora continua cotidiana:** aplicación sistemática de cuatro prácticas habituales (revisión por pares con puerta automática en CI, sincronización semanal de ruta crítica con descomposición quincenal, refinamiento previo de parámetros y trazabilidad por incremento, y pruebas tempranas automatizadas *Shift-Left*), vinculadas directamente a los KPI de los tres procesos críticos ([[E2-05a-Practicas-Mejora-Continua]]).
- **Mejora formal dirigida por datos (PDCA):** cada vez que un KPI de proceso cruza su umbral de alerta, se ejecuta un ciclo *Plan-Do-Check-Act* documentado con análisis de causa raíz (Ishikawa y 5 Porqués) y estandarización de cambios en procesos y plantillas, como el ciclo aplicado sobre el Incremento 3 ([[E2-04a-Ciclo-PDCA]]).

## 8. Planes adicionales
**Capacidad y rendimiento:** pruebas tempranas y de calificación con `10 000` usuarios concurrentes, tiempos `< 2 s`, diseño con teselas vectoriales y caché distribuido, y control de consumo de RAM (`≤ 70 %`) en terminales móviles.
**Seguridad y no repudio:** segundo factor TOTP operativo sin red, cifrado en tránsito (`TLS 1.3`) y en reposo (`AES-256`), mínimo privilegio RBAC, auditoría inmutable de solo anexado con encadenamiento `SHA-256` y firma digital sobre órdenes tácticas y lotes sincronizados.
**Transición y capacitación:** despliegue en nube soberana y formación operativa en EDT 1.8.

## 9. Brechas y adaptaciones declaradas

Estas son las secciones de la norma que el proyecto cubre de forma parcial o adaptada, y por qué:

| Sección de la norma | Brecha o adaptación | Razón |
|---|---|---|
| 4.1 Interfaces externas | No hay cliente ni usuarios reales; los sistemas de defensa concretos no están definidos | Proyecto académico; riesgo `[RSG-01]` |
| 5.1 Plan de arranque (personal y capacitación) | Plan mínimo, sin perfiles formales ni costos detallados de formación | Equipo fijo de cinco estudiantes |
| 5.3 Control (presupuesto) | No hay datos reales de costo; el costo real se simula con valores planificados | La entrega es de planificación, no de ejecución |
| 5.4 Gestión de riesgos | Solo análisis cualitativo, sin simulación cuantitativa | La rúbrica lo permite |
| 5.5 Cierre | No se planifica la operación ni el mantenimiento posteriores | Fuera de alcance |
| 6.4 Aceptación | La validación con usuarios de campo (`ESC-01` a `ESC-03`) se simula con escenarios y el cuestionario SUS | Sin usuarios reales |
| 7.4 y 7.5 Calidad y auditorías | La independencia del aseguramiento de la calidad se sustituye por revisión cruzada | Equipo de cinco, sin área independiente |
| 7.7 Proveedores | Sin proceso formal de selección ni licitación | Fuera del alcance de la entrega |
| 7.8 Mejora de procesos | Mejora continua basada en hábitos de equipo y ciclos PDCA simulados sobre hitos críticos, sin programa corporativo SEPG | Nivel organizacional |
| CMMI | Se excluye el objetivo genérico GG 3 | Nivel organizacional |
| Valores económicos | Tarifa y costos directos son supuestos del equipo | El enunciado no los define |

