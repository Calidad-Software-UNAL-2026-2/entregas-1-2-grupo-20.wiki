# Entrega 2 · Paso 1a — Selección de características de calidad de producto

> **Tipo de documento:** página de trabajo del equipo. Complete la tabla de la sección 1 en esta misma página. La caracterización y las medidas de cada característica seleccionada **no** van aquí: se registran como issues `[CAR-XX]` y `[MED-XX]` (sección 2).

---

## 1. Selección (ISO/IEC 25010:2011)

Se seleccionan **tres (3) características prioritarias** —**Eficiencia de desempeño**, **Fiabilidad** y **Seguridad**— por concentrar los riesgos técnicos de mayor impacto en operaciones de defensa y las dos extensiones críticas del sistema (`[EXT-A]` operación sin conexión y `[EXT-B]` auditoría inmutable). Las cinco características restantes se excluyen de la medición intensiva bajo ISO/IEC 25023 en esta iteración, ubicando explícitamente cada uno de los 12 RNF de la Entrega 1 (`#49` a `#60`) en su característica correspondiente según la norma.

| Característica | ¿Se incluye? (Sí / No) | Justificación | Issue `[CAR-XX]` |
|---|---|---|---|
| **Adecuación funcional** | **No** | No cuenta con RNF dedicados en la línea base de la Entrega 1; su cumplimiento se controla mediante los criterios de aceptación de los 37 RF (`MOD-01` a `MOD-09`) y las pruebas funcionales de cierre de cada incremento (`H2` a `H5`), por lo que no constituye el cuello de botella de calidad prioritario frente a desempeño, fiabilidad y seguridad. | N/A |
| **Eficiencia de desempeño** | **Sí** | Crítica para la toma de decisiones tácticas en tiempo real bajo alta demanda. Se apoya en `#49` (`[RNF-01]`, tiempo de respuesta cartográfica `< 2 s` en el 95 % de las consultas), `#50` (`[RNF-02]`, concurrencia de `10 000` usuarios simultáneos) y la componente temporal de `#52` (`[RNF-04]`, sincronización `< 60 s` para paquetes `≤ 50 MB`), además de abordar la necesidad implícita de límite de memoria RAM en dispositivos móviles con caché offline (`[EXT-A]`) y mitigar los riesgos `#62` (`[RSG-02]`) y `#66` (`[RSG-06]`). | `[CAR-01]` (#XX) |
| **Compatibilidad** | **No** | Agrupa `#59` (`[RNF-11]`, interoperabilidad mediante estándares abiertos OGC: WMS, WMTS, WFS y GeoJSON) y se vincula a `#61` (`[RSG-01]`) y `#70` (`[RSG-10]`). Se excluye de la medición intensiva ISO/IEC 25023 porque su cumplimiento se verifica mediante conformidad de contratos de interfaz y pruebas de integración con adaptadores/simuladores en `H2` y `H3`. | N/A |
| **Usabilidad** | **No** | Agrupa `#56` (`[RNF-08]`, puntaje `SUS ≥ 75` en campo) y `#57` (`[RNF-09]`, accesibilidad `WCAG 2.1 nivel AA`), vinculados a `#69` (`[RSG-09]`). Se excluye del plan prioritario de medidas en esta fase porque su evaluación requiere un piloto con usuarios representativos concentrado al cierre (`H6`, `#86` `[ACT-16]`), mientras que las características incluidas deben medirse desde los primeros incrementos para prevenir retrabajo arquitectónico. | N/A |
| **Fiabilidad** | **Sí** | Indispensable para asegurar continuidad operativa en zonas de defensa con conectividad intermitente o nula. Se sustenta en `#51` (`[RNF-03]`, disponibilidad operativa `≥ 99,9 %`) y `#52` (`[RNF-04]`, operación sin conexión `[EXT-A]` y recuperación con `0` datos perdidos al reconectar), incorporando además la necesidad implícita de tiempo medio entre fallos (`MTBF ≥ 168 h`) en operaciones continuas y mitigando los riesgos `#63` (`[RSG-03]`) y `#70` (`[RSG-10]`). | `[CAR-02]` (#XX) |
| **Seguridad** | **Sí** | Característica más sensible del dominio de defensa nacional por el manejo de información militar clasificada. Se apoya en `#53` (`[RNF-05]`, autenticación `2FA` obligatoria para el `100 %` de usuarios incluso sin red vía TOTP), `#54` (`[RNF-06]`, cifrado en tránsito y en reposo) y `#55` (`[RNF-07]`, auditoría inmutable de solo anexado `[EXT-B]` con `0` registros alterables), sumando la necesidad implícita de firma digital para garantizar no repudio operativo y mitigando `#64` (`[RSG-04]`) y `#65` (`[RSG-05]`). | `[CAR-03]` (#XX) |
| **Mantenibilidad** | **No** | Agrupa `#60` (`[RNF-12]`, mantenibilidad y modularidad de la arquitectura). Se excluye como objetivo prioritario de medición ISO/IEC 25023 porque el mantenimiento evolutivo post-entrega quedó fuera de alcance en `04b` y la calidad interna del código se controla operativamente mediante revisiones por pares (*pull requests*) en cada incremento (`07e`). | N/A |
| **Portabilidad** | **No** | Agrupa `#58` (`[RNF-10]`, operación en navegadores modernos y dispositivos móviles/tabletas en campo). Se excluye de la selección prioritaria porque el entorno de despliegue está acotado (nube soberana en Colombia y dispositivos de prueba definidos) y su verificación es puntual durante las pruebas de compatibilidad de clientes y el piloto de `H6` (`#86` `[ACT-16]`). | N/A |

> **Nota sobre los nombres de la Entrega 1:** el formulario de RNF no usaba exactamente los nombres de la norma. Ubique cada RNF en la característica de la ISO/IEC 25010:2011 que corresponda.

## 2. Caracterización y medidas (en Issues)

Por cada característica incluida:

1. Cree un issue con el formulario **Característica de calidad** (`[CAR-XX]`): definición adaptada al dominio y necesidades o RNF que la motivan. Asigne al integrante responsable.
2. Cree **como mínimo dos (2)** medidas de la ISO/IEC 25023:2016 con el formulario **Medida de calidad de producto** (`[MED-XX] <Subcaracterística>: <nombre de la medida>`). Se recomienda que sean de subcaracterísticas distintas, aunque no es obligatorio.
3. Asocie cada medida a su característica como **sub-issue**. Se hace desde la medida, después de crearla: abra el issue `[MED-XX]` → en el panel derecho, **Relationships** → **Add parent** → busque el issue `[CAR-XX]` y selecciónelo.
4. Agregue a cada medida el label `origen:rnf` o `origen:implicita`.

Mínimo esperado: **3 características y 6 medidas en total**. Las necesidades implícitas **no modifican** la línea base de requisitos de la Entrega 1: se registran como tales (con el label `origen:implicita`) y muestran qué faltó en el levantamiento de requisitos.

## 3. Vista "Plan de Medición" del Project

El equipo docente ya agregó al Project del equipo la vista **Plan de Medición** (una tabla filtrada por `label:"tipo:medida-producto"`, con la columna *Labels* visible). Falta un ajuste que debe hacer el equipo, **una sola vez**:

1. Abra el Project del equipo y seleccione la pestaña **Plan de Medición**.
2. Abra el menú de la vista (la flecha junto al nombre de la pestaña) → **Group by** → **Parent issue**.
3. Pulse **Save** para guardar la vista.

Así se ven todas las medidas agrupadas bajo su característica, y se distingue a simple vista cuáles provienen de un RNF y cuáles son necesidades implícitas. Una medida que aparece en el grupo *No Parent issue* aún no se ha asociado a su característica.
