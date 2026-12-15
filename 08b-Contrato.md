# Paso 8.3 — Contrato de Desarrollo de Software “GeoDefense”

_Seguir la forma y estructura explicada en clase. Adaptar cláusulas de alcance, penalizaciones y entregables a los riesgos y dominio ya identificados._

## Cláusulas

**CONTRATO DE DESARROLLO DE SOFTWARE “GEODEFENSE”**

Entre **Albeiro Espinosa Bedoya, Ph.D. Ms.C.** (Profesor Asociado, Facultad de Minas, Universidad Nacional de Colombia - Sede Medellín, Representante del Área de Adquisición), en adelante **EL CONTRATANTE**, y la **Consultora Grupo 20**, integrada mancomunadamente por sus cinco miembros:
- **Tomás Cardona Espejo (P1)** (Arquitecto de Software)
- **Juan Camilo Bastidas Alvarez (P2)** (Gerente de Proyecto)
- **Angel Sebastian Cuaran Cruz (P3)** (Líder de integraciones)
- **Jeison Steven Montilla Diaz (P4)** (Líder de Evaluación y Control)
- **Juan Sebastian Perez Coronado (P5)** (Líder de Verificación)

quienes actúan conjuntamente en calidad de **EL CONTRATISTA**, se celebra el presente contrato, que se rige por las siguientes cláusulas.

### Cláusula 1. Definiciones
**Incremento:** entrega funcional parcial del sistema. **Hito:** conjunto de actividades que concluye con una entrega verificable y un pago. **Requisitos no funcionales (RNF):** umbrales de calidad medibles del PMP. **Línea base:** versión aprobada de alcance, cronograma y presupuesto. **Información sensible:** datos operativos y geoespaciales del Contratante. **PMP:** Plan de Gestión del Proyecto (`08a-PMP`).

### Cláusula 2. Objeto
El Contratista diseñará, construirá, probará, desplegará y transferirá al Contratante el sistema de información geoespacial para defensa “GeoDefense”, en los términos del PMP y de sus anexos.

### Cláusula 3. Alcance
**3.1 Incluye:** los nueve módulos del sistema (`MOD-00` a `MOD-08`) con sus 37 requisitos funcionales; los 12 requisitos no funcionales; el modo de operación sin conexión con sincronización (`[EXT-A]`) y la auditoría y trazabilidad de accesos (`[EXT-B]`); las interfaces con cartografía, posicionamiento, notificaciones, identidad y sistemas de defensa existentes mediante estándares abiertos (OGC, WMS/WMTS); las pruebas de calificación; el despliegue en producción; la capacitación y la documentación.
**3.2 No incluye:** operación y mantenimiento posteriores al período de garantía; adquisición de dispositivos móviles, tabletas o infraestructura de comunicaciones en campo; producción de cartografía, imágenes o información de inteligencia; comunicación por voz, radio o video; análisis predictivo o inteligencia artificial; adaptadores a sistemas propietarios que el Contratante no haya definido por escrito; y procesos formales de acreditación de seguridad ante autoridades externas.

### Cláusula 4. Entregables, hitos, calendario y presupuesto por hito
El trabajo se entrega por hitos. Las fechas parten del acta de inicio del 31 de mayo de 2027 y el valor contractual total de **COP 1 653,40 millones** se desglosa monetariamente por cada entrega según la siguiente tabla:

