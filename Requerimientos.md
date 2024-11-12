# Requerimientos del Software para Cajero Automático

## Requerimientos Funcionales

| ID  | Requerimiento                                                                                           |
|-----|---------------------------------------------------------------------------------------------------------|
| RF1 | El sistema debe permitir que los usuarios se autentiquen utilizando una tarjeta bancaria y un PIN.       |
| RF2 | El sistema debe validar el PIN con la información registrada en la base de datos del banco.              |
| RF3 | El sistema debe permitir que el usuario consulte el saldo de una o más cuentas vinculadas a su tarjeta.   |
| RF4 | El sistema debe permitir al usuario realizar retiros de efectivo dentro de los límites permitidos.       |
| RF5 | El sistema debe verificar la disponibilidad de efectivo en el cajero automático antes de procesar el retiro. |
| RF6 | El sistema debe permitir al usuario realizar depósitos a su cuenta bancaria, actualizando el saldo.      |
| RF7 | El sistema debe permitir a los usuarios realizar transferencias entre sus cuentas o a cuentas de terceros.|
| RF8 | El sistema debe permitir el pago de servicios (ej. agua, electricidad) mediante la cuenta del usuario.   |
| RF9 | El sistema debe generar una alerta cuando el cajero tenga bajo nivel de efectivo.                        |
| RF10| El sistema debe coordinar la llegada del **Carro de Valores** para reabastecer el cajero automático.     |
| RF11| El sistema debe registrar el reabastecimiento de efectivo realizado por el **Carro de Valores**.         |
| RF12| El sistema debe registrar todas las transacciones realizadas por los usuarios, incluyendo tipo, monto, y fecha.|
| RF13| El sistema debe registrar las transacciones relacionadas con el reabastecimiento del cajero por el **Carro de Valores**.|
| RF14| El sistema debe permitir a los usuarios seleccionar el idioma de la interfaz.                            |
| RF15| El sistema debe encriptar todas las transacciones y los datos sensibles del usuario, como el PIN.        |

## Requerimientos No Funcionales

| ID  | Requerimiento                                                                                           |
|-----|---------------------------------------------------------------------------------------------------------|
| RNF1| El sistema debe estar disponible 24/7 para los usuarios, con un tiempo de inactividad mínimo.            |
| RNF2| El sistema debe ser capaz de recuperarse automáticamente en caso de fallos técnicos.                    |
| RNF3| El sistema debe procesar cada transacción en un tiempo máximo de 2 segundos.                             |
| RNF4| El cajero automático debe gestionar hasta 100 transacciones por hora sin perder rendimiento.             |
| RNF5| Toda la comunicación entre el cajero y el banco debe estar cifrada con estándares como SSL/TLS.          |
| RNF6| Los datos personales de los usuarios deben estar protegidos en todo momento para evitar accesos no autorizados.|
| RNF7| El sistema debe ser capaz de agregar nuevos cajeros y expandir la infraestructura sin interrumpir el servicio.|
| RNF8| La interfaz debe ser intuitiva y fácil de usar para usuarios de cualquier edad.                          |
| RNF9| El sistema debe ofrecer asistencia auditiva para usuarios con discapacidades visuales.                   |
| RNF10| El sistema debe permitir actualizaciones de software sin interrumpir el servicio de los cajeros.        |
| RNF11| El sistema debe detectar y reportar automáticamente fallos o errores de hardware.                      |

## Requerimientos del Carro de Valores

| ID  | Requerimiento                                                                                           |
|-----|---------------------------------------------------------------------------------------------------------|
| RCV1| El sistema debe registrar automáticamente cada visita del **Carro de Valores**, incluyendo la cantidad de efectivo entregado y la fecha/hora.|
| RCV2| El sistema debe notificar automáticamente al banco cuando el nivel de efectivo en el cajero sea bajo, activando una solicitud para el **Carro de Valores**.|
