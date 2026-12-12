# Paso 6.4 — Presupuesto y Curva S

## Reservas

El costo directo es de **1 437,7 millones de COP**: mano de obra (1 798 personas-día × 0,65 M COP = 1 168,7) más infraestructura en la nube dentro de Colombia (96,0), cartografía e imágenes (60,0), pruebas de penetración y auditoría externa (45,0), dispositivos de prueba (38,0) y capacitación con piloto de campo (30,0). Las cifras salen de la hoja de cálculo adjunta en `06a-Intro-Estimacion`; las tarifas y los costos directos son supuestos del equipo.

| Concepto | Valor | Justificación |
|---|---|---|
| Reserva de contingencia | **143,8 M COP** (10 % del costo directo) | Cubre los riesgos conocidos con exposición alta o crítica del registro de riesgos: `[RSG-01]` interfaces con sistemas de defensa, `[RSG-02]` tiempo de carga con alta concurrencia, `[RSG-03]` conflictos de sincronización sin conexión [EXT-A], `[RSG-05]` segundo factor sin conectividad, `[RSG-07]` ambigüedad en definiciones operativas y `[RSG-08]` cuello de botella en el Incremento 3. Hace parte de la línea base de costos. |
| Reserva de gestión | **71,9 M COP** (5 % del costo directo) | Cubre imprevistos no identificados (por ejemplo, cambios regulatorios de seguridad o ajustes extraordinarios pedidos por el cliente). No hace parte de la línea base y su uso requiere aprobación formal del patrocinador. |

- **Línea base de costos** (costo directo + contingencia): **1 581,5 M COP**.
- **Presupuesto total** (línea base + reserva de gestión): **1 653,4 M COP**.

## Curva S

Costo acumulado planeado sobre la línea base de costos, por mes. Arranca moderada en la fase inicial (meses 1 a 3), se acelera durante los incrementos 1 a 3 (meses 4 a 14) y se aplana en el Incremento 4, la calificación y la transición (meses 15 a 18).

| Mes | Fase activa (según 04c) | Costo del mes (M COP) | Acumulado (M COP) | % acumulado |
|:---:|:---|:---:|:---:|:---:|
| 1 | Fase inicial: gestión y línea base de requisitos | 63,3 | 63,3 | 4 % |
| 2 | Fase inicial: arquitectura base | 79,1 | 142,3 | 9 % |
| 3 | Fase inicial: entornos y cierre de línea base | 94,9 | 237,2 | 15 % |
| 4 | Incremento 1: construcción | 110,7 | 347,9 | 22 % |
| 5 | Incremento 1: construcción | 110,7 | 458,6 | 29 % |
| 6 | Incremento 1: construcción | 110,7 | 569,3 | 36 % |
| 7 | Incremento 1: integración y pruebas | 110,7 | 680,0 | 43 % |
| 8 | Incremento 2: construcción | 110,7 | 790,7 | 50 % |
| 9 | Incremento 2: construcción | 110,7 | 901,4 | 57 % |
| 10 | Incremento 2: integración y pruebas | 94,9 | 996,3 | 63 % |
| 11 | Incremento 3: construcción | 94,9 | 1 091,2 | 69 % |
| 12 | Incremento 3: construcción | 94,9 | 1 186,1 | 75 % |
| 13 | Incremento 3: construcción | 94,9 | 1 281,0 | 81 % |
| 14 | Incremento 3: integración y pruebas | 79,1 | 1 360,1 | 86 % |
| 15 | Incremento 4: construcción | 79,1 | 1 439,1 | 91 % |
| 16 | Incremento 4: integración y pruebas | 63,3 | 1 502,4 | 95 % |
| 17 | Calificación del sistema | 47,4 | 1 549,8 | 98 % |
| 18 | Transición y cierre | 31,6 | 1 581,5 | 100 % |

<!--gráfico de la curva S -->
<img width="1650" height="900" alt="curva s" src="https://github.com/user-attachments/assets/8ec37ca7-fa35-4012-a467-e336fec9c0c5" />

---

## Resumen y conclusión del trabajo práctico en GitHub Projects

- **Hitos (Milestones):** 7, que corresponden a los paquetes de nivel 2 de la EDT (`04b`), con 1.1 y 1.2 agrupados en el primero: H1 gestión, requisitos y arquitectura base; H2 a H5 los cuatro incrementos; H6 pruebas de calificación; H7 transición.
- **Actividades:** 18 issues `[ACT-01]` a `[ACT-18]` (label `actividad`), una por cada paquete de nivel 3 de la EDT, con responsable (P1 a P5), predecesoras y fechas de inicio y fin en la vista Roadmap.
- **Estimación PERT:** cada actividad tiene tiempo optimista, más probable y pesimista, y su duración esperada es tₑ = (O + 4M + P) / 6.
- **Ruta crítica:** ACT-04 → 05 → 06 → 07 → 08 → 09 → 10 → 11 → 12 → 13 → 14 → 16 → 17 → 18, con **376,2 días hábiles (75,2 semanas)**. ACT-15 es casi crítica (holgura de 2,3 días).
- **Plazo:** el contrato fija 390 días hábiles (78 semanas); queda un colchón de 13,8 días y una probabilidad de 85,4 % de terminar a tiempo.
- **Coherencia con el ciclo de vida (`04c`):** la fase inicial termina hacia el mes 2,9; el Incremento 1 hacia el 6,8; el 2 hacia el 9,7; el 3 hacia el 13,7; el 4 hacia el 15,6; y la calificación y la transición hacia el 17,4. Cada fase cabe en su ventana de meses.
- **Conclusión:** el horizonte de 18 meses es viable si se protege la arquitectura base en el primer trimestre y se aplican las mitigaciones de `[RSG-01]` (simuladores de las interfaces externas) y `[RSG-08]` (dos iteraciones internas en el Incremento 3), para que un retraso técnico no desplace la entrega final.
