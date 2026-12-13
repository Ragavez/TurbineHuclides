@startuml Turbine_clases_con_patrones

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
skinparam ranksep 35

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

class SistemaFacade <<Facade>> {
  -creadoresFactura : List<CreadorFactura>
  -gestorAvisos : GestorAvisos
  --
  +registrarCliente(cliente : Cliente) : void
  +gestionarSuscripcion(cliente : Cliente) : Suscripcion
  +emitirFactura(datos : DatosCreacionFactura) : Factura
  +generarRectificativa(origen : Factura, motivo : String) : Factura
  +registrarPago(pago : Pagos) : void
  +resolverSolicitud(solicitud : Solicitud, aprobador : Usuario) : void
}

' ==================================================
' USUARIOS
' ==================================================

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
  -estado : EstadoSuscripcion
  -documentosFirmados : String [0..*]
  --
  +calcularProrrateo(desde : Date, hasta : Date) : Decimal
  +pausar() : void
  +reactivar() : void
  +cancelar(fechaEfectiva : Date) : void
  +actualizarTarifa(tarifa : Decimal) : void
  +cambiarEstado(nuevoEstado : EstadoSuscripcion) : void
}

' PATRON STATE

interface EstadoSuscripcion <<State>> {
  +pausar(contexto : Suscripcion) : void
  +reactivar(contexto : Suscripcion) : void
  +cancelar(contexto : Suscripcion, fechaEfectiva : Date) : void
}

class EstadoSuscripcionActiva {
  +pausar(contexto : Suscripcion) : void
  +reactivar(contexto : Suscripcion) : void
  +cancelar(contexto : Suscripcion, fechaEfectiva : Date) : void
}

class EstadoSuscripcionPausada {
  +pausar(contexto : Suscripcion) : void
  +reactivar(contexto : Suscripcion) : void
  +cancelar(contexto : Suscripcion, fechaEfectiva : Date) : void
}

class EstadoSuscripcionCancelada {
  +pausar(contexto : Suscripcion) : void
  +reactivar(contexto : Suscripcion) : void
  +cancelar(contexto : Suscripcion, fechaEfectiva : Date) : void
}

EstadoSuscripcion <|.. EstadoSuscripcionActiva
EstadoSuscripcion <|.. EstadoSuscripcionPausada
EstadoSuscripcion <|.. EstadoSuscripcionCancelada

Suscripcion "1" --> "1" EstadoSuscripcion : estado actual

' ==================================================
' FACTURAS
' ==================================================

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
  -estrategiaImpuestos : EstrategiaCalculoImpuestos
  --
  +calcularTotal() : Decimal
  +emitir() : void
  +calcularSaldoPendiente() : Decimal
  +establecerEstrategiaImpuestos(estrategia : EstrategiaCalculoImpuestos) : void
}

class FacturaOrdinaria {
}

class FacturaRectificativa {
  -motivoRectificacion : String
}

Factura <|-- FacturaOrdinaria
Factura <|-- FacturaRectificativa

' PATRON STRATEGY

interface EstrategiaCalculoImpuestos <<Strategy>> {
  +calcular(lineas : List<LineaFactura>, destinatario : DatosFiscales) : Decimal
}

class ImpuestosNacionales {
  +calcular(lineas : List<LineaFactura>, destinatario : DatosFiscales) : Decimal
}

class ImpuestosInternacionales {
  +calcular(lineas : List<LineaFactura>, destinatario : DatosFiscales) : Decimal
}

EstrategiaCalculoImpuestos <|.. ImpuestosNacionales
EstrategiaCalculoImpuestos <|.. ImpuestosInternacionales

Factura "1" --> "1" EstrategiaCalculoImpuestos : utiliza

' ==================================================
' FACTORY METHOD
' ==================================================

abstract class CreadorFactura <<Factory Method>> {
  {abstract} +crearFactura(datos : DatosCreacionFactura) : Factura
}

class CreadorFacturaOrdinaria {
  +crearFactura(datos : DatosCreacionFactura) : Factura
}

class CreadorFacturaRectificativa {
  +crearFactura(datos : DatosCreacionFactura) : Factura
}

class DatosCreacionFactura {
  -cliente : Cliente
  -suscripcion : Suscripcion [0..1]
  -facturaOrigen : Factura [0..1]
  -motivoRectificacion : String [0..1]
}

CreadorFactura <|-- CreadorFacturaOrdinaria
CreadorFactura <|-- CreadorFacturaRectificativa

CreadorFactura ..> Factura : crea
FacturaRectificativa --> "1" Factura : factura rectificada

' ==================================================
' PAGOS
' ==================================================

class Pagos {
  -idPago : UUID {id}
  -importe : Decimal
  -moneda : String
  -fechaRecepcion : DateTime
  -origen : OrigenPago
  -idOperacionOrigen : String
  -referencia : String [0..1]
  -estadoRevision : EstadoPago
  --
  +asociarFactura(factura : Factura) : void
  +validarImporte(importeEsperado : Decimal) : Boolean
}

' ==================================================
' SOLICITUDES
' ==================================================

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

' ==================================================
' OBSERVER
' ==================================================

interface SujetoObservable <<Subject>> {
  +suscribir(observador : ObservadorDominio) : void
  +desuscribir(observador : ObservadorDominio) : void
  +notificar(evento : EventoDominio) : void
}

interface ObservadorDominio <<Observer>> {
  +actualizar(evento : EventoDominio) : void
}

class EventoDominio {
  -tipo : String
  -fecha : DateTime
  -entidadId : UUID
  -detalle : String
}

class GestorAvisos <<ConcreteObserver>> {
  +actualizar(evento : EventoDominio) : void
  +crearAviso(evento : EventoDominio) : Avisos
}

class NotificadorEmail <<ConcreteObserver>> {
  +actualizar(evento : EventoDominio) : void
  +enviarNotificacion(evento : EventoDominio) : void
}

SujetoObservable <|.. Suscripcion
SujetoObservable <|.. Factura
SujetoObservable <|.. Pagos

ObservadorDominio <|.. GestorAvisos
ObservadorDominio <|.. NotificadorEmail

SujetoObservable "1" --> "0..*" ObservadorDominio : notifica
ObservadorDominio ..> EventoDominio : recibe

' ==================================================
' AVISOS
' ==================================================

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

GestorAvisos "1" --> "0..*" Avisos : genera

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

' ==================================================
' DEPENDENCIAS DE FACADE
' ==================================================

SistemaFacade ..> Cliente : coordina
SistemaFacade ..> Suscripcion : coordina
SistemaFacade ..> Pagos : coordina
SistemaFacade ..> Solicitud : coordina
SistemaFacade ..> CreadorFactura : utiliza
SistemaFacade ..> GestorAvisos : utiliza

' Ajustar el tamaño máximo de la imagen
scale max 3600*3200

@enduml
