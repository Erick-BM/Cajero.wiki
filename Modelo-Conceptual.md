![image](https://github.com/user-attachments/assets/81dc1f5c-4cf7-4851-83de-bc3e646467b7)



| CONCEPTO             | DESCRIPCIÓN                                                                                             | OBSERVACIONES                                                  |
|----------------------|---------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|
| USUARIO              | Representa al cliente que usa el cajero automático mediante autenticación.                               | Puede tener varias cuentas bancarias asociadas.                |
| CUENTA BANCARIA       | Almacena la información de la cuenta del cliente, incluyendo saldo y tipo.                              | Puede ser de ahorro o corriente.                               |
| TARJETA BANCARIA     | Representa la tarjeta usada para acceder a las cuentas.                                                  | Cada tarjeta está vinculada a una o más cuentas.               |
| TRANSACCIÓN          | Operación realizada por el usuario (retiros, consultas, etc.) o por el carro de valores (reabastecimiento).| Incluye el tipo, monto y estado de la transacción.             |
| CAJERO AUTOMÁTICO    | Dispositivo que permite la interacción del usuario con el sistema bancario para realizar transacciones.   | Puede quedarse sin efectivo, lo que activa la llegada del carro de valores. |
| BANCO                | Institución que gestiona las cuentas y autoriza las transacciones realizadas en el cajero automático.     | Centraliza el procesamiento de las operaciones.                |
| CARRO DE VALORES     | Vehículo encargado de reabastecer los cajeros automáticos con efectivo cuando el nivel es bajo.           | Coordina con el banco para realizar el reabastecimiento de cajeros.         |

