# Paso 3 — Mapa de Procesos y Modelo de Ciclo de Vida

## 1. Qué se hace aquí y qué se hace en GitHub Actions

Esta página caracteriza el **mapa de procesos completo** de GeoDefense:
procesos **estratégicos**, **de apoyo** y **clave/misionales**. El workflow
de GitHub Actions genera `docs/mapa-procesos.md` solo con los procesos
clave. Los estratégicos y de apoyo se caracterizan únicamente aquí.

| Tipo de proceso | Dónde se caracteriza |
|---|---|
| Estratégico | Solo aquí |
| De apoyo | Solo aquí |
| Clave / misional | Aquí **y** en `docs/mapa-procesos.md` (vía Actions) |

Las extensiones del equipo definidas en [[01-Extension-Modelo-Verbal]] se
identifican con **[EXT-A]** (modo sin conexión) y **[EXT-B]** (auditoría y
trazabilidad).

## 2. Selección y tailoring de procesos

GeoDefense es un proyecto de 18 meses con requisitos exigentes de
seguridad, rendimiento y disponibilidad, que además maneja información
sensible. El equipo seleccionó de la ISO/IEC/IEEE 12207:2017 los procesos
que se necesitan para construir el sistema por incrementos y controlar su
calidad: 3 estratégicos, 5 de apoyo y 7 clave.

### Procesos excluidos y por qué

| Proceso | Decisión | Justificación |
|---|---|---|
| Mantenimiento | Excluido | La operación y el mantenimiento posteriores a al periodo de garantía de tres (3) meses quedan fuera del alcance de este ejercicio. Se declara como brecha. |
| Diseño detallado | Excluido | Se aborda dentro del proceso de diseño de arquitectura, dado el alcance del ejercicio. |
| Procesos de acuerdo (adquisición y suministro) | Excluidos | La relación con el cliente se formaliza en el contrato (Paso 8), no como proceso de ciclo de vida. |
| Procesos organizacionales (portafolio, recursos humanos, infraestructura) | Excluidos | Exceden un proyecto único. |

## 3. Caracterización de los procesos

### 3.1 Procesos estratégicos

### Proceso: Planificación del proyecto

- **Tipo:** Estratégico
- **Justificación de la selección:** Un proyecto de 18 meses con varios
  módulos y dos extensiones necesita un alcance, un EDT y un cronograma
  definidos desde el inicio. Se tailorea en el Paso 6.
- **Entradas:** Enunciado, requisitos del Paso 2, alcance, extensiones
  [EXT-A] y [EXT-B].
- **Actividades:** Definir alcance y EDT, estimar esfuerzo (FPA y Planning
  Poker), construir el cronograma (PERT, ruta crítica) y el presupuesto.
- **Salidas:** PMP, EDT, cronograma, presupuesto con reservas y curva S.
- **Recursos:** Equipo de cinco personas, GitHub (Project y Milestones),
  hoja de cálculo.

### Proceso: Evaluación y control del proyecto

- **Tipo:** Estratégico
- **Justificación de la selección:** Con 18 meses de duración y una ruta
  crítica larga, hace falta detectar a tiempo las desviaciones del
  cronograma y del esfuerzo.
- **Entradas:** PMP, cronograma, avance real, datos de medición.
- **Actividades:** Medir avance, compararlo con el plan, analizar
  desviaciones y decidir acciones correctivas.
- **Salidas:** Informes de avance, acciones correctivas, plan actualizado.
- **Recursos:** Vista Roadmap del Project, reuniones de seguimiento.

### Proceso: Gestión de riesgos

- **Tipo:** Estratégico
- **Justificación de la selección:** El dominio tiene riesgos propios y
  graves: filtración de información sensible, pérdida de conectividad en
  campo e integración con sistemas existentes desconocidos. Se tailorea en
  el Paso 5.
- **Entradas:** Alcance, requisitos, supuestos del dominio.
- **Actividades:** Identificar riesgos, analizarlos (probabilidad por
  impacto), definir respuesta y monitorearlos.
- **Salidas:** Registro de riesgos, planes de acción.
- **Recursos:** Issues `[RSG-XX]`, vista Registro de Riesgos del Project.

### 3.2 Procesos de apoyo

### Proceso: Gestión de la configuración

