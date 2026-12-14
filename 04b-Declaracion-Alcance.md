# Paso 4.1-4.2 — Declaración de Alcance, EDT y Entregables

> **[EXT-A]** y **[EXT-B]** marcan lo que proviene de las extensiones del
> equipo definidas en [[01-Extension-Modelo-Verbal]] (A: modo sin conexión,
> B: auditoría y trazabilidad). Lo que no tiene marca proviene del
> enunciado original.

## 1. Objetivos del proyecto

| Objetivo | Descripción |
| -------- | ----------- |
| OBJ-1 Centralizar la información | Reunir en una sola plataforma interactiva la información geoespacial que hoy está dispersa entre varias plataformas (necesidad N-1). |
| OBJ-2 Acelerar las decisiones | Que mapas y datos críticos carguen en menos de 2 s y que los operadores reciban alertas oportunas (N-2; RNF-01, RF-16). |
| OBJ-3 Apoyar la planificación y el monitoreo | Permitir planificar operaciones y vigilar áreas sensibles sobre el mapa (N-3, N-5). |
| OBJ-4 Coordinar unidades | Dar a las unidades mensajería, ubicación compartida y avisos dentro de la misma plataforma (N-4). |
| OBJ-5 Proteger la información sensible | Exigir segundo factor y cifrado, y registrar de forma no alterable los accesos a datos clasificados (N-6, N-9). **[EXT-B]** |
| OBJ-6 Operar en campo sin conexión | Mantener el uso del sistema ante pérdida de conectividad y sincronizar al reconectar (N-8). **[EXT-A]** |
| OBJ-7 Integrar y escalar | Usar estándares abiertos para integrarse con sistemas existentes y soportar el crecimiento hasta 10.000 usuarios simultáneos (N-7; RNF-02, RNF-11). |
| OBJ-8 Entregar una solución lista para campo | Entregar el sistema en 18 meses, por incrementos, listo para usarse en el terreno. |

## 2. Restricciones del proyecto

| Tipo | Restricción |
| ---- | ----------- |
| Tiempo | Duración estimada de 18 meses. (Enunciado) |
| Tecnológica | Uso de GIS, bases de datos en la nube y servicios web. (Enunciado) |
| Tecnológica | Acceso desde móviles y tabletas, con accesibilidad (WCAG 2.1 AA). (Enunciado; norma por supuesto del equipo) |
| Tecnológica | Integración con sistemas existentes aún no identificados; se hará mediante interfaces estándar. (Enunciado; ver [[02e-Requisitos-Interfaz]]) |
| Seguridad | Autenticación de dos factores y cifrado de los datos sensibles. (Enunciado) |
| Seguridad | Los datos sensibles se alojarán en una nube de acceso controlado (privada o soberana). (Supuesto del equipo) |
| Datos | Durante el proyecto se trabajará con datos geoespaciales sintéticos, no con información militar real. (Supuesto del equipo) |
| Gestión | Equipo de cinco integrantes, coordinado en GitHub (wiki, issues y Project). (Contexto del curso) |
| Gestión | Sin cliente real: el docente actúa como cliente hipotético. (Contexto del curso) |
| Gestión | El presupuesto no está definido en el enunciado; se estima en el Paso 6. (Supuesto del equipo) |

## 3. Qué entra en el alcance

- Los nueve módulos del sistema, con sus 37 requisitos funcionales:
  autenticación y usuarios (MOD-01), visualización de mapas y capas
  (MOD-02), gestión de datos geoespaciales (MOD-03), alertas y monitoreo
  (MOD-04), planificación de operaciones (MOD-05), análisis e informes
  (MOD-06), comunicación entre unidades (MOD-07), modo sin conexión y
  sincronización (MOD-08, **[EXT-A]**) y auditoría y trazabilidad (MOD-09,
  **[EXT-B]**).
- Los 12 requisitos no funcionales, con sus umbrales.
- Aplicación web y móvil para operadores, administradores, analistas,
  comandantes, soporte y auditores.
