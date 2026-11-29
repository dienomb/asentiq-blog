---
layout: default
---

## Ya disponible

Estas funciones están implementadas en Asentiq 0.11.0. Su uso depende del asistente y de los documentos y datos que aporte el gestor. Detalle de cada versión: [novedades](https://github.com/dienomb/asentiq/blob/main/CHANGELOG.md).

### Responder dudas con la norma citada

Explica qué plan contable puede usar una empresa, cuándo hay que auditar y cuáles son los plazos de las cuentas. También cubre reservas, dividendos, disolución por pérdidas, libros contables y libros registro de autónomos, con la ley y el artículo de cada regla. Si una pregunta corresponde a otra función de Asentiq, lo indica.

### Revisar asientos contables

Comprueba si el asiento cuadra, reconoce las cuentas del PGC de Pymes y busca el movimiento previsto en el plan. Si algo no encaja, avisa para que el gestor lo revise.

### Revisar lo que necesita el cierre

Con el balance o las cifras confirmadas, revisa modelos de cuentas, auditoría, disolución por pérdidas, reserva legal, límite del reparto y plazos. Identifica qué falta pedir al cliente y prepara un borrador de correo.

### Leer las cuentas anteriores

Comprueba citas y páginas, identifica cifras cuando su etiqueta, ejercicio y unidad son claros, y revisa los encabezados de la memoria. Los documentos cifrados, escaneados o ambiguos quedan pendientes de revisión.

### Preparar el cierre en una sola petición

Lee primero las cuentas anteriores y después revisa el cierre. Reúne el informe del gestor, las peticiones para el cliente y un solo borrador de correo. No envía mensajes ni presenta documentos.

### Estimar el Impuesto sobre Sociedades

A partir del resultado contable y de los ajustes confirmados, calcula la base imponible, las reservas aplicables, las bases negativas, el tipo, la cuota y los pagos a cuenta, y propone un asiento revisado con el PGC de Pymes. Solo pide los datos de financiación y capitalización cuando hacen falta. Los regímenes especiales, los grupos, las deducciones y el modelo 200 quedan para el gestor. Desde 0.5.0.

### Comprobar un plan de amortización

Compara cada amortización contabilizada con el máximo fiscal según el método confirmado, y tiene en cuenta activos usados, turnos, empresas de reducida dimensión y libertad de amortización. Muestra la diferencia fiscal y propone el asiento. Desde 0.6.0.

### Revisar el trimestre de un autónomo

Si el autónomo tributa en estimación directa simplificada, indica el trimestre y confirma si la actividad es empresarial o profesional. Aporta un archivo CSV por libro. Asentiq resume los ingresos, gastos y bienes de inversión, señala posibles duplicados y registros incompletos, y prepara un borrador de correo para pedir lo que falte.

Desde 0.7.0 también calcula el **rendimiento neto** con los gastos confirmados, seguros, suministros de la vivienda, manutención y amortización, aplicando los límites anuales. No prepara el modelo 130 ni la declaración anual.

### Consultar el calendario fiscal

Indica las fechas generales de presentación del IVA y de Sociedades para las obligaciones que confirme el gestor. Cada plazo cita la norma y señala qué queda por comprobar. Desde 0.8.0.

### Calcular recargos por presentar tarde

Estima el recargo por presentar fuera de plazo sin requerimiento previo, comprueba si cabe la reducción e indica desde cuándo hay intereses de demora. Desde 0.9.0.

### Informe de cierre de una SL

Reúne en un solo informe la revisión del cierre, la estimación de Sociedades y la revisión de amortizaciones. Desde 0.10.0.

### Calcular la prorrata definitiva del IVA

Calcula la prorrata definitiva, compara la deducción general y la especial, y revisa los asientos de ajuste con los datos confirmados. Desde 0.11.0.

### Responder siempre en español

Todas las funciones responden en español, aunque la pregunta llegue en otro idioma. La [guía para gestores](https://github.com/dienomb/asentiq/blob/main/docs/guia-gestores.md) explica cómo empezar en Claude, con cinco ejemplos por función. Desde 0.7.3.

### Usar Asentiq desde distintos clientes

Asentiq está disponible para Claude (app y Claude Code), Codex, Gemini CLI, GitHub Copilot, Cursor y clientes MCP. La conexión privada con ChatGPT está en pruebas y se limita a consultas generales y ejemplos inventados. [Consulta la guía para todos los clientes](como-usar-asentiq/).

## Lo que viene

Nuestra hoja de ruta, por orden de prioridad. Nada tiene fecha comprometida. Cada punto enlaza a su issue en el repositorio de Asentiq.

### Ahora: definir el mínimo útil para una gestoría

Queremos saber qué facturas reciben las gestorías, qué comprueban y a qué programa llevan los asientos. Ya se puede probar con datos ficticios el recorrido desde una factura Facturae hasta su asiento revisado y las comprobaciones del trimestre. El piloto profesional llega después de definir ese mínimo, verificarlo y preparar el acceso del gestor al paquete. [#37](https://github.com/dienomb/asentiq/issues/37) · [#47](https://github.com/dienomb/asentiq/issues/47)

### Decisión pendiente: complemento o aplicación propia

La elección depende de cómo trabajen las gestorías, qué instalación puedan usar y cómo deban tratarse los datos. Se decidirá con la información del trabajo previo al piloto. [#37](https://github.com/dienomb/asentiq/issues/37)

### Después: panel del cliente y asistente de consultas

Con las facturas contabilizadas llegan dos cosas:

- **Un panel** para que el cliente vea cómo va su negocio: ingresos, gastos y beneficio frente al año anterior, y los próximos pagos de impuestos.
- **Un asistente con IA** para las consultas del gestor («¿qué clientes tienen el margen bajando?») y del cliente («¿me puedo permitir contratar?»).

Las decisiones fiscales pasan siempre por el gestor. Se empezaría con un informe mensual en PDF, sin hosting. [#48](https://github.com/dienomb/asentiq/issues/48)

### Más adelante

- **Conciliación bancaria.** Explorar cómo cotejar movimientos del banco y apuntes contables, dejando las diferencias a revisión. [#49](https://github.com/dienomb/asentiq/issues/49)
- **Control horario.** Valorar si ayuda a un número suficiente de gestorías y qué parte del proceso resulta comprobable. [#50](https://github.com/dienomb/asentiq/issues/50)
- **Asociaciones y fundaciones** (RD 1491/2011). [#22](https://github.com/dienomb/asentiq/issues/22)
- **Alta de cliente por prevención del blanqueo**, cuando esté resuelto el uso con datos reales. [#24](https://github.com/dienomb/asentiq/issues/24)
- **Ideas:** modelos 130 y 303 completos, y nóminas con los textos laborales que ya tenemos.

## Validación {#validacion}

- **Pruebas automáticas:** todas las funciones tienen pruebas con ejemplos ficticios, que se ejecutan en cada cambio.
- **Preguntas nuevas:** con preguntas que no se usaron para ajustarlo, acierta el tema y la regla en 12 de cada 15.
- **Evaluaciones con asistentes reales:** ya hay una validación con un modelo real en Codex CLI; Claude Code tiene las pruebas preparadas.
- **Pendiente:** la revisión por un gestor real y las pruebas con exportaciones de programas contables. [#37](https://github.com/dienomb/asentiq/issues/37)