- **Tipo:** De apoyo
- **Justificación de la selección:** Hay código, mapas, requisitos y
  documentación que cambian entre incrementos. Se necesita saber qué
  versión es cuál, sobre todo en un sistema que debe sincronizar datos [EXT-A].
- **Entradas:** Código, wiki, issues, datos geoespaciales.
- **Actividades:** Controlar versiones, definir líneas base y controlar
  cambios.
- **Salidas:** Líneas base, historial de cambios.
- **Recursos:** Git, GitHub, etiquetas de versión.

### Proceso: Aseguramiento de la calidad

- **Tipo:** De apoyo
- **Justificación de la selección:** Los RNF de GeoDefense son estrictos
  (menos de 2 s de carga, 99,9 % de disponibilidad, 2FA, SUS ≥ 75) y hay
  que asegurar que el equipo siga los procesos definidos. Conecta con el
  plan de calidad de la Entrega 2.
- **Entradas:** Plan de calidad, procesos definidos, RNF con umbrales.
- **Actividades:** Verificar que se sigan los procesos, auditar productos de
  trabajo y reportar desviaciones.
- **Salidas:** Informes de calidad, acciones de mejora.
- **Recursos:** Listas de chequeo, plan de calidad, KPI.

### Proceso: Verificación

- **Tipo:** De apoyo
- **Justificación de la selección:** Hay que comprobar que el producto
  cumple lo especificado, en especial las funciones de seguridad
  (2FA, cifrado, auditoría [EXT-B]).
- **Entradas:** Requisitos, productos de trabajo de cada incremento.
- **Actividades:** Revisar, inspeccionar y probar contra los requisitos.
- **Salidas:** Informe de verificación, defectos registrados.
- **Recursos:** Revisión cruzada, casos de prueba, herramientas de análisis.

### Proceso: Validación

- **Tipo:** De apoyo
- **Justificación de la selección:** El operador de campo trabaja con poco
  tiempo y en condiciones difíciles. Hay que confirmar que el sistema le
  sirve de verdad y no solo que cumple la especificación.
- **Entradas:** Producto, necesidades de los interesados, escenarios de uso.
- **Actividades:** Validar con usuarios representativos, aplicar el
  cuestionario SUS y probar el modo sin conexión en condiciones de campo.
- **Salidas:** Informe de validación, ajustes requeridos.
- **Recursos:** Pruebas de aceptación, usuarios o docente como cliente
  hipotético.

### Proceso: Medición

- **Tipo:** De apoyo
- **Justificación de la selección:** De aquí salen los datos de los KPI y
  del ciclo PDCA de la Entrega 2. Sin medición no se puede saber con datos
  si el proyecto cumple lo prometido.
- **Entradas:** Objetivos de medición, datos del proyecto y del producto.
- **Actividades:** Definir medidas, recolectar datos y analizarlos.
- **Salidas:** Datos de KPI, informes de medición.
- **Recursos:** Hoja de cálculo, issues, Project.

### 3.3 Procesos clave / misionales

> Estos procesos, además de caracterizarse aquí, quedan representados en
> `docs/mapa-procesos.md` mediante el workflow de flujo único
> (`mapa-procesos-flujo-unico.yml`).

### Proceso: Definición de necesidades y requisitos de los interesados

- **Tipo:** Clave
- **Justificación de la selección:** El enunciado es intencionalmente
  incompleto. Un error aquí (por ejemplo, no definir qué es "tiempo real")
  se propaga a todo el proyecto. Es el proceso del Paso 2.
- **Entradas:** Enunciado, extensiones [EXT-A] y [EXT-B].
- **Actividades:** Identificar actores, relevar necesidades de negocio y de
  interesados, y definir interfaces.
- **Salidas:** Páginas 02b a 02e, necesidades aprobadas.
- **Recursos:** Wiki, docente como cliente hipotético.

### Proceso: Análisis de requisitos del software

- **Tipo:** Clave
- **Justificación de la selección:** Hay que convertir las necesidades en
  requisitos verificables, sobre todo los RNF de seguridad, rendimiento y
  disponibilidad, que tienen umbrales numéricos.
- **Entradas:** Necesidades de negocio y de interesados.
- **Actividades:** Redactar RF y RNF, agruparlos por módulo y revisar su
  consistencia.
