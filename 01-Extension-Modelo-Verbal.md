# Paso 1 — Extensión del Modelo Verbal

> **Decisión del equipo:** las dos extensiones de esta página NO hacen
> parte del enunciado original. Son decisiones del equipo para completar
> vacíos que identificamos en el modelo verbal. En el resto del PMP se
> identifican con estas etiquetas:
>
> - **[EXT-A]** Modo de operación sin conexión
> - **[EXT-B]** Auditoría y trazabilidad de accesos

## Funcionalidad adicional propuesta por el equipo

### [EXT-A] Modo de operación sin conexión (decisión del equipo)

Se propone incorporar un modo de operación sin conexión que permita a los
operadores de campo consultar los mapas, rutas, ubicaciones de tropas y
zonas de riesgo que hayan sido previamente sincronizados en sus
dispositivos, e incluso registrar nueva información, como observaciones y
ubicaciones, cuando no dispongan temporalmente de conectividad. Una vez
restablecida la conexión, el sistema sincronizará automáticamente la
información pendiente y actualizará los datos disponibles. Si dos usuarios
modificaron la misma información durante la desconexión, el sistema
avisará al administrador para que resuelva el conflicto.

### [EXT-B] Auditoría y trazabilidad de accesos (decisión del equipo)

Se propone incorporar un registro automático de quién consultó, creó,
modificó o eliminó información geoespacial sensible, desde qué dispositivo
y en qué momento. Un auditor de seguridad podrá consultar estos registros,
filtrarlos por usuario, fecha o tipo de acción, y recibirá una alerta
cuando se detecten patrones de uso inusuales, como consultas masivas o
accesos fuera del horario habitual del usuario.

### Interacción entre [EXT-A] y [EXT-B]

Las dos extensiones se afectan entre sí: los accesos y modificaciones que
un operador realiza sin conexión también deben quedar en el registro de
auditoría, y ese registro debe sincronizarse completo y sin alteraciones al
recuperar la conexión. Por eso, durante la resolución de conflictos de
sincronización, los registros de auditoría se tratan como datos que no se
pueden modificar ni descartar.

## Requisito de calidad asociado

### [EXT-A] Disponibilidad y confiabilidad (decisión del equipo)

El sistema deberá permitir el acceso al 100 % de la información
geoespacial previamente sincronizada y almacenada localmente en el
dispositivo del operador durante los periodos sin conexión. Una vez
restablecida la conectividad, deberá completar la sincronización de la
información pendiente, sin pérdida de datos, en un tiempo máximo de 60
segundos, para un volumen de hasta 50 MB pendientes y una conexión de al
menos 1 Mbps. Este requisito corresponde a la característica de Fiabilidad
de la ISO/IEC 25010, en particular a su disponibilidad y recuperabilidad.

### [EXT-B] Seguridad y trazabilidad (decisión del equipo)

El 100 % de los accesos y modificaciones a datos clasificados deberá quedar
registrado, y los registros no podrán ser alterados ni eliminados por
ningún usuario, incluidos los administradores. Este requisito corresponde a
la característica de Seguridad de la ISO/IEC 25010, en particular a su
responsabilidad (trazabilidad de las acciones).

## Justificación de la decisión

### [EXT-A] Modo de operación sin conexión

El enunciado exige una disponibilidad del 99.9 % y plantea que la solución
debe estar lista para ser utilizada en el campo, pero no dice qué ocurre
cuando el operador pierde la conexión, algo habitual en zonas de
operación. Sin una respuesta a esto, la disponibilidad pedida solo sería
cierta en el servidor central y no en manos del usuario. Un modo sin
conexión mantiene el acceso a la información ya almacenada y permite la
continuidad de las operaciones. La sincronización automática, además,
mantiene actualizada la información disponible en el sistema.

### [EXT-B] Auditoría y trazabilidad de accesos

El enunciado pide autenticación de dos factores y cifrado para proteger la
información sensible, pero no dice cómo se sabrá quién consultó o modificó
esa información, ni cómo se detectaría un uso indebido por parte de un
usuario legítimo. En un entorno de defensa, proteger el acceso no basta:
también hay que poder rendir cuentas sobre lo ocurrido. El registro
automático y no alterable de los accesos permite investigar incidentes y
disuadir el uso indebido de datos clasificados.