| Hito | Entregable Principal | Fecha Límite | % Pago | Valor del Hito (COP) |
|---|---|---|---|---|
| **H0** | Anticipo a la firma y Acta de Inicio del proyecto | 31/05/2027 | 10 % | COP 165.340.000 |
| **H1** | PMP aprobado (`08a-PMP`); registro inicial de riesgos (`05a`); plan de calidad y medición con KPI; línea base de requisitos (`02b`–`02e`); arquitectura base y entornos. | 27/08/2027 | 10 % | COP 165.340.000 |
| **H2** | Incremento 1: usuarios con segundo factor (2FA), mapas y capas, auditoría base (`MOD-01`, `MOD-02`) | 24/12/2027 | 20 % | COP 330.680.000 |
| **H3** | Incremento 2: datos geoespaciales, alertas y comunicación entre unidades (`MOD-03`, `MOD-04`) | 24/03/2028 | 15 % | COP 248.010.000 |
| **H4** | Incremento 3: modo sin conexión con sincronización, planificación de operaciones y sincronización de auditoría (`MOD-05`, `MOD-06`, `MOD-08`) | 21/07/2028 | 20 % | COP 330.680.000 |
| **H5** | Incremento 4: análisis e informes (`MOD-07`) | 15/09/2028 | 10 % | COP 165.340.000 |
| **H6** | Pruebas de calificación del sistema (V&V completo) | 06/10/2028 | 5 % | COP 82.670.000 |
| **H7** | Despliegue en producción, manuales, capacitación y acta de aceptación final | 10/11/2028 | 10 % | COP 165.340.000 |
| **TOTAL** | **Proyecto completo GeoDefense (18 meses / 390 días hábiles)** | — | **100 %** | **COP 1.653.400.000** |

El plazo total es de 18 meses (390 días hábiles). La ruta crítica planificada dura 75,2 semanas y deja un colchón de 13,8 días hábiles frente al plazo.

### Cláusula 5. Valor y estructura financiera del contrato
**5.1** El valor total del contrato es de **COP 1 653,40 millones** (más IVA si aplica), bajo la modalidad de **precio fijo por hitos**.
**5.2 Desglose presupuestal:** El precio contractual comprende:
- **Costo Directo:** COP 1 437,70 millones (Mano de obra 1.798 personas-día P1–P5, infraestructura en la nube, cartografía, dispositivos de prueba y auditoría externa).
- **Reserva de Contingencia:** COP 143,80 millones (10 % del costo directo para mitigación de riesgos conocidos `[RSG-01]` a `[RSG-08]`).
- **Reserva de Gestión:** COP 71,90 millones (5 % del costo directo para imprevistos no identificados).
**5.3** El pago de cada hito procede dentro de los 30 días calendario siguientes a la firma del acta de aceptación correspondiente.

### Cláusula 6. Obligaciones de los Contratistas
Los integrantes de EL CONTRATISTA se obligan a: ejecutar el proyecto conforme al PMP; entregar un informe de estado semanal y revisar cada hito con el Contratante; mantener actualizado el registro de riesgos y comunicar de inmediato los que se materialicen; cumplir los umbrales de calidad de la Cláusula 9; proteger la información del Contratante (Cláusula 13); y capacitar a los usuarios.

### Cláusula 7. Obligaciones del Contratante
Para que el cronograma sea cumplible, el Contratante se obliga a:
a) **Definir por escrito las interfaces** con los sistemas de defensa existentes (protocolos, esquemas de datos y entorno de pruebas) a más tardar al finalizar el hito H1.
b) **Validar los parámetros operativos** que el enunciado deja abiertos (vigencia de las capas, umbrales de actividad inusual y dispositivos soportados) dentro de los 10 días hábiles siguientes a la solicitud del Contratista al cierre de cada incremento.
c) **Participar** en las revisiones de cada incremento y designar un interlocutor con autoridad para decidir.
d) **Entregar datos sintéticos o desclasificados** para las pruebas; el Contratista no tendrá acceso a información real clasificada.
e) **Aprobar los proveedores** de cartografía e imágenes, y facilitar el acceso a los servicios externos necesarios.
f) **Pagar** los hitos según la tabla de la Cláusula 4 y los plazos de la Cláusula 5.

### Cláusula 8. Gobernanza
Las decisiones de alcance, cronograma y presupuesto se toman en el comité de seguimiento, conformado por un delegado del Contratante y el gerente de proyecto del Contratista (Juan Camilo Bastidas Alvarez). Se reúne al cierre de cada hito y cuando lo pida cualquiera de las partes.

