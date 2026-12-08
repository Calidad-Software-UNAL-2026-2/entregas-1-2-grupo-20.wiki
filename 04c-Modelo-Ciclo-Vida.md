# Paso 4.4 — Modelo de Ciclo de Vida

_Definición formal del modelo de ciclo de vida del proyecto (p. ej.
cascada, paralelo, iterativo, incremental, etc.), a partir del mapa de
procesos generado en el Paso 3 (ver `docs/mapa-procesos.md`)._

## Modelo seleccionado

**Incremental e iterativo.** GeoDefense se construye en cuatro incrementos
funcionales, precedidos por una fase inicial de requisitos y arquitectura
base y seguidos por unas pruebas de calificación del sistema y la
transición. Dentro de cada incremento, el trabajo se repite en ciclo:
construcción, integración y pruebas.

## Orden y relación entre los procesos seleccionados

Los siete procesos clave del [[03a-Mapa-Procesos-Caracterizacion]] se
ordenan así:

1. **Una sola vez, al inicio:** definición de necesidades y requisitos de
   los interesados, análisis de requisitos del software y diseño de la
   arquitectura base. Producen la línea base de requisitos y las decisiones
   de arquitectura (seguridad, capacidad y sincronización) que condicionan
   a todos los incrementos.
2. **Por cada incremento (se repite cuatro veces):** construcción,
   integración y pruebas de calificación del incremento. Al cerrar un
   incremento, el equipo revisa los requisitos y la arquitectura para el
   siguiente, y esa revisión es la parte iterativa del modelo. Los cambios
   se registran en el issue del requisito afectado.
3. **Una sola vez, al final:** pruebas de calificación del sistema completo
   (carga, seguridad, usabilidad y sincronización) y transición
   (despliegue, capacitación y documentación).

Los procesos de gestión y de apoyo no tienen un lugar fijo en la secuencia,
sino que acompañan todo el ciclo: la planificación se hace al inicio; la
evaluación y control y la gestión de riesgos se repiten al cierre de cada
incremento; y la verificación, la validación, el aseguramiento de la
calidad, la gestión de la configuración y la medición se aplican en cada
incremento.

El workflow de GitHub Actions (`docs/mapa-procesos.md`) representa el orden
de los siete procesos clave como una cadena única. La repetición por
incrementos no se ve en ese grafo y se describe en esta página y en el
diagrama.

### Incrementos

| Incremento | Módulos | Requisitos | Valor que entrega | Duración indicativa |
| ---------- | ------- | ---------- | ----------------- | ------------------- |
| Fase inicial | | | Requisitos, arquitectura base y entornos | Meses 1 a 3 |
| 1. Acceso seguro y mapa base | MOD-01, MOD-09, MOD-02 | RF-01 a RF-10 y RF-34 a RF-36 (13) | Usuarios con segundo factor, mapa con capas y accesos a datos sensibles auditados | Meses 4 a 7 |
| 2. Datos, alertas y comunicación | MOD-03, MOD-04, MOD-07 | RF-11 a RF-18 y RF-27 a RF-29 (11) | Carga y vigencia de datos, alertas y mensajería entre unidades | Meses 8 a 10 |
| 3. Sin conexión y planificación | MOD-08, MOD-05 y RF-37 | RF-19 a RF-22, RF-30 a RF-33 y RF-37 (9) | Uso en campo sin conexión y planificación de operaciones | Meses 11 a 14 |
| 4. Análisis e informes | MOD-06 | RF-23 a RF-26 (4) | Análisis de patrones e informes | Meses 15 a 16 |
| Cierre | | | Pruebas de calificación del sistema y transición | Meses 17 a 18 |

Las duraciones son indicativas y se precisan con PERT en el Paso 6. RF-37
(sincronizar registros de auditoría sin alteraciones) se entrega en el
incremento 3 porque depende del modo sin conexión.

### Criterios para cerrar un incremento

- Los requisitos funcionales del incremento cumplen sus criterios de
  aceptación.
- Los requisitos no funcionales aplicables fueron verificados.
- El cliente (el docente, en este proyecto académico) revisó el incremento.
- La versión quedó etiquetada como línea base en el repositorio.
- El registro de riesgos se actualizó.

### Diagrama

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

## Justificación

**Por qué incremental e iterativo.**

- **Duración y valor temprano.** En 18 meses, esperar a un único
  entregable final es riesgoso. Con incrementos, el cliente recibe pronto un
  mapa seguro y utilizable (incremento 1) y las funciones se completan por
  capas.
- **Requisitos no funcionales exigentes.** Los 10.000 usuarios, la
  disponibilidad del 99,9 %, la carga en menos de 2 s y la seguridad son
  difíciles de cumplir. Con incrementos se prueban pronto y se corrige a
  tiempo, en lugar de descubrir al final que no se alcanzan.
- **Enunciado incompleto.** El modelo verbal no define qué es "tiempo real"
  ni con qué sistemas se integra. Iterar permite refinar esos requisitos
  con el cliente después de cada incremento.
- **Integración con sistemas existentes.** Es una fuente conocida de riesgo
  (ver el registro de riesgos). Integrar en cada incremento la reduce frente
  a dejarla para el final.
- **Seguridad desde el inicio.** El incremento 1 incluye autenticación y
  auditoría, de modo que toda funcionalidad posterior nace protegida.

**Alternativas descartadas.**

| Modelo | Por qué no |
| ------ | ---------- |
| Cascada | Descubriría tarde los problemas de rendimiento, seguridad e integración, tras muchos meses sin entregar nada. |
| Paralelo | No hay ramas independientes de trabajo: es un solo producto de software construido por un único equipo. |

**Adaptación al contexto académico.** El cliente es hipotético: el docente
revisa los incrementos y no hay usuarios reales que validen cada entrega.
Por eso, la validación con operadores de campo, aunque forma parte del
proceso de validación, se simula con escenarios y con el cuestionario SUS.