@startuml Turbine_clases_patrones_con_adapter
scale max 3600*3200

top to bottom direction

' Configuración general
skinparam backgroundColor #FFFFFF
skinparam defaultFontName SansSerif
skinparam defaultFontSize 11
skinparam classAttributeIconSize 0
skinparam shadowing false
skinparam roundcorner 4

' Reducir dimensiones y espacios
skinparam minClassWidth 135
skinparam nodesep 30
skinparam ranksep 45
skinparam linetype polyline

' Estilo de las clases
skinparam class {
  BackgroundColor #F7FAFC
  HeaderBackgroundColor #DFEAF2
  BorderColor #40566F
  ArrowColor #526D82
  FontColor #183B56
}

hide circle
hide empty methods

' ==================================================
' FACADE
' ==================================================

package "Entrada y servicios de aplicación" {
  class ControladorWeb <<boundary>>
  class SistemaFacade <<Facade>> {
    +registrarCliente(cliente : Cliente) : void
    +crearSuscripcion(cliente : Cliente, suscripcion : Suscripcion) : Suscripcion
    +pausarSuscripcion(suscripcion : Suscripcion) : void
    +reactivarSuscripcion(suscripcion : Suscripcion) : void
    +registrarBaja(suscripcion : Suscripcion, fechaEfectiva : Date) : void
    +emitirFactura(datos : DatosCreacionFactura) : Factura
    +generarRectificativa(datos : DatosCreacionFactura) : Factura
    +registrarPago(pago : Pagos) : void
    +registrarMovimientosExternos(movimientos : List<MovimientoPagoNormalizado>) : void
    +resolverSolicitud(solicitud : Solicitud, aprobador : Usuario, decision : DecisionSolicitud, comentario : String [0..1]) : void
  }

  class ServicioGestionComercial {
    +registrarCliente(cliente : Cliente) : void
    +crearSuscripcion(cliente : Cliente, suscripcion : Suscripcion) : Suscripcion
    +pausarSuscripcion(suscripcion : Suscripcion) : void
    +reactivarSuscripcion(suscripcion : Suscripcion) : void
    +registrarBaja(suscripcion : Suscripcion, fechaEfectiva : Date) : void
    +hacerEfectivaBaja(suscripcion : Suscripcion, fecha : Date) : void
    +resolverSolicitud(solicitud : Solicitud, aprobador : Usuario, decision : DecisionSolicitud, comentario : String [0..1]) : void
  }

  class ServicioFacturacion {
    +emitirOrdinaria(datos : DatosCreacionFactura) : Factura
    +emitirRectificativa(datos : DatosCreacionFactura) : Factura
  }

  class ServicioCobros {
    +registrarPago(pago : Pagos) : void
    +registrarMovimientosExternos(movimientos : List<MovimientoPagoNormalizado>) : void
  }
}

' ==================================================
' USUARIOS
' ==================================================

package "Usuarios y gestión comercial" {
class Usuario {
  -idUsuario : UUID {id}
  -nombre : String
  -correoCorporativo : String
  -hashContrasena : String
  -permisos : String [0..*]
  -activo : Boolean
  -/bandejaTrabajo : ItemBandeja [0..*]
  --
  +verificarContrasena(contrasena : String) : Boolean
  +tienePermiso(permiso : String) : Boolean
  +consultarBandeja() : List<ItemBandeja>
}

class Admin {
  +cambiarPermisos(usuario : Usuario, permisos : List<String>) : void
  +asignarCliente(cliente : Cliente, responsable : Usuario) : void
}

class SuperAdmin {
  +configurarSistema(parametro : String, valor : String) : void
}

Usuario <|-- Admin
Admin <|-- SuperAdmin

' ==================================================
' CLIENTES
' ==================================================

class Cliente {
  -idCliente : UUID {id}
  -cuentaBancaria : String [0..1]
  -nombreComercial : String
  -razonSocial : String
  -identificadorFiscal : String
  -direccionFiscal : String
  -pais : String
  -contactos : Contacto [0..*]
  -moneda : String
  -estado : EstadoCliente
  --
  +actualizarDatos(datos : DatosFiscales) : void
  +cambiarEstado(estado : EstadoCliente) : void
  +anadirContacto(contacto : Contacto) : void
}

' ==================================================
' SUSCRIPCIONES
' ==================================================

class Suscripcion {
  -idSuscripcion : UUID {id}
  -plan : String
  -tarifaMensual : Decimal
  -moneda : String
  -condiciones : String
  -plazoPagoDias : Integer
  -fechaInicio : Date
  -fechaFin : Date [0..1]
  -fechaBajaEfectiva : Date [0..1]
  -documentosFirmados : String [0..*]
  --
  +calcularProrrateo(desde : Date, hasta : Date) : Decimal
  +pausar() : void
  +reactivar() : void
  +cancelar(fechaEfectiva : Date) : void
  +actualizarTarifa(tarifa : Decimal) : void
  +activar(fecha : Date) : void
  +hacerEfectivaBaja(fecha : Date) : void
  +esFacturable(fecha : Date) : Boolean
  ~cambiarEstado(nuevoEstado : EstadoSuscripcion) : void
}

}

