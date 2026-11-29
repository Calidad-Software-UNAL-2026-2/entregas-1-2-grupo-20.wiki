# Paso 2.5 — Requisitos de Interfaz

> **[EXT-A]** y **[EXT-B]** marcan lo que proviene de las extensiones del
> equipo definidas en [[01-Extension-Modelo-Verbal]] (A: modo sin conexión,
> B: auditoría y trazabilidad). Lo que no tiene marca proviene del
> enunciado original.

_Interacciones con otros sistemas o servicios mencionados o inferidos
(APIs, pasarelas de pago, servicios de notificación, etc.)._

| Sistema/Servicio externo | Tipo de interacción | Justificación/Origen |
|---|---|---|
| Sistemas de defensa existentes | Intercambio de datos operativos y geoespaciales, en ambos sentidos. | Enunciado: la solución debe integrarse a sistemas existentes. Los sistemas concretos se definirán con el cliente. |
| Proveedor de cartografía e imágenes | Recepción de mapas base e imágenes. | Inferido: el sistema necesita una fuente de cartografía. Si es público o privado se definirá con el cliente. |
| Servicio de notificaciones | Envío de alertas a los dispositivos de los operadores. | Enunciado: los operadores reciben alertas sobre cambios en el entorno. |
| Servicio de posicionamiento (GPS) | Recepción de coordenadas de dispositivos y tropas. | Enunciado: el mapa muestra la ubicación de tropas. |
| Proveedor de identidad y segundo factor | Verificación de credenciales y del segundo factor de autenticación. El segundo factor debe poder usarse sin conexión. **[EXT-A]** | Enunciado: autenticación de dos factores. |
| Sistema de monitoreo de seguridad existente | Envío de registros y alertas de auditoría. **[EXT-B]** | Inferido: la auditoría suele integrarse con herramientas de seguridad de la institución. Por definir con el cliente. |

Proveedores y protocolos concretos quedan pendientes de definir con el cliente.