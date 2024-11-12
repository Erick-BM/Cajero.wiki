# Plan de Pruebas: Software para Cajero Automático

## CASO DE PRUEBA PARA LA HISTORIA DE USUARIO: RF1 - Autenticación del Usuario

### Información General
| Aplicación de Software | Tester             | Versión de lanzamiento | Fecha           |
|------------------------|--------------------|------------------------|-----------------|
| Software para Cajero Automático | [Giovanny ] | 1.0                    | [] |

---

### Información de Prueba
| Caso de uso                                | Pre-requisitos                                                                 |
|--------------------------------------------|---------------------------------------------------------------------------------|
| Autenticación del usuario con tarjeta bancaria y PIN | 1. El usuario debe tener una tarjeta bancaria activa.<br>2. El sistema debe tener acceso a la base de datos bancaria para validar el PIN. |
| Código                                     | Dependencias                                                                   |
| RF1                                        | Base de datos bancaria.                                                        |

---

### Escenarios de Pruebas

#### Escenario No.1: Autenticación Correcta
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario se autentica exitosamente usando una tarjeta válida y el PIN correcto. | El usuario debe tener una tarjeta bancaria válida y un PIN registrado en el sistema. |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Ingresar el PIN.<br>3. Confirmar la autenticación. | El sistema autentica al usuario y muestra el menú principal.                    |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | [Ninguna / Detalles adicionales]   |

---

#### Escenario No.2: Autenticación con PIN Incorrecto
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario intenta autenticarse con un PIN incorrecto.       | El usuario tiene una tarjeta bancaria válida pero ingresa un PIN incorrecto.    |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Ingresar un PIN incorrecto.<br>3. Confirmar la autenticación. | El sistema rechaza el intento y solicita reingresar el PIN.                    |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | []   |

---

#### Escenario No.3: Exceder el Número de Intentos Fallidos
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario excede el número de intentos fallidos de autenticación. | El usuario tiene una tarjeta bancaria válida pero ingresa el PIN incorrecto tres veces. |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Ingresar un PIN incorrecto tres veces.<br>3. Intentar autenticarse nuevamente. | El sistema bloquea la cuenta temporalmente y emite una alerta de seguridad.    |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | []   |

---

#### Escenario No.4: Autenticación con Tarjeta Vencida
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario intenta autenticarse con una tarjeta vencida.     | El usuario tiene una tarjeta bancaria vencida.                                  |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria vencida.<br>2. Intentar autenticarse. | El sistema rechaza la autenticación e informa que la tarjeta ha expirado.      |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | []   |

---

#### Escenario No.5: Falla en la Conexión con la Base de Datos
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El sistema tiene una falla en la conexión con la base de datos durante la autenticación. | El sistema no puede acceder a la base de datos bancaria.                       |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Ingresar el PIN.<br>3. Intentar autenticarse. | El sistema muestra un error de conexión y solicita al usuario intentar más tarde. |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | []   |

---

#### Escenario No.6: Autenticación Exitosamente, pero Sin Fondos Suficientes
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario se autentica correctamente, pero su cuenta no tiene fondos suficientes para realizar una transacción. | El usuario tiene una cuenta bancaria válida con saldo insuficiente.            |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Ingresar el PIN.<br>3. Seleccionar la opción de retiro o transferencia.<br>4. Ingresar el monto superior al saldo disponible. | El sistema rechaza la operación e informa al usuario que no tiene fondos suficientes. |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | []   |

---

#### Escenario No.7: Autenticación Exitosamente, pero Límite de Retiro Excedido
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario se autentica correctamente, pero intenta retirar más de lo permitido en un día. | El usuario tiene fondos suficientes, pero excede el límite diario de retiros.  |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Ingresar el PIN.<br>3. Seleccionar la opción de retiro.<br>4. Ingresar un monto mayor al límite diario permitido. | El sistema rechaza la transacción y muestra un mensaje de "Límite de retiro excedido". |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | []   |

---

#### Escenario No.8: Tarjeta Bloqueada por Seguridad
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El sistema detecta múltiples intentos de fraude y bloquea automáticamente la tarjeta del usuario. | El usuario ha excedido los intentos de PIN incorrecto o ha activado alertas de seguridad. |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Intentar realizar cualquier transacción.<br>3. El sistema bloquea la tarjeta. | El sistema muestra un mensaje de "Tarjeta bloqueada" y alerta al banco de actividad sospechosa. |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | []   |

