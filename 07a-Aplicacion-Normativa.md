# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Se parte de los 15 procesos caracterizados en [[03a-Mapa-Procesos-Caracterizacion]]. Los requisitos no funcionales son los `RNF-01` a `RNF-12`, los riesgos son `[RSG-01]` a `[RSG-10]` y las actividades de la ruta crítica son las `[ACT-04]` a `[ACT-14]`, `[ACT-16]`, `[ACT-17]` y `[ACT-18]` del cronograma del Paso 6 (376,2 días hábiles; `[ACT-01]` a `[ACT-03]` y `[ACT-15]` tienen holgura).

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles Requisitos) | Cómo se involucra |
|---|---|---|
| Definición de necesidades y requisitos de los interesados | Sí: RNF-01 a RNF-12 | Convierte las necesidades en requisitos de calidad con métrica y umbral medible |
| Análisis de requisitos del software | Sí: RNF-01 a RNF-12 | Refina y valida que cada requisito de calidad sea verificable y consistente con los demás |
| Diseño de la arquitectura | Sí: RNF-01, 02, 03, 04, 05, 06, 07, 11, 12 | Toma las decisiones que hacen posible el umbral: teselas vectoriales y caché, bitácora de sincronización, TOTP, almacenamiento de solo anexado, estándares OGC y modularidad |
| Construcción del software | Sí: RNF-05, 06, 07, 12 | Implementa cifrado, encadenamiento de registros y código modular con pruebas unitarias |
| Integración del software | Sí: RNF-01, 04, 11 | Integra con cartografía y servicios externos mediante estándares abiertos y comprueba que no degraden la carga ni la sincronización |
| Verificación | Sí: RNF-01, 02, 04, 05, 07, 11 | Aporta la evidencia objetiva de que el incremento cumple cada umbral |
| Validación | Sí: RNF-08, 09, 10 | Comprueba usabilidad, accesibilidad y portabilidad en el contexto de campo |
| Pruebas de calificación del software | Sí: RNF-01, 02, 03, 04, 05, 07, 08, 09 | Prueba el sistema completo contra los umbrales antes de la transición (EDT 1.7) |
| Aseguramiento de la calidad | Sí: RNF-01 a RNF-12 | Audita que existan matriz de verificación y evidencias antes de cerrar un incremento |
| Medición | Sí: RNF-01, 02, 03, 08 | Recolecta las métricas (tiempo de carga, concurrencia, disponibilidad, SUS) |
| Gestión de la configuración | Sí: RNF-07, 12 | Controla versiones y líneas base; mantiene el historial que sustenta la trazabilidad y la mantenibilidad |
| Planificación del proyecto | Sí: RNF-01, 02, 04 | Reserva tiempo y esfuerzo para pruebas tempranas y para la calificación (1.7) |
| Evaluación y control del proyecto | Sí: todos los aplicables a cada incremento | Verifica el cumplimiento de los criterios de cierre de cada incremento antes de continuar |
| Gestión de riesgos | Sí: RNF-01, 02, 04, 05, 07, 08, 09 | Registra los riesgos que amenazan estos umbrales (`[RSG-02]`, `[RSG-03]`, `[RSG-04]`, `[RSG-05]`, `[RSG-09]`) |
| Transición | Sí: RNF-03, 06, 10 | Despliega en producción soberana, mantiene el cifrado y comprueba la operación en los dispositivos de campo |


### 1.2 Procesos vs. riesgos

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de riesgos? (Cuál/Cuáles Riesgos) | Cómo se involucra |
|---|---|---|
| Gestión de riesgos | Sí: `[RSG-01]` a `[RSG-10]` | Identifica, analiza, trata y monitorea todo el registro |
| Planificación del proyecto | Sí: `[RSG-07]`, `[RSG-08]` | Dimensiona la reserva de contingencia y el colchón del cronograma |
| Evaluación y control del proyecto | Sí: `[RSG-01]`, `[RSG-07]`, `[RSG-08]` | Detecta desviaciones, revisa el registro en cada reunión y aplica el plan de contingencia |
| Definición de necesidades y requisitos de los interesados | Sí: `[RSG-01]`, `[RSG-07]` | Define parámetros abiertos y aclara las interfaces pendientes con el cliente |
| Análisis de requisitos del software | Sí: `[RSG-06]`, `[RSG-07]` | Fija umbrales concretos (latencia de alertas, vigencia de capas) |
| Diseño de la arquitectura | Sí: `[RSG-01]`, `[RSG-02]`, `[RSG-03]`, `[RSG-04]`, `[RSG-05]`, `[RSG-06]`, `[RSG-08]`, `[RSG-10]` | Incorpora las mitigaciones de diseño: adaptadores y simuladores, caché, bitácora de eventos, TOTP, almacenamiento de solo anexado, mensajería ligera |
| Construcción del software | Sí: `[RSG-03]`, `[RSG-04]`, `[RSG-05]`, `[RSG-06]` | Implementa las mitigaciones técnicas |
| Integración del software | Sí: `[RSG-01]`, `[RSG-10]` | Integra con los sistemas y proveedores externos y activa las contingencias si fallan |
| Verificación | Sí: `[RSG-02]`, `[RSG-03]`, `[RSG-04]`, `[RSG-05]`, `[RSG-06]` | Comprueba con pruebas que las mitigaciones funcionan |
| Validación | Sí: `[RSG-05]`, `[RSG-06]`, `[RSG-09]` | Confirma en escenarios de campo que el sistema es utilizable y oportuno |
| Pruebas de calificación del software | Sí: `[RSG-02]`, `[RSG-03]`, `[RSG-04]`, `[RSG-09]` | Es la última defensa antes de la transición |
| Aseguramiento de la calidad | Sí: `[RSG-02]`, `[RSG-09]` | Audita que se hagan las pruebas tempranas y el piloto de usabilidad previstos |
| Medición | Sí: `[RSG-02]`, `[RSG-06]`, `[RSG-09]` | Mide tiempos, latencia y SUS para detectar que el riesgo se materializa |
| Gestión de la configuración | Sí: `[RSG-07]` | Registra los cambios de parámetros y de requisitos entre incrementos |
| Transición | Sí: `[RSG-09]`, `[RSG-10]` | Capacita para reducir errores de uso y deja la caché local de cartografía |


