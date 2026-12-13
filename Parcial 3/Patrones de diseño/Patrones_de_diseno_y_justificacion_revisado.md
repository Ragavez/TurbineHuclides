# Patrones de diseño y justificación

*Sistema interno de facturación y cobros de TurbineH*

Los cinco patrones se aplican al ciclo de vida de las suscripciones, el cálculo de impuestos, los avisos, la creación de facturas y el acceso a los servicios de la aplicación.

## 1. State · Estado de la suscripción

Las operaciones disponibles cambian según el estado de la suscripción. Suscripcion delega en EstadoSuscripcion las operaciones de activación, pausa, reactivación y baja. Las clases Pendiente, Activa, Pausada y Cancelada concretan las transiciones válidas y si el contrato es facturable en una fecha.

Una suscripción activa se puede pausar. Una pausada se puede reactivar. Una cancelada rechaza la reactivación. Si se registra una baja futura, se guarda la fecha efectiva y se conserva la situación previa hasta entonces. Una suscripción pausada sigue sin facturar mientras espera la baja. A partir de la fecha efectiva cesan las nuevas cuotas y continúa el seguimiento de las facturas pendientes.

Este diseño concentra las reglas de transición en los estados y mantiene la fecha de baja dentro de la suscripción. Da soporte a la pausa y a la baja comercial de los casos de uso CU-06 y CU-07.

## 2. Strategy · Cálculo de impuestos

Las reglas de cálculo pueden variar según los datos fiscales de la operación. Factura delega el cálculo en EstrategiaCalculoImpuestos. ImpuestosNacionales e ImpuestosInternacionales representan dos implementaciones posibles de la misma operación.

ServicioFacturacion recurre a SelectorEstrategiaImpuestos antes de emitir. El selector aplica la configuración fiscal vigente considerando los datos del emisor, el destinatario y la fecha. La estrategia calcula con Decimal y los importes de la factura se fijan al emitirla. Si posteriormente cambia una regla, la factura histórica conserva sus importes.

La separación permite incorporar reglas de cálculo adicionales sin trasladar sus detalles a Factura. Las operaciones nacionales e internacionales son dos variantes del diseño y sus reglas concretas se determinan mediante la configuración del proyecto.

## 3. Observer · Avisos y notificaciones

La emisión de una factura, un cobro y un cambio de estado pueden tener consecuencias en otros módulos. Los servicios publican un EventoDominio después de guardar la operación. PublicadorEventosDominio implementa SujetoObservable y distribuye el evento a los observadores registrados para ese tipo.

GestorAvisos crea los avisos que correspondan dentro de la aplicación y NotificadorEmail atiende los eventos previstos para correo, como la emisión de una factura. Un cobro dudoso queda marcado para revisión interna. Cada observador reacciona al evento que le corresponde y el correo se gestiona después del registro de la operación.

## 4. Factory Method · Creación de facturas

Las facturas ordinarias y rectificativas comparten datos, pero requieren comprobaciones de creación diferentes. CreadorFactura.prepararFactura() valida los datos comunes y delega la construcción en el método protegido crearFactura().

CreadorFacturaOrdinaria construye una FacturaOrdinaria. CreadorFacturaRectificativa construye una FacturaRectificativa y exige una factura original y un motivo de rectificación. Cada rectificativa referencia una única factura original. Una factura original puede tener varias rectificativas.

DatosCreacionFactura contiene el cliente, la suscripción cuando procede, el tipo de emisión, las líneas, la moneda y los datos específicos de una rectificación. ServicioFacturacion usa el creador adecuado y coordina la emisión, que incluye la asignación del número y el registro de los importes. La creación del documento y su emisión son pasos distintos.

## 5. Facade · Acceso a los servicios

ControladorWeb utiliza SistemaFacade como punto de entrada para operaciones como registrar un cliente, emitir una factura, registrar un cobro o resolver una solicitud. La fachada delega en los servicios de gestión comercial, facturación y cobros que aparecen como módulos en la arquitectura.

ServicioGestionComercial coordina los cambios de suscripción y las decisiones sobre solicitudes. ServicioFacturacion coordina la creación de facturas y el cálculo de impuestos. ServicioCobros registra los movimientos y aplica las comprobaciones correspondientes. Estos servicios publican los eventos con los que se generan avisos y notificaciones.

La fachada permite que el controlador invoque una operación del sistema manteniendo privadas las dependencias entre los servicios, las entidades, los creadores y los observadores.

## Ejemplo de colaboración · Emitir una factura

ControladorWeb pide la operación a SistemaFacade, que delega en ServicioFacturacion. El creador correspondiente prepara el documento y el servicio selecciona la estrategia de cálculo aplicable. Tras la emisión y el guardado, el servicio publica FACTURA_EMITIDA para que los observadores registrados gestionen sus avisos o el correo.