### Cláusula 9. Criterios de aceptación
**9.1** Cada hito se acepta si sus requisitos funcionales cumplen sus criterios de aceptación y los requisitos no funcionales aplicables alcanzan estos umbrales:
- Carga de mapas y datos críticos: menos de 2 s en el 95 % de las consultas (`RNF-01`).
- Concurrencia: 10 000 usuarios simultáneos sin superar el umbral anterior (`RNF-02`).
- Disponibilidad: mayor o igual a 99,9 % mensual (`RNF-03`).
- Sincronización sin conexión: 0 datos perdidos y menos de 60 s para paquetes de hasta 50 MB (`RNF-04`).
- Autenticación: segundo factor obligatorio para el 100 % de los usuarios (`RNF-06`).
- Trazabilidad: 100 % de los accesos registrados y 0 registros alterables (`RNF-07`).
- Usabilidad: SUS mayor o igual a 75 (`RNF-09`). Accesibilidad: WCAG 2.1 nivel AA (`RNF-10`).
**9.2** El Contratante dispone de **10 días hábiles** para aceptar o formular observaciones por escrito. Si no responde en ese plazo, el Contratista envía un segundo aviso; si no hay respuesta en 5 días hábiles adicionales, el hito se entiende aceptado.
**9.3** Las observaciones válidas se corrigen sin costo dentro de los 20 días hábiles siguientes, y el hito se somete de nuevo a aceptación.

### Cláusula 10. Gestión de cambios de alcance
**10.1** Todo cambio se solicita por escrito, indicando su motivo. El Contratista lo evalúa en 10 días hábiles y presenta su impacto en costo, plazo y riesgos.
**10.2** Ningún cambio se ejecuta sin aprobación escrita de ambas partes. Los cambios aprobados se incorporan a la línea base y al PMP.
**10.3** Los cambios menores, de efecto inferior al 5 % del esfuerzo del hito, se absorben con la reserva de contingencia. Si los cambios acumulados superan el 5 % del esfuerzo total, se renegocian plazo y precio.
**10.4** Los ajustes de valor de los parámetros operativos de la Cláusula 7(b) no son cambio de alcance, siempre que no requieran desarrollar funciones nuevas.

### Cláusula 11. Garantía y soporte
El Contratista corrige sin costo los defectos que incumplan los requisitos aceptados durante **3 meses** contados desde la aceptación final. Excluye los defectos causados por modificaciones hechas por terceros o por uso fuera de las condiciones documentadas. El mantenimiento posterior se contrata aparte.

### Cláusula 12. Penalizaciones y compensaciones
**12.1 Mora del Contratista.** Por retraso en un hito imputable al Contratista: 0,5 % del valor de ese hito por cada semana de retraso, con un tope del 10 % del valor del hito.
**12.2 Incumplimiento de calidad.** Si en la calificación (H6) algún requisito no funcional no alcanza su umbral, el Contratista lo corrige en 20 días hábiles sin costo. Si persiste, se retiene el 50 % del pago del hito hasta su corrección.
**12.3 Disponibilidad durante la garantía.** Si la disponibilidad mensual es inferior a 99,9 %, se aplica un crédito del 2 % del valor de H7 por cada 0,1 punto porcentual por debajo, con tope del 10 %, salvo causas ajenas al Contratista.
**12.4 Mora del Contratante.** El retraso del Contratante en entregar las definiciones de la Cláusula 7 o en responder una aceptación extiende el plazo del hito por el tiempo equivalente, sin penalización para el Contratista. Si supera 30 días, el Contratista puede renegociar el calendario y reajustar los costos adicionales demostrables.
**12.5** El total de penalizaciones no excede el 10 % del valor del contrato.

### Cláusula 13. Seguridad, confidencialidad y protección de datos
El Contratista guarda reserva sobre la información del Contratante durante el contrato y cinco años después, la usa solo para este objeto y no la divulga. Cumple la Ley 1581 de 2012 en lo que aplique a datos personales de los usuarios. Los datos del sistema se alojan en infraestructura con centros de datos en Colombia. Un incidente de seguridad se notifica al Contratante en un máximo de 24 horas. El Contratista no accede a información real clasificada; las pruebas usan datos sintéticos.