---

### **CASO DE PRUEBA PARA LA HISTORIA DE USUARIO: RF2 - Realización de Transacciones**

### Información General
| Aplicación de Software | Tester             | Versión de lanzamiento | Fecha           |
|------------------------|--------------------|------------------------|-----------------|
| Software para Cajero Automático | [Giovanny] | 1.0                    | [] |

---

### Escenarios de Pruebas

#### Escenario No.1: Retiro de Efectivo Exitoso
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario retira efectivo dentro del límite permitido y con saldo suficiente. | El usuario debe tener saldo suficiente y el cajero debe tener suficiente efectivo disponible. |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Autenticarse.<br>3. Seleccionar la opción de retiro de efectivo.<br>4. Ingresar el monto y confirmar. | El retiro se procesa correctamente, el saldo del usuario se actualiza y se entrega el efectivo. |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | []   |

---

#### Escenario No.2: Retiro con Saldo Insuficiente
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario intenta retirar una cantidad mayor que su saldo disponible. | El saldo de la cuenta del usuario es menor que el monto solicitado para el retiro. |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Autenticarse.<br>3. Seleccionar la opción de retiro de efectivo.<br>4. Ingresar un monto superior al saldo y confirmar. | El sistema rechaza la transacción y muestra un mensaje de saldo insuficiente.  |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | []   |

---

#### Escenario No.3: Retiro Excede el Límite Diario
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario intenta retirar una cantidad que excede el límite diario de retiros permitidos. | El monto solicitado excede el límite de retiro diario permitido.               |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Autenticarse.<br>3. Seleccionar la opción de retiro de efectivo.<br>4. Ingresar un monto que exceda el límite diario. | El sistema rechaza la transacción y muestra un mensaje indicando que se ha excedido el límite diario de retiro. |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | []   |

---

#### Escenario No.4: Retiro Fallido por Falta de Efectivo en el Cajero
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario intenta retirar efectivo pero el cajero no tiene suficiente dinero disponible. | El cajero tiene menos efectivo del solicitado por el usuario.                  |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Autenticarse.<br>3. Seleccionar la opción de retiro de efectivo.<br>4. Ingresar un monto mayor al disponible en el cajero. | El sistema rechaza la transacción y muestra un mensaje de falta de efectivo en el cajero. |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | []   |

---

#### Escenario No.5: Transferencia de Fondos Exitosa
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario realiza una transferencia de fondos entre sus cuentas bancarias.     | El usuario tiene saldo suficiente en la cuenta de origen y las cuentas están habilitadas para transferencia. |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Autenticarse.<br>3. Seleccionar la opción de transferencia.<br>4. Ingresar el monto y las cuentas de origen y destino.<br>5. Confirmar la transferencia. | La transferencia se realiza correctamente, el saldo de ambas cuentas se actualiza. |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | []   |

---

#### Escenario No.6: Transferencia Fallida por Saldo Insuficiente
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario intenta realizar una transferencia pero no tiene suficiente saldo en la cuenta de origen. | La cuenta de origen no tiene saldo suficiente para la transferencia.           |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Autenticarse.<br>3. Seleccionar la opción de transferencia.<br>4. Ingresar un monto mayor que el saldo de la cuenta de origen.<br>5. Confirmar la transferencia. | El sistema rechaza la transferencia y muestra un mensaje de "Saldo insuficiente". |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | ]   |

---

#### Escenario No.7: Pago de Servicios Exitoso
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario realiza el pago de un servicio, como agua o electricidad, desde su cuenta bancaria. | El usuario tiene saldo suficiente y la cuenta del servicio está habilitada para pagos. |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Autenticarse.<br>3. Seleccionar la opción de pago de servicios.<br>4. Ingresar el monto y seleccionar el servicio.<br>5. Confirmar el pago. | El pago se realiza correctamente y el saldo de la cuenta se actualiza. |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | []   |

---

#### Escenario No.8: Pago de Servicios Fallido por Saldo Insuficiente
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario intenta realizar un pago de servicios pero no tiene suficiente saldo en su cuenta bancaria. | La cuenta del usuario no tiene saldo suficiente para cubrir el pago del servicio. |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Autenticarse.<br>3. Seleccionar la opción de pago de servicios.<br>4. Ingresar el monto y seleccionar el servicio.<br>5. Confirmar el pago. | El sistema rechaza el pago y muestra un mensaje de "Saldo insuficiente".       |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | []   |