### 1.3 Procesos vs. ruta crítica del cronograma

| Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra |
|---|---|---|
| Planificación del proyecto | Sí: toda la ruta crítica (`[ACT-04]` a `[ACT-14]`, `[ACT-16]` a `[ACT-18]`) | Calcula la ruta con PERT, el colchón de 13,8 días y la línea base |
| Evaluación y control del proyecto | Sí: toda la ruta crítica | Compara semanalmente el avance real con el inicio y fin más tempranos y abre acciones correctivas |
| Gestión de riesgos | Sí: `[ACT-11]` (`[RSG-08]`), `[ACT-04]` (`[RSG-01]`) | Vigila los riesgos que pueden alargar actividades críticas |
| Gestión de la configuración | Sí: `[ACT-06]`, `[ACT-08]`, `[ACT-10]`, `[ACT-12]`, `[ACT-14]` | Prepara los entornos y etiqueta la línea base al cerrar cada incremento |
| Definición de necesidades y requisitos de los interesados | Sí: `[ACT-04]` | Su retraso empuja toda la cadena |
| Análisis de requisitos del software | Sí: `[ACT-04]` | Cierra la línea base de requisitos |
| Diseño de la arquitectura | Sí: `[ACT-05]` | Su retraso afecta a los cuatro incrementos |
| Construcción del software | Sí: `[ACT-07]`, `[ACT-09]`, `[ACT-11]`, `[ACT-13]` | Son las actividades más largas de la ruta |
| Integración del software | Sí: `[ACT-08]`, `[ACT-10]`, `[ACT-12]`, `[ACT-14]` | Cierra cada incremento |
| Verificación | Sí: `[ACT-08]`, `[ACT-10]`, `[ACT-12]`, `[ACT-14]` | Las pruebas de cada incremento están en la ruta |
| Aseguramiento de la calidad | Sí: `[ACT-08]`, `[ACT-10]`, `[ACT-12]`, `[ACT-14]` | Revisa los criterios de cierre de cada incremento |
| Pruebas de calificación del software | Sí: `[ACT-16]` (y `[ACT-15]`, casi crítica) | Calificación del sistema completo |
| Validación | Sí: `[ACT-16]` | Validación de usabilidad y accesibilidad con escenarios de campo |
| Medición | Sí: toda la ruta crítica | Alimenta SPI y CPI |
| Transición | Sí: `[ACT-17]`, `[ACT-18]` | Cierra el proyecto |

## 2. Selección consolidada (mínimo 3, principio de Pareto)

Se aplica el principio de Pareto: de los 15 procesos, unos pocos concentran la mayor parte de las causas probables de fallo, porque su defecto se propaga aguas abajo (un error en requisitos aparece luego como falla de integración o de calidad). Se descartan **Gestión de riesgos** (Paso 5, P1) y **Planificación del proyecto** (Paso 6, P2), que ya tienen su propio ejercicio de tailoring; así, junto con los tres procesos de esta tabla, cada integrante lidera uno.

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
| Definición de necesidades y requisitos de los interesados (líder P3) | Calidad y riesgos | Aparece en las tres tablas y es la causa más probable de defectos de calidad: un requisito no funcional sin umbral medible produce un sistema que cumple lo funcional pero no la calidad exigida. Enfrenta `[RSG-07]` (exposición alta) y `[RSG-01]`, y su actividad `[ACT-04]` abre la ruta crítica |
| Evaluación y control del proyecto (líder P4) | Ruta crítica y riesgos | La ruta crítica reúne 14 de 18 actividades y su colchón es de solo 13,8 días (85,4 % de probabilidad de cumplir el plazo): una desviación no detectada a tiempo llega a la entrega. Es el proceso que activa las contingencias de `[RSG-08]` y `[RSG-01]` |
| Verificación (líder P5) | Calidad y riesgos | Es el proceso que aporta la evidencia de los requisitos de mayor riesgo técnico (rendimiento, concurrencia, sincronización, trazabilidad). Si se hace tarde, los defectos aparecen en la calificación (EDT 1.7), cuando corregirlos es más costoso (`[RSG-02]`, `[RSG-03]`, `[RSG-04]`) |

*Considerados y no seleccionados:* Aseguramiento de la calidad (audita el proceso, pero un defecto del producto se detecta con verificación y validación), Validación y Pruebas de calificación (dependen de que los requisitos y la verificación estén bien hechos), Medición (aporta datos, no es causa raíz) y Gestión de la configuración (riesgo bajo con un único repositorio y cinco personas).

> Páginas de caracterización: [[07c-Proceso-Definicion-Requisitos]], [[07d-Proceso-Evaluacion-Control]] y [[07e-Proceso-Verificacion]].


> Por cada proceso de esta tabla, cree una página de caracterización a partir del molde [[07b-Molde-Caracterizacion-Proceso]] — cree una página nueva (Wiki → New Page) con el nombre `07c-Proceso-<Nombre>` (luego `07d-Proceso-<Nombre>`, y así sucesivamente) y copie en ella el contenido del molde y enlácela desde esta tabla y desde `_Sidebar.md`.