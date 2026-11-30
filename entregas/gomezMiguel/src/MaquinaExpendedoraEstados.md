@startuml
title Diagrama de Estados UML Estricto - Máquina Expendedora

[*] --> EnReposo

state EnReposo {
  EnReposo : entry / mostrarBienvenida(); saldo = 0
}

' --- CONSULTA DE PRECIO ---
EnReposo --> ConsultandoPrecio : digitarPIN(pin) [soloConsulta]
state ConsultandoPrecio {
  ConsultandoPrecio : entry / mostrarPrecio(pin)
}
ConsultandoPrecio --> EnReposo : timeout(3s)

' --- INGRESO DE MONEDAS ---
state DecisionMoneda <<choice>>
EnReposo --> DecisionMoneda : introducirMoneda(m)
SaldoAcumulado --> DecisionMoneda : introducirMoneda(m)

DecisionMoneda -[#green]-> SaldoAcumulado : [valida] / saldo += m.valor
DecisionMoneda -[#red]-> MostrandoError : [invalida] / rechazarMoneda(); msg = "Moneda no valida"

state SaldoAcumulado {
  SaldoAcumulado : entry / mostrarSaldo(saldo)
}
SaldoAcumulado -[#red]-> DevolviendoCambio : pulsarCancelar() || timeout(30s)

' --- VERIFICACIÓN DE ÍTEM ---
state DecisionItem <<choice>>
SaldoAcumulado --> DecisionItem : seleccionarItem(pin)
EnReposo --> DecisionItem : seleccionarItem(pin) [pagoConTarjeta]

DecisionItem -[#red]-> MostrandoError : [!existe || sinStock] / msg = "Producto no disponible"
DecisionItem -[#green]-> DecisionPago : [existe && hayStock]

' --- EVALUACIÓN DE PAGO ---
state DecisionPago <<choice>>
DecisionPago -[#green]-> DispensandoItem : [saldo >= precio] / saldo -= precio
DecisionPago -[#red]-> MostrandoError : [saldo > 0 && saldo < precio] / msg = "Saldo insuficiente"
DecisionPago -[#green]-> EsperandoTarjeta : [saldo == 0]

' --- FLUJO TARJETA ---
state EsperandoTarjeta {
  EsperandoTarjeta : entry / mostrar("Acerque tarjeta")
}
EsperandoTarjeta -[#green]-> ValidandoTarjeta : acercarTarjeta()
EsperandoTarjeta -[#red]-> EnReposo : pulsarCancelar() || timeout(20s)

state ValidandoTarjeta {
  ValidandoTarjeta : do / consultarBanco(precio)
}
ValidandoTarjeta -[#green]-> DispensandoItem : [aprobada]
ValidandoTarjeta -[#red]-> MostrandoError : [rechazada] / msg = "Tarjeta rechazada"

' --- DISPENSACIÓN Y FALLOS DE HARDWARE ---
state DispensandoItem {
  DispensandoItem : entry / activarMotor()
  DispensandoItem : do / esperarSensorOptico()
}

state DecisionEntrega <<choice>>
DispensandoItem -[#green]-> DecisionEntrega : sensorDetectaCaida()
DispensandoItem -[#red]-> RevirtiendoPago : timeoutSensor(5s) [pagoTarjeta]
DispensandoItem -[#red]-> MostrandoError : timeoutSensor(5s) [pagoEfectivo] / saldo += precio; msg = "Atasco"

DecisionEntrega -[#green]-> DevolviendoCambio : [saldo > 0] / descontarStock()
DecisionEntrega -[#green]-> EnReposo : [saldo == 0] / descontarStock(); mostrarGracias()

' --- ESTADOS DE ERROR, REVERSIÓN Y CIERRE ---
state RevirtiendoPago {
  RevirtiendoPago : do / anularCargoBancario()
}
RevirtiendoPago -[#green]-> MostrandoError : anulacionConfirmada() / msg = "Atasco, cobro anulado"
RevirtiendoPago -[#red]-> FueraDeServicio : falloAnulacion()

state MostrandoError {
  MostrandoError : entry / mostrarPantalla(msg)
}
MostrandoError --> SaldoAcumulado : timeout(3s) [saldo > 0]
MostrandoError --> EnReposo : timeout(3s) [saldo == 0]

state DevolviendoCambio {
  DevolviendoCambio : entry / expulsarMonedas(saldo)
  DevolviendoCambio : exit / saldo = 0
}
DevolviendoCambio -[#green]-> EnReposo : cambioEntregado() / mostrarGracias()

state FueraDeServicio {
  FueraDeServicio : entry / bloquearMonedero(); mostrar("Fuera de servicio")
}
FueraDeServicio -[#green]-> EnReposo : resetTecnico()

@enduml