### Cláusula 14. Propiedad intelectual
El software desarrollado específicamente para este contrato es de propiedad del Contratante desde el pago final. Los componentes de terceros o de código abierto conservan su licencia. El Contratista conserva sus herramientas, plantillas y conocimientos preexistentes, y recibe licencia para usar el aprendizaje general del proyecto sin revelar información confidencial.

### Cláusula 15. Proveedores y terceros
El Contratista selecciona los proveedores de nube, cartografía, notificaciones e identidad entre los aprobados por el Contratante, y exige soporte de estándares abiertos y acuerdos de nivel de servicio. Si un proveedor externo no está disponible por causas ajenas al Contratista, este aplica el plan de contingencia (caché local de cartografía) sin que se genere penalización, y las partes acuerdan los ajustes necesarios de plazo.

### Cláusula 16. Riesgos, fuerza mayor y caso fortuito
El registro de riesgos del PMP (`05a`) es la referencia de las partes. Se excluyen de penalización los hechos de fuerza mayor o caso fortuito, tales como desastres naturales, conflictos armados que impidan el acceso a los sitios, fallas generalizadas del proveedor de nube o ataques informáticos que superen los controles pactados. La parte afectada lo notifica por escrito en 5 días hábiles y las partes ajustan el calendario.

### Cláusula 17. Incumplimiento y terminación
**17.1** El contrato termina: por cumplimiento; por mutuo acuerdo; por incumplimiento grave de una parte que no se subsane en 30 días tras requerimiento escrito; o por imposibilidad sobrevenida.
**17.2 Escenarios previstos.** a) *Interfaces no definidas a tiempo:* se pacta una integración inicial por intercambio de archivos estándar y el adaptador específico se tramita como cambio de alcance. b) *Cambio sustancial de requisitos:* se aplica la Cláusula 10. c) *Retraso del Incremento 3 (el de mayor complejidad técnica):* el Contratista aplica las medidas de contingencia previstas en el PMP (`[RSG-08]`) y el Contratante no puede exigir penalización si el retraso es menor a 2 semanas y no desplaza la calificación. d) *Retiro del Contratante:* se pagan los hitos aceptados y el trabajo en curso hasta la fecha.
**17.3** Al terminar, el Contratista entrega el código, la documentación y los datos del trabajo realizado hasta ese momento.

### Cláusula 18. Solución de controversias
Las diferencias se tratan primero en el comité de seguimiento (10 días hábiles), luego mediante conciliación y, si no se resuelven, ante la jurisdicción ordinaria competente.

### Cláusula 19. Disposiciones generales
El presente contrato se rige por la legislación colombiana. Sus anexos son: el PMP (`08a-PMP`), la especificación de requisitos (`02b`–`02e`), el registro de riesgos (`05a`) y el cronograma y presupuesto (`06a`–`06b`). Cualquier modificación debe constar por escrito. Las partes no pueden ceder el contrato sin autorización escrita de la otra.

---

**Firmas y Aceptación Formal:**

EL CONTRATANTE:

_________________________________________  
**Albeiro Espinosa Bedoya, Ph.D. Ms.C.**  
Profesor Asociado, Facultad de Minas  
Universidad Nacional de Colombia (Sede Medellín)  
*Representante del Área de Adquisición*  

EL CONTRATISTA (Consultora Grupo 20):

_________________________________________  
**Tomás Cardona Espejo (P1)**
*Arquitecto de Software*  

_________________________________________  
**Juan Camilo Bastidas Alvarez (P2)**  
*Gerente de Proyecto*  

_________________________________________  
**Angel Sebastian Cuaran Cruz (P3)**
*Líder de integraciones*  

_________________________________________  
**Jeison Steven Montilla Diaz (P4)**  
*Líder de Evaluación y Control*  

_________________________________________  
**Juan Sebastian Perez Coronado (P5)**  
*Líder de Verificación*  

Fecha: 31 de mayo de 2027