package "State | Estado de la suscripción" {
  interface EstadoSuscripcion <<State>> {
    +activar(contexto : Suscripcion, fecha : Date) : void
    +pausar(contexto : Suscripcion) : void
    +reactivar(contexto : Suscripcion) : void
    +cancelar(contexto : Suscripcion, fechaEfectiva : Date) : void
    +hacerEfectivaBaja(contexto : Suscripcion, fecha : Date) : void
    +esFacturable(contexto : Suscripcion, fecha : Date) : Boolean
  }

  class EstadoSuscripcionPendiente
  class EstadoSuscripcionActiva
  class EstadoSuscripcionPausada
  class EstadoSuscripcionCancelada

  EstadoSuscripcion <|.. EstadoSuscripcionPendiente
  EstadoSuscripcion <|.. EstadoSuscripcionActiva
  EstadoSuscripcion <|.. EstadoSuscripcionPausada
  EstadoSuscripcion <|.. EstadoSuscripcionCancelada
}

Suscripcion "0..*" --> "1" EstadoSuscripcion : estado actual

' ==================================================
' FACTURAS
' ==================================================

package "Facturas y cobros" {
abstract class Factura {
  -idFactura : UUID {id}
  -serie : String [0..1]
  -numero : Integer [0..1]
  -tipoEmision : TipoEmision
  -fechaCreacion : DateTime
  -fechaEmision : Date [0..1]
  -fechaVencimiento : Date [0..1]
  -periodoDesde : Date [0..1]
  -periodoHasta : Date [0..1]
  -datosEmisor : DatosFiscales [0..1]
  -datosDestinatario : DatosFiscales [0..1]
  -lineas : LineaFactura [0..*]
  -baseImponible : Decimal
  -totalImpuestos : Decimal
  -importeTotal : Decimal
  -moneda : String
  -estadoEmision : EstadoEmision
  -estadoCobro : EstadoCobro
  -archivoPDF : String [0..1]
  -claveEmision : String
  --
  +calcularTotal() : Decimal
  +emitir() : void
  +calcularSaldoPendiente() : Decimal
  ~establecerEstrategiaImpuestos(estrategia : EstrategiaCalculoImpuestos) : void
}

class FacturaOrdinaria {
}

class FacturaRectificativa {
  -motivoRectificacion : String
}

Factura <|-- FacturaOrdinaria
Factura <|-- FacturaRectificativa

}

package "Strategy | Cálculo de impuestos" {
  interface EstrategiaCalculoImpuestos <<Strategy>> {
    +calcular(lineas : List<LineaFactura>, emisor : DatosFiscales, destinatario : DatosFiscales, fecha : Date) : Decimal
  }

  class ImpuestosNacionales
  class ImpuestosInternacionales
  class SelectorEstrategiaImpuestos {
    +seleccionar(emisor : DatosFiscales, destinatario : DatosFiscales, fecha : Date) : EstrategiaCalculoImpuestos
  }

  EstrategiaCalculoImpuestos <|.. ImpuestosNacionales
  EstrategiaCalculoImpuestos <|.. ImpuestosInternacionales
  SelectorEstrategiaImpuestos ..> EstrategiaCalculoImpuestos : selecciona
}

