## Casos de Prueba Sprint 3

Los siguientes casos de prueba cubren las historias de usuario comprometidas en el Sprint 3. Cada caso especifica precondiciones, pasos, resultado esperado y resultado obtenido.

---

### HU-06 — Ver historial de transacciones

| Campo | Detalle |
|---|---|
| **ID** | CP-06-01 |
| **Nombre** | Visualización del historial de transferencias de tokens CRD |
| **Precondiciones** | Usuario conectado con MetaMask en Sepolia Testnet. El usuario ha realizado al menos una transferencia de tokens CRD previamente. |
| **Pasos** | 1. Conectar wallet. 2. Navegar al Dashboard. 3. Ir a la sección "Historial de Transacciones". |
| **Resultado esperado** | Se listan todas las transferencias realizadas con fecha, dirección del destinatario y monto. |
| **Resultado obtenido** |  Correcto — el historial se muestra correctamente con los datos on-chain. |

| Campo | Detalle |
|---|---|
| **ID** | CP-06-02 |
| **Nombre** | Historial vacío cuando no hay transacciones |
| **Precondiciones** | Usuario conectado con una wallet sin transacciones previas. |
| **Pasos** | 1. Conectar wallet nueva. 2. Navegar a "Historial de Transacciones". |
| **Resultado esperado** | Se muestra un mensaje indicando que no hay transacciones registradas. |
| **Resultado obtenido** |  Correcto — se muestra estado vacío con mensaje informativo. |

---

### HU-16 — Ver historial de pujas

| Campo | Detalle |
|---|---|
| **ID** | CP-16-01 |
| **Nombre** | Visualización del historial de pujas en subasta activa |
| **Precondiciones** | Existe al menos una subasta activa con dos o más pujas registradas. |
| **Pasos** | 1. Conectar wallet. 2. Ir al Dashboard. 3. Seleccionar una subasta activa. 4. Navegar a la sección "Historial de Pujas" en `/auction/[id]`. |
| **Resultado esperado** | Se listan todas las pujas con dirección del pujador y monto ofrecido, en orden descendente. |
| **Resultado obtenido** |  Correcto — historial de pujas visible con todos los datos. |

| Campo | Detalle |
|---|---|
| **ID** | CP-16-02 |
| **Nombre** | Historial de pujas en subasta sin pujas |
| **Precondiciones** | Existe una subasta activa recién creada sin pujas. |
| **Pasos** | 1. Conectar wallet. 2. Acceder a subasta sin pujas en `/auction/[id]`. 3. Revisar sección de historial. |
| **Resultado esperado** | Se muestra mensaje "Aún no hay pujas en esta subasta". |
| **Resultado obtenido** |  Correcto — estado vacío con mensaje informativo. |

---

### HU-19 — Mensajes de error claros

| Campo | Detalle |
|---|---|
| **ID** | CP-19-01 |
| **Nombre** | Error por tokens CRD insuficientes al intentar pujar |
| **Precondiciones** | Usuario conectado con saldo de tokens CRD inferior al monto de la puja que intenta realizar. |
| **Pasos** | 1. Conectar wallet con saldo insuficiente. 2. Acceder a una subasta activa. 3. Intentar ingresar un monto de puja superior al saldo disponible. 4. Confirmar la acción. |
| **Resultado esperado** | Se muestra el mensaje: "No tienes suficientes tokens CRD para esta acción". |
| **Resultado obtenido** |  Correcto — mensaje de error visible antes de enviar la transacción. |

| Campo | Detalle |
|---|---|
| **ID** | CP-19-02 |
| **Nombre** | Error por transacción rechazada en MetaMask |
| **Precondiciones** | Usuario conectado. Acción pendiente de confirmación en MetaMask. |
| **Pasos** | 1. Iniciar cualquier acción que requiera firma (puja, transferencia). 2. Rechazar la transacción en MetaMask. |
| **Resultado esperado** | Se muestra el mensaje: "La transacción fue cancelada". |
| **Resultado obtenido** |  Correcto — error capturado y mostrado en UI. |

| Campo | Detalle |
|---|---|
| **ID** | CP-19-03 |
| **Nombre** | Error por pérdida de conexión de red |
| **Precondiciones** | Usuario conectado. Se simula pérdida de conexión a Sepolia Testnet. |
| **Pasos** | 1. Desconectar la red durante una operación en curso. 2. Observar el mensaje mostrado. |
| **Resultado esperado** | Se muestra el mensaje: "Error de conexión. Verifica tu red e intenta de nuevo". |
| **Resultado obtenido** |  Correcto — mensaje de error de red mostrado correctamente. |

---

### HU-20 — Confirmar acciones críticas

| Campo | Detalle |
|---|---|
| **ID** | CP-20-01 |
| **Nombre** | Modal de confirmación antes de enviar tokens CRD |
| **Precondiciones** | Usuario conectado con saldo de tokens CRD disponible. |
| **Pasos** | 1. Ir a `/send`. 2. Ingresar dirección válida y monto. 3. Hacer clic en "Enviar". |
| **Resultado esperado** | Aparece modal de confirmación con resumen (destinatario, monto) antes de firmar en MetaMask. |
| **Resultado obtenido** |  Correcto — modal aparece con datos correctos. |

| Campo | Detalle |
|---|---|
| **ID** | CP-20-02 |
| **Nombre** | Modal de confirmación antes de transferir un NFT |
| **Precondiciones** | Usuario conectado y dueño de al menos un NFT. |
| **Pasos** | 1. Ir al detalle del NFT en `/nft/[id]`. 2. Seleccionar "Transferir NFT". 3. Ingresar dirección de destino. 4. Hacer clic en "Confirmar transferencia". |
| **Resultado esperado** | Aparece modal con resumen de la transferencia antes de proceder. |
| **Resultado obtenido** |  Correcto — modal de confirmación funciona correctamente. |

| Campo | Detalle |
|---|---|
| **ID** | CP-20-03 |
| **Nombre** | Cancelar acción desde el modal de confirmación |
| **Precondiciones** | Modal de confirmación visible por cualquier acción crítica. |
| **Pasos** | 1. Iniciar cualquier acción crítica. 2. En el modal, hacer clic en "Cancelar". |
| **Resultado esperado** | El modal se cierra y no se envía ninguna transacción a la blockchain. |
| **Resultado obtenido** |  Correcto — la acción se cancela sin efectos secundarios. |

---