- Interfaces con sistemas externos mediante estándares abiertos:
  cartografía, GPS, notificaciones, proveedor de identidad y sistemas de
  defensa existentes.
- Arquitectura, construcción, integración y pruebas de calificación
  (rendimiento, carga, seguridad, usabilidad y sincronización).
- Despliegue en producción, capacitación de usuarios y documentación.
- Elaboración y entrega de procedimientos y documentación para el mantenimiento y actualización del sistema, con transferencia de conocimiento al cliente.

## 4. Qué NO entra en el alcance

- El servicio continuo de operación y mantenimiento después de la garantía de tres meses; se contrataría por separado.
- Adquisición y aprovisionamiento de dispositivos móviles y tabletas.
- Infraestructura física de comunicaciones y conectividad en campo.
- Producción de cartografía, imágenes e información de inteligencia: el
  sistema las consume de proveedores, no las genera.
- Comunicación por voz, radio o video: la comunicación se limita a mensajes,
  ubicación y avisos.
- Análisis predictivo o inteligencia artificial: el análisis se limita a
  filtros, mapas de calor y tendencias.
- Adaptadores a sistemas propietarios específicos que el cliente no haya
  definido.
- Procesos formales de acreditación o certificación de seguridad ante
  autoridades externas.

> Los criterios de aceptación y las exclusiones no se redactan como
> secciones separadas: quedan cubiertos implícitamente por los
> requisitos no funcionales y por lo declarado aquí como fuera de alcance.

## 5. EDT / WBS

La EDT descompone el proyecto según el modelo de ciclo de vida incremental
e iterativo definido en [[04c-Modelo-Ciclo-Vida]]. Los paquetes de nivel 2 se agrupan en siete hitos (Milestones) del cronograma del Paso 6: H1 agrupa los paquetes 1.1 y 1.2; H2 corresponde al 1.3; H3 al 1.4; H4 al 1.5; H5 al 1.6; H6 al 1.7; y H7 al 1.8.

| Código | Paquete de trabajo | Entregable |
| ------ | ------------------ | ---------- |
| 1 | **GeoDefense** | Sistema listo para uso en campo |
| 1.1 | Gestión del proyecto | |
| 1.1.1 | PMP y contrato | PMP y contrato |
| 1.1.2 | Gestión de riesgos y seguimiento | Registro inicial de riesgos para H1 y seguimiento e informes de avance durante los incrementos. |
| 1.1.3 | Aseguramiento de la calidad y medición | Plan de calidad y KPI |
| 1.2 | Requisitos y arquitectura base | |
| 1.2.1 | Línea base de requisitos | Requisitos aprobados (issues y páginas 02b a 02e) |
| 1.2.2 | Arquitectura base | Documento de arquitectura (seguridad, capacidad, sincronización) |
| 1.2.3 | Entornos de trabajo | Entornos de desarrollo, integración y pruebas |
| 1.3 | **Incremento 1: acceso seguro y mapa base** | MOD-01, MOD-09 (excepto RF-37) y MOD-02 |
| 1.3.1 | Construcción de los módulos | Software construido |
| 1.3.2 | Integración y pruebas del incremento | Incremento probado |
| 1.4 | **Incremento 2: datos, alertas y comunicación** | MOD-03, MOD-04 y MOD-07 |
| 1.4.1 | Construcción de los módulos | Software construido |
| 1.4.2 | Integración y pruebas del incremento | Incremento probado |
| 1.5 | **Incremento 3: operación sin conexión y planificación** | MOD-08, MOD-05 y RF-37 |
| 1.5.1 | Construcción de los módulos | Software construido |
| 1.5.2 | Integración y pruebas del incremento | Incremento probado |
| 1.6 | **Incremento 4: análisis e informes** | MOD-06 |
| 1.6.1 | Construcción del módulo | Software construido |
| 1.6.2 | Integración y pruebas del incremento | Incremento probado |
| 1.7 | Pruebas de calificación del sistema | |
| 1.7.1 | Pruebas de carga y rendimiento | Informe (RNF-01, RNF-02, RNF-03) |
| 1.7.2 | Pruebas de seguridad, usabilidad y sincronización | Informe (RNF-04 a RNF-12) |
| 1.8 | Transición | |
| 1.8.1 | Despliegue en producción | Sistema en operación |
| 1.8.2 | Capacitación y documentación | Manuales y usuarios capacitados |