Factura "0..*" --> "0..1" EstrategiaCalculoImpuestos : estrategia para el cálculo

package "Factory Method | Creación de facturas" {
  abstract class CreadorFactura <<Factory Method>> {
    +prepararFactura(datos : DatosCreacionFactura) : Factura
    -validarDatosComunes(datos : DatosCreacionFactura) : void
    {abstract} #crearFactura(datos : DatosCreacionFactura) : Factura
  }

  class CreadorFacturaOrdinaria {
    #crearFactura(datos : DatosCreacionFactura) : FacturaOrdinaria
  }

  class CreadorFacturaRectificativa {
    #crearFactura(datos : DatosCreacionFactura) : FacturaRectificativa
  }

  class DatosCreacionFactura {
    -cliente : Cliente
    -suscripcion : Suscripcion [0..1]
    -tipoEmision : TipoEmision
    -lineas : LineaFactura [1..*]
    -moneda : String
    -periodoDesde : Date [0..1]
    -periodoHasta : Date [0..1]
    -facturaOrigen : Factura [0..1]
    -motivoRectificacion : String [0..1]
  }

  CreadorFactura <|-- CreadorFacturaOrdinaria
  CreadorFactura <|-- CreadorFacturaRectificativa
  CreadorFactura ..> DatosCreacionFactura : valida
}

CreadorFacturaOrdinaria ..> FacturaOrdinaria : crea
CreadorFacturaRectificativa ..> FacturaRectificativa : crea
FacturaRectificativa "0..*" --> "1" Factura : factura original

' ==================================================
' PAGOS
' ==================================================

package "Facturas y cobros" {
class Pagos {
  -idPago : UUID {id}
  -importe : Decimal
  -moneda : String
  -fechaRecepcion : DateTime
  -origen : OrigenPago
  -idOperacionOrigen : String
  -concepto : String [0..1]
  -referencia : String [0..1]
  -estadoRevision : EstadoPago
  --
  +asociarFactura(factura : Factura) : void
  +validarImporte(importeEsperado : Decimal) : Boolean
}

}

' ==================================================
' ADAPTER
' ==================================================

package "Adapter | Entradas de cobros" {
  class EntradaCobrosExternos <<boundary>> {
    -stripe : AdaptadorCobro<EventoStripe>
    -extracto : AdaptadorCobro<FilaExtractoBancario>
    +recibirEventoStripe(evento : EventoStripe) : void
    +importarExtracto(filasValidadas : List<FilaExtractoBancario>) : void
  }

  interface AdaptadorCobro<T> <<Target>> {
    +adaptar(entrada : T) : MovimientoPagoNormalizado
  }

  class AdaptadorStripe <<Adapter>> {
    +adaptar(entrada : EventoStripe) : MovimientoPagoNormalizado
  }

  class AdaptadorExtractoBancario <<Adapter>> {
    +adaptar(entrada : FilaExtractoBancario) : MovimientoPagoNormalizado
  }

  class EventoStripe <<datatype>> {
    -idEvento : String
    -contenido : JSON
  }

  class FilaExtractoBancario <<datatype>> {
    -camposMapeados : Map<String, String>
  }

  class MovimientoPagoNormalizado <<datatype>> {
    -origen : OrigenPago
    -importe : Decimal
    -moneda : String
    -fechaRecepcion : DateTime
    -idOperacionOrigen : String [0..1]
    -idEventoExterno : String [0..1]
    -referencia : String [0..1]
    -concepto : String [0..1]
  }

  AdaptadorCobro <|.. AdaptadorStripe
  AdaptadorCobro <|.. AdaptadorExtractoBancario
  EntradaCobrosExternos ..> AdaptadorCobro : normaliza por fuente
  AdaptadorStripe ..> EventoStripe : lee
  AdaptadorExtractoBancario ..> FilaExtractoBancario : lee
}

EntradaCobrosExternos ..> SistemaFacade : entrega movimientos normalizados
ServicioCobros ..> MovimientoPagoNormalizado : procesa movimientos

