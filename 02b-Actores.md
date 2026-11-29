# Paso 2.1 — Actores

> **[EXT-A]** y **[EXT-B]** marcan lo que proviene de las extensiones del
> equipo definidas en [[01-Extension-Modelo-Verbal]] (A: modo sin conexión,
> B: auditoría y trazabilidad). Lo que no tiene marca proviene del
> enunciado original.

_Identificar los actores/roles mencionados o inferibles del modelo verbal
y de la extensión del Paso 1._

| Actor/Rol | Descripción | Mencionado explícitamente / Inferido |
|---|---|---|
| Operador de campo | Personal militar en terreno. Consulta mapas en tiempo real, superpone rutas, ubicaciones de tropas y zonas de riesgo, y recibe alertas. Trabaja con poco tiempo y en condiciones difíciles. **[EXT-A]** A veces opera sin cobertura de red. | Mencionado explícitamente |
| Administrador del sistema | Actualiza la base de datos geoespacial y gestiona usuarios. **[EXT-A]** También resuelve los conflictos de sincronización. | Mencionado explícitamente |
| Analista de inteligencia | Estudia patrones y tendencias a partir de los datos recolectados y genera informes. | Mencionado explícitamente |
| Comandante / planificador de operaciones | Planifica operaciones, define zonas sensibles y coordina a las unidades. El enunciado habla de planificar y coordinar, pero no dice quién lo hace. | Inferido |
| Soporte técnico y mantenimiento | Opera, mantiene y escala el sistema. Se infiere de la exigencia de escalabilidad y mantenimiento a largo plazo. | Inferido |
| Auditor de seguridad | **[EXT-B]** Consulta los registros de acceso a información sensible y recibe alertas de uso inusual. | Inferido (extensión del equipo) |
| Sistemas de defensa existentes | Sistemas con los que la plataforma debe integrarse. | Mencionado explícitamente |
| Proveedor de cartografía e imágenes | Fuente de mapas base e información geográfica. | Inferido |
| Servicio de notificaciones | Entrega las alertas a los dispositivos. | Inferido |
| Servicio de posicionamiento (GPS) | Provee la ubicación de tropas y dispositivos. | Inferido |