```mermaid
mindmap
  root((1 GeoDefense))
    1.1 Gestión del proyecto
      1.1.1 PMP y contrato
      1.1.2 Riesgos y seguimiento
      1.1.3 Calidad y medición
    1.2 Requisitos y arquitectura base
      1.2.1 Línea base de requisitos
      1.2.2 Arquitectura base
      1.2.3 Entornos de trabajo
    1.3 Incremento 1: acceso seguro y mapa base
      1.3.1 Construcción
      1.3.2 Integración y pruebas
    1.4 Incremento 2: datos, alertas y comunicación
      1.4.1 Construcción
      1.4.2 Integración y pruebas
    1.5 Incremento 3: sin conexión y planificación
      1.5.1 Construcción
      1.5.2 Integración y pruebas
    1.6 Incremento 4: análisis e informes
      1.6.1 Construcción
      1.6.2 Integración y pruebas
    1.7 Pruebas de calificación del sistema
      1.7.1 Carga y rendimiento
      1.7.2 Seguridad, usabilidad y sincronización
    1.8 Transición
      1.8.1 Despliegue en producción
      1.8.2 Capacitación y documentación
```

## 6. Índice de entregables del proyecto

A continuación se enumeran todos los artefactos que componen este proyecto, dónde viven y qué contienen, a modo de índice rápido de todo el repositorio.