' ==================================================
' SOLICITUDES
' ==================================================

package "Usuarios y gestión comercial" {
class Solicitud {
  -idSolicitud : UUID {id}
  -tipo : TipoSolicitud
  -motivo : String
  -valorPropuesto : String [0..1]
  -fechaSolicitud : DateTime
  -estado : EstadoSolicitud
  -fechaResolucion : DateTime [0..1]
  -comentarioResolucion : String [0..1]
  --
  +aprobar(aprobador : Usuario) : void
  +rechazar(aprobador : Usuario, motivo : String) : void
}

enum DecisionSolicitud {
  APROBAR
  RECHAZAR
}
}

package "Observer | Eventos y notificaciones" {
  interface SujetoObservable <<Subject>> {
    +suscribir(tipo : TipoEventoDominio, observador : ObservadorDominio) : void
    +desuscribir(tipo : TipoEventoDominio, observador : ObservadorDominio) : void
    +notificar(evento : EventoDominio) : void
  }

  class PublicadorEventosDominio <<ConcreteSubject>>

  interface ObservadorDominio <<Observer>> {
    +actualizar(evento : EventoDominio) : void
  }

  class EventoDominio {
    -tipo : TipoEventoDominio
    -fecha : DateTime
    -entidadId : UUID
    -clienteId : UUID [0..1]
  }

  enum TipoEventoDominio {
    FACTURA_EMITIDA
    PAGO_REGISTRADO
    PAGO_REQUIERE_REVISION
    ESTADO_SUSCRIPCION_CAMBIADO
  }

  class GestorAvisos <<ConcreteObserver>> {
    +actualizar(evento : EventoDominio) : void
    +crearAviso(evento : EventoDominio) : Avisos
  }

  class NotificadorEmail <<ConcreteObserver>> {
    +actualizar(evento : EventoDominio) : void
    +enviarNotificacion(evento : EventoDominio) : void
  }

  class Avisos {
    -idAviso : UUID {id}
    -tipo : TipoAviso
    -informacion : String
    -fechaProgramada : DateTime
    -estado : EstadoAviso
    --
    +programar(fecha : DateTime) : void
    +cancelar() : void
    +pausar() : void
  }

  SujetoObservable <|.. PublicadorEventosDominio
  ObservadorDominio <|.. GestorAvisos
  ObservadorDominio <|.. NotificadorEmail
  PublicadorEventosDominio "0..*" --> "0..*" ObservadorDominio : suscripciones por tipo
  ObservadorDominio ..> EventoDominio : recibe
  GestorAvisos ..> Avisos : crea
}

' ==================================================
' RELACIONES DEL MODELO ORIGINAL
' ==================================================

Usuario "0..1" -- "0..*" Cliente : responsable

Suscripcion "0..1" -- "1" Cliente : suscripcion del cliente

Cliente "1" -- "0..*" Factura : destinatario

Suscripcion "0..1" -- "0..*" Factura : origina

Factura "0..1" -- "0..*" Pagos : pagos asociados

Cliente "0..1" -- "0..*" Pagos : cliente asociado

Cliente "1" -- "0..*" Solicitud : solicitante

Usuario "0..1" -- "0..*" Solicitud : aprobador

Cliente "1" -- "0..*" Avisos : destinatario

' La fachada coordina servicios. El publicador distribuye eventos tras guardar.
ControladorWeb --> SistemaFacade : usa
SistemaFacade --> ServicioGestionComercial : delega
SistemaFacade --> ServicioFacturacion : delega
SistemaFacade --> ServicioCobros : delega

ServicioGestionComercial ..> Cliente
ServicioGestionComercial ..> Suscripcion
ServicioGestionComercial ..> Solicitud
ServicioFacturacion ..> CreadorFactura : prepara
ServicioFacturacion ..> SelectorEstrategiaImpuestos : selecciona
ServicioFacturacion ..> Factura : emite
ServicioCobros ..> Pagos : registra

ServicioGestionComercial ..> SujetoObservable : publica cambios
ServicioFacturacion ..> SujetoObservable : publica emisión
ServicioCobros ..> SujetoObservable : publica cobros

@enduml