- **Salidas:** Línea base de requisitos (issues y vista Registro de
  Requisitos).
- **Recursos:** Issues, Project, formularios de requisitos.

### Proceso: Diseño de la arquitectura

- **Tipo:** Clave
- **Justificación de la selección:** Soportar 10.000 usuarios simultáneos,
  cumplir 99,9 % de disponibilidad, cifrar los datos, trabajar sin conexión
  [EXT-A] y registrar auditoría [EXT-B] son decisiones de arquitectura que
  no se corrigen fácilmente después.
- **Entradas:** Línea base de requisitos, RNF.
- **Actividades:** Definir componentes, estrategia de datos geoespaciales,
  seguridad, capacidad y sincronización.
- **Salidas:** Documento de arquitectura, decisiones de diseño.
- **Recursos:** Herramienta de diagramación, equipo de desarrollo.

### Proceso: Construcción del software

- **Tipo:** Clave
- **Justificación de la selección:** Es donde se produce el producto, módulo
  por módulo, en cada incremento.
- **Entradas:** Arquitectura, requisitos del incremento.
- **Actividades:** Implementar los módulos, revisar el código y hacer
  pruebas unitarias.
- **Salidas:** Incremento de software.
- **Recursos:** IDE, repositorio, integración continua.

### Proceso: Integración del software

- **Tipo:** Clave
- **Justificación de la selección:** La solución debe integrarse con
  sistemas de defensa existentes y con servicios externos (mapas, GPS,
  notificaciones), lo que es una fuente conocida de riesgo.
- **Entradas:** Incrementos construidos, interfaces definidas en
  [[02e-Requisitos-Interfaz]].
- **Actividades:** Integrar módulos y conectar con sistemas externos.
- **Salidas:** Sistema integrado.
- **Recursos:** Entorno de integración, simuladores de sistemas externos.

### Proceso: Pruebas de calificación del software

- **Tipo:** Clave
- **Justificación de la selección:** Hay que demostrar con pruebas que se
  cumplen los umbrales de rendimiento, carga, seguridad, usabilidad y
  sincronización. No bastaría con afirmarlo.
- **Entradas:** Sistema integrado, RNF con umbrales.
- **Actividades:** Probar funciones, carga, seguridad, usabilidad (SUS) y
  sincronización sin conexión.
- **Salidas:** Informe de pruebas, defectos.
- **Recursos:** Entorno de pruebas, herramientas de pruebas de carga.

### Proceso: Transición

- **Tipo:** Clave
- **Justificación de la selección:** El alcance incluye "una solución lista
  para ser utilizada en el campo", por lo que se necesita desplegar,
  capacitar a los usuarios y entregar documentación.
- **Entradas:** Sistema calificado.
- **Actividades:** Desplegar, capacitar a operadores, administradores y
  auditores, y entregar la documentación.
- **Salidas:** Sistema en operación, manuales.
- **Recursos:** Entorno de producción, material de capacitación.

## 4. Diagrama del mapa de procesos

El diagrama muestra los tres tipos de procesos y su relación. Los procesos
de gestión planifican y controlan el trabajo, los de apoyo lo respaldan, y
los procesos clave construyen el producto por incrementos: al terminar las
pruebas de calificación de un incremento, el ciclo vuelve al diseño para
el siguiente.

```mermaid
flowchart TB
  subgraph EST["Procesos estratégicos / de gestión"]
    direction LR
    P1[Planificación del proyecto]
    P2[Evaluación y control]
    P3[Gestión de riesgos]
  end

  subgraph CLA["Procesos clave"]
    direction LR
    C1[Necesidades y requisitos de interesados] --> C2[Análisis de requisitos de software] --> C3[Diseño de arquitectura] --> C4[Construcción] --> C5[Integración] --> C6[Pruebas de calificación] --> C7[Transición]
    C6 -. siguiente incremento .-> C3
  end

  subgraph APO["Procesos de apoyo"]
    direction LR
    A1[Gestión de configuración]
    A2[Aseguramiento de calidad]
    A3[Verificación]
    A4[Validación]
    A5[Medición]
  end

  EST --> CLA
  APO --> CLA
  CLA -- "datos de avance y calidad" --> EST
```