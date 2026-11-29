# Paso 2.3 — Necesidades de los Interesados

> **[EXT-A]** y **[EXT-B]** marcan lo que proviene de las extensiones del
> equipo definidas en [[01-Extension-Modelo-Verbal]] (A: modo sin conexión,
> B: auditoría y trazabilidad). Lo que no tiene marca proviene del
> enunciado original.

_Derivadas de los actores y las necesidades de negocio: qué necesita
cada actor para que se cumpla la necesidad de negocio._

| ID | Interesado | Necesidad | Relacionada con (necesidad de negocio) |
|---|---|---|---|
| NI-01 | Operador de campo | Ver rápidamente un mapa con rutas, tropas y zonas de riesgo, aun con poco tiempo. | N-2, N-3 |
| NI-02 | Operador de campo | Recibir alertas oportunas cuando cambia el entorno. | N-2, N-5 |
| NI-03 | Operador de campo | Comunicarse con otras unidades desde la misma plataforma. | N-4 |
| NI-04 | Operador de campo | Usar el sistema en móvil o tableta, con una interfaz que entienda sin entrenamiento extenso. | N-2 |
| NI-05 | Operador de campo | Seguir consultando y registrando datos aunque pierda la conexión. **[EXT-A]** | N-8 |
| NI-06 | Administrador | Actualizar la base de datos geoespacial de forma sencilla y confiable. | N-1 |
| NI-07 | Administrador | Gestionar usuarios y permisos según su rol. | N-6 |
| NI-08 | Administrador | Resolver los conflictos de datos al sincronizar. **[EXT-A]** | N-8 |
| NI-09 | Analista de inteligencia | Analizar patrones y tendencias a partir de todos los datos recolectados. | N-1, N-3 |
| NI-10 | Analista de inteligencia | Generar informes que puedan compartirse. | N-2, N-4 |
| NI-11 | Comandante / planificador | Planificar operaciones con una visión integrada del terreno. | N-3 |
| NI-12 | Comandante / planificador | Monitorear las áreas sensibles en tiempo real. | N-5 |
| NI-13 | Soporte técnico | Mantener y escalar el sistema sin interrumpir operaciones. | N-7 |
| NI-14 | Auditor de seguridad | Tener registro de quién consulta o modifica la información sensible. **[EXT-B]** | N-6, N-9 |
| NI-15 | Auditor de seguridad | Consultar y filtrar esos registros para investigar. **[EXT-B]** | N-9 |
| NI-16 | Auditor de seguridad | Ser alertado cuando haya patrones de uso inusuales. **[EXT-B]** | N-6, N-9 |
| NI-17 | Auditor de seguridad | Que los registros generados sin conexión lleguen completos y sin alteración. **[EXT-A + EXT-B]** | N-8, N-9 |

> Los requisitos funcionales y no funcionales (desglose de estas
> necesidades) se gestionan como **Issues**: cada módulo es un issue padre
> (`tipo:modulo`) y sus requisitos son sub-issues (`tipo:funcional` /
> `tipo:no-funcional`). Se listan, agrupados por módulo, en la vista
> "Registro de Requisitos" del GitHub Project — no en esta página.