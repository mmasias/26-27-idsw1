@startuml
title Diagrama de Contexto - Sistema de Máquina Expendedora
left to right direction

' Entidades Externas
actor "Cliente" as cliente
actor "Técnico / Repositor" as tecnico
rectangle "Pasarela Bancaria / Datáfono" as banco
rectangle "Hardware Físico\n(Monedero, Motores, Sensores)" as hardware

' Sistema Central (Caja Negra)
usecase "Sistema de Control\nMáquina Expendedora" as sistema

' --- FLUJOS CON EL CLIENTE ---
cliente --> sistema : Código de producto (PIN),\nSelección de compra, Cancelación
sistema --> cliente : Mensajes en pantalla (Precio,\nSaldo, Errores, Confirmación)

' --- FLUJOS CON PASARELA BANCARIA ---
sistema --> banco : Solicitud de cobro (monto),\nSolicitud de reversión/anulación
banco --> sistema : Aprobación / Rechazo,\nConfirmación de anulación

' --- FLUJOS CON HARDWARE INTERNO ---
hardware --> sistema : Moneda ingresada (validez/valor),\nLectura de tarjeta (NFC/Chip),\nSeñal sensor caída de producto
sistema --> hardware : Orden expulsar moneda/cambio,\nActivar motor dispensador,\nBloquear monedero

' --- FLUJOS CON TÉCNICO / REPOSITOR ---
tecnico --> sistema : Carga de stock y precios,\nReset técnico
sistema --> tecnico : Alertas de fuera de servicio,\nReporte de inventario / ventas

@enduml