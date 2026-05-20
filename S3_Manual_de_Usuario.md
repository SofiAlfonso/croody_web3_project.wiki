## Manual de Usuario

> **Requisitos previos:** Navegador Chrome o Firefox actualizado · Extensión [MetaMask](https://metamask.io/) instalada · Cuenta configurada en Sepolia Testnet (o red local para desarrollo).
>
> Si no tienes MetaMask, puedes explorar la app en **modo demo** — carga automáticamente una dirección de prueba sin necesidad de wallet real.

---

### 1. Conectar tu Wallet

1. Ingresa a la aplicación.
2. En la pantalla de inicio, haz clic en **"Connect Wallet"**.
3. MetaMask abrirá una ventana — selecciona tu cuenta y aprueba la conexión.
4. Serás redirigido automáticamente al **Dashboard**.


---

### 2. Dashboard Principal

Una vez conectado verás:

- **Balance CRD:** tu saldo actual de tokens ProjectToken (CRD).
- **Mis NFTs:** galería con todos los NFTs que posees.
- **Subastas activas:** listado de subastas en curso.
- **Historial de transacciones:** registro de todas tus transferencias de tokens CRD.


---

### 3. Enviar Tokens CRD

1. Desde el Dashboard, haz clic en **"Enviar Tokens"** o ve a `/send`.
2. Ingresa la dirección del destinatario (formato `0x...`).
3. Ingresa la cantidad de CRD a enviar.
4. Aparecerá un **modal de confirmación** — revisa los datos y confirma.
5. Aprueba la transacción en MetaMask.


---

### 4. Ver Detalle de un NFT

1. En la sección **"Mis NFTs"** del Dashboard, haz clic sobre cualquier NFT.
2. Serás llevado a `/nft/[id]` con:
   - Imagen y metadata del NFT.
   - Opciones disponibles si eres el owner: **Transferir NFT** o **Crear Subasta**.


---

### 5. Transferir un NFT

1. En el detalle del NFT, haz clic en **"Transferir NFT"**.
2. Ingresa la dirección del destinatario.
3. Confirma en el modal de confirmación.
4. Aprueba la transacción en MetaMask.


---

### 6. Crear una Subasta

1. En el detalle del NFT (siendo el owner), haz clic en **"Crear Subasta"**.
2. Ingresa el precio inicial en CRD y la duración en horas.
3. Aprueba el NFT al marketplace en MetaMask.
4. Confirma la creación — la subasta aparecerá en el Dashboard.


---

### 7. Participar en una Subasta

1. Desde el Dashboard, haz clic en una subasta activa → `/auction/[id]`.
2. Verás: puja actual más alta, tiempo restante e historial de pujas.
3. Para pujar:
   - Ingresa tu monto (debe superar la puja actual).
   - Aprueba los tokens CRD en MetaMask.
   - Confirma en el modal — tu puja quedará registrada.
4. Si otro usuario te supera, recibirás automáticamente la devolución de tus tokens.


---

### 8. Ver Historial de Transacciones

1. En el Dashboard, dirígete a la sección **"Historial de Transacciones"**.
2. Verás todas tus transferencias de tokens CRD con: fecha, dirección del destinatario y monto.


---

### 9. Ver Historial de Pujas

1. Ingresa al detalle de cualquier subasta → `/auction/[id]`.
2. En la sección **"Historial de Pujas"** verás todas las pujas registradas con la dirección del pujador y el monto ofrecido.


---

### 10. Mensajes de Error

Si ocurre un problema, la app mostrará un mensaje de error claro indicando qué salió mal.

| Situación | Mensaje mostrado |
|---|---|
| Fondos CRD insuficientes | "No tienes suficientes tokens CRD para esta acción" |
| Wallet desconectada | "Conecta tu wallet para continuar" |
| Transacción rechazada en MetaMask | "La transacción fue cancelada" |
| Error de red | "Error de conexión. Verifica tu red e intenta de nuevo" |


---

### 11. Confirmación de Acciones Críticas

Antes de ejecutar cualquier acción irreversible (transferir NFT, enviar tokens, crear subasta, pujar), aparecerá un **modal de confirmación** con el resumen de la acción. Debes confirmar explícitamente antes de que se envíe la transacción a la blockchain.


---