| Artefacto                                         | Ubicación                                                                                          | Contenido, según la rúbrica                                                                                                                                                                                                                |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Extensión del modelo verbal                       | Wiki: `01-Extension-Modelo-Verbal`                                                                 | Funcionalidad adicional no contemplada explícitamente en el enunciado, junto con el requisito de calidad asociado, señaladas como decisión del equipo.                                                                                     |
| Tailoring de requisitos (referencia)              | Wiki: `02a-Tailoring-Normativo-Requisitos`                                                         | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI, articulado con BABOK v3, para el proceso de requisitos. Material de referencia, no es un entregable evaluable por sí mismo.                                                  |
| Actores                                           | Wiki: `02b-Actores`                                                                                | Actores y roles mencionados o inferibles del modelo verbal y de su extensión.                                                                                                                                                              |
| Necesidades del negocio                           | Wiki: `02c-Necesidades-Negocio`                                                                    | El porqué de alto nivel del proyecto: qué problema de negocio resuelve.                                                                                                                                                                    |
| Necesidades de los interesados                    | Wiki: `02d-Necesidades-Interesados`                                                                | Necesidades derivadas de los actores y de las necesidades de negocio: qué requiere cada actor para que la necesidad de negocio se satisfaga.                                                                                               |
| Requisitos de interfaz                            | Wiki: `02e-Requisitos-Interfaz`                                                                    | Interacciones con otros sistemas o servicios mencionados o inferidos (APIs, pasarelas de pago, notificaciones, etc.).                                                                                                                      |
| Requisitos funcionales/no funcionales             | Issues: módulos (`tipo:modulo`, issues padre) y requisitos (`tipo:funcional` / `tipo:no-funcional`, sub-issues) + Project, vista **Registro de Requisitos** | Requisitos de solución: funcionales, agrupados por módulo del sistema, y no funcionales.                                                                                                                                                   |
| Mapa de procesos (completo)                       | Wiki: `03a-Mapa-Procesos-Caracterizacion`                                                           | Selección justificada de los procesos del ciclo de vida (estratégicos, de apoyo y clave), con su desglose de Entradas, Actividades, Salidas y Recursos, y el diagrama del mapa de procesos resultante.                                     |
| Mapa de procesos (clave, generado)                | `docs/mapa-procesos.md`                                                                            | Representación interactiva, generada por el workflow de GitHub Actions, de las Entradas, Actividades, Salidas y Recursos de los procesos clave seleccionados.                                                                              |
| Tailoring de planificación (referencia)           | Wiki: `04a-Tailoring-Normativo-Planificacion-Proyecto`                                             | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI para el proceso de planificación del proyecto. Material de referencia, no es un entregable evaluable por sí mismo.                                                            |
| Alcance, EDT y entregables                        | Wiki: `04b-Declaracion-Alcance`                                                                    | Objetivos, restricciones, declaración de alcance (qué entra y qué no entra en el proyecto) y Estructura de Desglose del Trabajo (EDT/WBS), con su diagrama correspondiente.                                                                |
| Modelo de ciclo de vida                           | Wiki: `04c-Modelo-Ciclo-Vida`                                                                      | Definición formal y justificada del modelo de ciclo de vida del proyecto, a partir del mapa de procesos del Paso 3, con su representación gráfica.                                                                                         |
| Introducción a gestión de riesgos                 | Wiki: `05a-Intro-Gestion-Riesgos`                                                                   | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la gestión de riesgos, con cita textual de las cláusulas seleccionadas, e introducción de cómo el equipo la abordará.                                                                  |
| Registro de riesgos                               | Issues (label `riesgo`) + Project, vista **Registro de Riesgos**                                   | Riesgos identificados, documentados con causa, efecto, responsable, análisis cualitativo (probabilidad × impacto) y plan de acción, consolidados como línea base de riesgos del proyecto.                                                  |
| Introducción a estimación + FPA/Planning Poker    | Wiki: `06a-Intro-Estimacion`                                                                        | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la estimación, el cronograma y el presupuesto, con cita textual de las cláusulas seleccionadas; estimación de esfuerzos mediante Análisis de Puntos de Función (FPA) y Planning Poker. |
| Cronograma, PERT y ruta crítica                   | Issues (label `actividad`) + Project, vista **Roadmap**                                            | Cronograma por hitos y actividades, con estimación PERT (optimista, más probable, pesimista), análisis de ruta crítica y diagrama de Gantt.                                                                                                |
| Presupuesto y curva S                             | Wiki: `06b-Presupuesto-Curva-S`                                                                     | Presupuesto con reservas de contingencia y de gestión, integrado en una tabla o gráfico de curva S.                                                                                                                                        |
| Aplicación normativa (identificación y selección) | Wiki: `07a-Aplicacion-Normativa`                                                                   | Identificación de los procesos involucrados en la gestión de calidad, riesgos y ruta crítica, y selección justificada de un mínimo de tres procesos críticos, siguiendo el principio de Pareto.                                            |
| Caracterización de procesos (una por proceso)     | Wiki: `07b-Molde-Caracterizacion-Proceso` (molde, no se modifica) y una página por proceso (`07c-Proceso-<Nombre>`, `07d-Proceso-<Nombre>`, ...)                  | Caracterización de cada proceso seleccionado según ISO/IEC/IEEE 12207 y CMMI, con cita textual de cada cláusula, y narrativa de implementación que integra explícitamente todos los elementos seleccionados.                               |
| PMP                                               | Wiki: `08a-PMP`                                                                                    | Estructura del Plan de Gestión del Proyecto según la ISO 16326:2009, con la cobertura explícita de cada sección de la norma a partir de lo desarrollado en los Pasos 1 a 7.                                                                |
| Contrato                                          | Wiki: `08b-Contrato`                                                                               | Contrato del proyecto, según la forma y estructura explicada en clase.                                                                                                                                                                     |

> **Nota:** cualquier página de wiki nueva que se genere durante el proyecto (por ejemplo, al duplicar el molde de caracterización del Paso 7 para procesos adicionales) debe añadirse **tanto a este índice como a la barra de navegación** (`_Sidebar.md`). Un artefacto que no aparece en ninguno de los dos lugares se considera, a efectos prácticos, inexistente para quien lo califica.
