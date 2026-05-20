<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Desarrollo MVP — Sprint 3</h1>
<blockquote>
<p><strong>Entregable:</strong> Un desarrollo funcional mínimo viable (MVP) que contenga las funcionalidades planeadas en el Sprint 3, cerrando el ciclo de desarrollo del NFT Marketplace.</p>
</blockquote>
<hr>
<h2>Sprint Goal</h2>
<p>Concluir y pulir la implementación del producto, incorporando las funcionalidades finales comprometidas: historial de transacciones, historial de pujas, mensajes de error claros y confirmación de acciones críticas. Este sprint deja el producto listo para despliegue público y entrega al cliente.</p>
<hr>
<h2>Cumplimiento Funcional</h2>
<h3>Historias de Usuario — Sprint 3</h3>

HU | Funcionalidad | Estado | Notas
-- | -- | -- | --
HU-06 | Ver historial de transacciones | ✅ Implementada | El usuario puede ver todas sus transferencias de tokens CRD
HU-16 | Ver historial de pujas | ✅ Implementada | Visible en el detalle de cada subasta /auction/[id]
HU-19 | Mensajes de error claros | ✅ Implementada | Feedback visual ante errores de red, wallet o contrato
HU-20 | Confirmar acciones críticas | ✅ Implementada | Modal de confirmación antes de acciones irreversibles


<hr>
<h2>Evidencias de Ceremonias</h2>
<h3>Sprint Planning</h3>
<blockquote>
<p><em>[TODO: Agregar fecha, participantes, objetivos definidos y link a grabación o acta]</em></p>
</blockquote>
<h3>Daily Standups</h3>
<blockquote>
<p><em>[TODO: Agregar frecuencia, formato y link a evidencias]</em></p>
</blockquote>
<h3>Sprint Review (para el cliente)</h3>
<blockquote>
<p><em>[TODO: Agregar fecha, participantes, demo realizada y feedback del cliente]</em></p>
</blockquote>
<h3>Sprint Retrospective</h3>
<blockquote>
<p><em>[TODO: Agregar fecha, qué salió bien, qué mejorar y acciones concretas]</em></p>
</blockquote>
<hr>
<h2>Arquitectura del Sistema</h2>
<pre><code>┌──────────────────────────┐
│      Usuario Web3        │
└─────────────┬────────────┘
              ▼
┌─────────────────────────────────────────┐
│ Frontend Next.js (App Router)           │
│ /  ·  /dashboard  ·  /send             │
│ /nft/[id]  ·  /auction/[id]            │
└──────────────────┬──────────────────────┘
                   ▼
┌─────────────────────────────────────────┐
│ Hooks (Wagmi + Viem)                    │
│ useWallet · useNfts · useAuctions       │
│ usePlaceBid · useSendTokens · etc.      │
└──────────────────┬──────────────────────┘
                   ▼
┌─────────────────────────────────────────┐
│ Smart Contracts (Solidity 0.8.24)       │
│ ProjectToken (ERC-20)  ←──────────────┐ │
│ NFTCollection (ERC-721) ←───────────┐ │ │
│ NFTMarketplace (orquestador) ────────┘─┘ │
└─────────────────────────────────────────┘
</code></pre>
<h3>Relación entre Contratos</h3>
<pre><code>           NFTMarketplace
          (Contrato Central)
          /               \
transferFrom()         transferFrom()
(mueve tokens)         (mueve NFTs)
     |                       |
ProjectToken           NFTCollection
  (ERC-20)              (ERC-721)
</code></pre>
<hr>
<p><em>Última actualización: Sprint 3 — Producto Final</em></p></body></html><!--EndFragment-->
</body>
</html># Desarrollo MVP — Sprint 3

> **Entregable:** Un desarrollo funcional mínimo viable (MVP) que contenga las funcionalidades planeadas en el Sprint 3, cerrando el ciclo de desarrollo del NFT Marketplace.

---

## Sprint Goal

Concluir y pulir la implementación del producto, incorporando las funcionalidades finales comprometidas: historial de transacciones, historial de pujas, mensajes de error claros y confirmación de acciones críticas. Este sprint deja el producto listo para despliegue público y entrega al cliente.

---

## Cumplimiento Funcional

### Historias de Usuario — Sprint 3

| HU | Funcionalidad | Estado | Notas |
|---|---|---|---|
| HU-06 | Ver historial de transacciones | ✅ Implementada | El usuario puede ver todas sus transferencias de tokens CRD |
| HU-16 | Ver historial de pujas | ✅ Implementada | Visible en el detalle de cada subasta `/auction/[id]` |
| HU-19 | Mensajes de error claros | ✅ Implementada | Feedback visual ante errores de red, wallet o contrato |
| HU-20 | Confirmar acciones críticas | ✅ Implementada | Modal de confirmación antes de acciones irreversibles |

---

## Gestión Técnica del Desarrollo

### Uso de Git

- **Repositorio:** [[croody_web3_project](https://github.com/SofiAlfonso/croody_web3_project)](https://github.com/SofiAlfonso/croody_web3_project)
- Ramas por historia de usuario, con Pull Requests revisados antes de merge a `main`
- Commits atómicos con mensajes descriptivos siguiendo convención `feat:`, `fix:`, `test:`
- El repositorio contiene todo el código del MVP: contratos, frontend y pruebas

### Estado del Backlog

- **Sprint 3:** 4 historias de usuario — todas implementadas ✅
- **Sprints anteriores:** cerrados ✅
- **Items en Done (acumulado):** 26+

---

## Caso de Negocio — Versión Final

### Sección 6: Viabilidad del Proyecto

#### Análisis de Viabilidad

**Viabilidad Técnica**

El proyecto demuestra viabilidad técnica completa. Fue desarrollado sobre tecnologías modernas, ampliamente adoptadas y con soporte activo:

- **Frontend:** Next.js 16 con App Router y React 19 — framework estándar de la industria para DApps, con SSR y routing basado en archivos que permite escalar fácilmente a nuevas páginas y funcionalidades.
- **Contratos inteligentes:** Solidity 0.8.24 con OpenZeppelin 5.0. Los contratos siguen los estándares ERC-20 (ProjectToken) y ERC-721 (NFTCollection), que son los estándares más auditados y documentados del ecosistema Ethereum. Se implementó `ReentrancyGuard` para protección contra ataques de reentrancia.
- **Integración blockchain:** Wagmi + Viem para lectura y escritura en contratos, y RainbowKit para manejo de conexión de wallets externas (MetaMask, WalletConnect). Estas librerías son las más usadas en el ecosistema Web3 actual.
- **Entorno de desarrollo:** Hardhat permite compilar, probar y desplegar contratos desde un solo lugar, con red local para pruebas sin costo de gas real.
- **Almacenamiento:** IPFS para metadata e imágenes de NFTs (descentralizado y sin costo), con Firebase/Supabase para datos off-chain como perfiles de usuario.

El equipo logró implementar las tres capas del sistema (contratos, hooks de integración y UI) de forma modular y desacoplada, lo que facilita el mantenimiento y la extensión futura del producto.

**Viabilidad Operativa**

El producto es operable por usuarios con conocimiento básico de wallets Web3 (MetaMask). La aplicación incluye un modo demo sin wallet para usuarios que quieran explorar la plataforma antes de conectar su billetera.

El despliegue del frontend en Vercel es automático con cada push a `main`, lo que elimina intervención manual en el proceso de actualización. Los contratos, una vez desplegados en Sepolia Testnet o Mainnet, operan de forma autónoma sin servidor propio.

El equipo de desarrollo puede mantener el sistema con el mismo stack tecnológico, sin dependencias de infraestructura costosa ni conocimientos altamente especializados más allá del dominio Web3.

**Análisis Costo-Beneficio**

| Concepto | Detalle |
|---|---|
| Costo de desarrollo | Desarrollo académico por equipo de estudiantes — sin costo monetario directo |
| Infraestructura frontend | Vercel — plan gratuito suficiente para el volumen académico del proyecto |
| Contratos en Testnet | Sepolia Testnet — sin costo real de gas |
| Contratos en Mainnet (proyección) | Costo único de despliegue estimado en gas de Ethereum (~$50–$200 USD según precio de red) |
| IPFS | Servicio gratuito para almacenamiento de metadata e imágenes |
| Beneficio principal | Plataforma funcional de marketplace NFT con subastas, sin comisiones a terceros |
| Beneficio secundario | Token propio (CRD) como moneda de intercambio dentro del ecosistema, con potencial de apreciación |

El modelo elimina intermediarios: las transacciones ocurren directamente entre usuarios a través de smart contracts, reduciendo costos operativos a largo plazo frente a plataformas centralizadas.

#### Conclusión

El proyecto es técnica y operativamente viable. Se logró construir un MVP funcional de un marketplace NFT con subastas usando estándares de la industria (ERC-20, ERC-721), con una arquitectura modular que separa claramente los contratos inteligentes, la capa de integración y la interfaz de usuario.

Desde el punto de vista económico, los costos de operación son bajos: el frontend no requiere servidor propio y los contratos, una vez desplegados, operan de forma autónoma. La principal inversión para llevar el producto a producción real sería el costo de despliegue en Ethereum Mainnet y la adquisición de un dominio.

Se recomienda como siguiente paso el despliegue en Mainnet con un plan de auditoría de contratos, dado que los contratos manejan activos digitales de valor real.

---

## Pruebas Automáticas de Software

Las pruebas automáticas cubren los componentes principales del frontend y la lógica de los smart contracts.

### Pruebas de Frontend (Vitest)

Configuración en `vitest.config.ts`. Componentes cubiertos:

- `NftDetail.tsx` — renderizado, acciones del owner, flujo de subasta
- `AuctionDetail.tsx` — visualización de pujas, estado de subasta, tiempo restante

```bash
# Ejecutar pruebas
npm run test

# Ver cobertura
npm run test -- --coverage
```

### Pruebas de Contratos (Hardhat)

```bash
cd contracts
npx hardhat test
```

Contratos cubiertos:

- `ProjectToken.sol` — transfer, approve, balanceOf
- `NFTCollection.sol` — mint, transferFrom, approve
- `NFTMarketplace.sol` — listItem, buyItem, createAuction, placeBid, endAuction

### Resultados

> _[TODO: Pegar aquí el output de los tests o captura de pantalla con número de tests pasados y cobertura]_

---

## Pruebas de Usabilidad

### Protocolo Aplicado

Las pruebas se realizaron siguiendo el protocolo definido en el Sprint 2 (`S2_protocolo_de_pruebas_de_usabilidad`), con usuarios que representan el público objetivo: personas con conocimiento básico de criptomonedas y NFTs.

**Tareas evaluadas:**

1. Conectar wallet con MetaMask
2. Ver balance de tokens CRD en el dashboard
3. Explorar NFTs propios y acceder al detalle
4. Realizar una puja en una subasta activa
5. Ver el historial de transacciones (HU-06)
6. Ver el historial de pujas (HU-16)
7. Provocar un error y verificar el mensaje mostrado (HU-19)
8. Ejecutar una acción crítica y verificar la confirmación (HU-20)

### Resultados

> _[TODO: Completar tabla con datos recopilados en las sesiones de prueba]_

| Tarea | Tiempo promedio | Tasa de éxito | Errores observados |
|---|---|---|---|
| Conectar wallet | | | |
| Ver balance | | | |
| Explorar NFTs | | | |
| Realizar puja | | | |
| Ver historial transacciones | | | |
| Ver historial pujas | | | |
| Verificar mensaje de error | | | |
| Confirmar acción crítica | | | |

**Satisfacción general (escala 1–5):** _[TODO]_

**Número de participantes:** _[TODO]_

### Observaciones Cualitativas

> _[TODO: Agregar hallazgos, citas de usuarios, comportamientos inesperados observados durante las sesiones]_

### Conclusiones y Ajustes

> _[TODO: Indicar qué ajustes se aplicaron antes de la entrega final y cuáles quedarían para un hipotético Sprint 4]_

---

## Manual de Usuario

### Requisitos Previos

- Navegador web moderno (Chrome recomendado)
- Extensión [[MetaMask](https://metamask.io/)](https://metamask.io/) instalada
- Cuenta en MetaMask configurada en la red Sepolia Testnet (o red local para desarrollo)

> 💡 Si no tienes MetaMask, puedes explorar la app en **modo demo** — carga automáticamente una dirección de prueba sin necesidad de wallet real.

---

### 1. Conectar tu Wallet

1. Ingresa a la aplicación
2. En la pantalla de inicio, haz clic en **"Connect Wallet"**
3. MetaMask abrirá una ventana — selecciona tu cuenta y aprueba la conexión
4. Serás redirigido automáticamente al **Dashboard**

---

### 2. Dashboard Principal

Una vez conectado verás:

- **Balance CRD:** tu saldo actual de tokens ProjectToken (CRD)
- **Mis NFTs:** galería con todos los NFTs que posees
- **Subastas activas:** listado de subastas en curso
- **Historial de transacciones:** registro de todas tus transferencias de tokens CRD

---

### 3. Enviar Tokens CRD

1. Desde el Dashboard, haz clic en **"Enviar Tokens"** o ve a `/send`
2. Ingresa la dirección del destinatario (formato `0x...`)
3. Ingresa la cantidad de CRD a enviar
4. Aparecerá un **modal de confirmación** — revisa los datos y confirma
5. Aprueba la transacción en MetaMask

---

### 4. Ver Detalle de un NFT

1. En la sección "Mis NFTs" del Dashboard, haz clic sobre cualquier NFT
2. Serás llevado a `/nft/[id]` con:
   - Imagen y metadata del NFT
   - Opciones disponibles según si eres el owner: **Transferir NFT** o **Crear Subasta**

---

### 5. Transferir un NFT

1. En el detalle del NFT, haz clic en **"Transferir NFT"**
2. Ingresa la dirección del destinatario
3. Confirma en el modal de confirmación
4. Aprueba la transacción en MetaMask

---

### 6. Crear una Subasta

1. En el detalle del NFT (siendo el owner), haz clic en **"Crear Subasta"**
2. Ingresa el precio inicial en CRD y la duración en horas
3. Aprueba el NFT al marketplace en MetaMask
4. Confirma la creación — la subasta aparecerá en el Dashboard

---

### 7. Participar en una Subasta

1. Desde el Dashboard, haz clic en una subasta activa → `/auction/[id]`
2. Verás: puja actual más alta, tiempo restante e historial de pujas
3. Para pujar:
   - Ingresa tu monto (debe superar la puja actual)
   - Aprueba los tokens CRD en MetaMask
   - Confirma en el modal — tu puja quedará registrada
4. Si otro usuario te supera, recibirás automáticamente la devolución de tus tokens

---

### 8. Ver Historial de Transacciones

1. En el Dashboard, dirígete a la sección **"Historial de Transacciones"**
2. Verás todas tus transferencias de tokens CRD con: fecha, dirección del destinatario y monto

---

### 9. Ver Historial de Pujas

1. Ingresa al detalle de cualquier subasta → `/auction/[id]`
2. En la sección **"Historial de Pujas"** verás todas las pujas registradas con la dirección del pujador y el monto ofrecido

---

### 10. Mensajes de Error

Si ocurre un problema, la app mostrará un mensaje de error claro indicando qué salió mal. Casos comunes:

| Situación | Mensaje |
|---|---|
| Fondos CRD insuficientes | "No tienes suficientes tokens CRD para esta acción" |
| Wallet desconectada | "Conecta tu wallet para continuar" |
| Transacción rechazada en MetaMask | "La transacción fue cancelada" |
| Error de red | "Error de conexión. Verifica tu red e intenta de nuevo" |

---

### 11. Confirmación de Acciones Críticas

Antes de ejecutar cualquier acción irreversible (transferir NFT, enviar tokens, crear subasta, pujar), aparecerá un **modal de confirmación** con el resumen de la acción. Debes confirmar explícitamente antes de que se envíe la transacción a la blockchain.

---

## Despliegue de la Aplicación

### URL de la Aplicación

> 🔗 **[TODO: Agregar link de Vercel aquí]**

### Plataforma

| Capa | Plataforma |
|---|---|
| Frontend | Vercel (integración nativa con Next.js) |
| Contratos | Ethereum Sepolia Testnet |
| Imágenes / Metadata NFTs | IPFS |

### Proceso de Despliegue

#### Frontend en Vercel (Automático)

El frontend se despliega automáticamente con cada push a la rama `main` gracias a la integración de Vercel con GitHub:

1. Conectar el repositorio en [[vercel.com](https://vercel.com/)](https://vercel.com)
2. Configurar las variables de entorno (ver tabla abajo)
3. Cada push a `main` dispara un deploy automático

```bash
# Alternativa: despliegue manual con CLI
npm install -g vercel
vercel --prod
```

#### Variables de Entorno en Vercel

Configurar en **Vercel → Settings → Environment Variables:**

```
NEXT_PUBLIC_WALLET_CONNECT_PROJECT_ID=
NEXT_PUBLIC_PROJECT_TOKEN_ADDRESS=
NEXT_PUBLIC_NFT_COLLECTION_ADDRESS=
NEXT_PUBLIC_MARKETPLACE_ADDRESS=
```

#### Contratos en Sepolia Testnet

```bash
cd contracts

# Configurar .env con:
# PRIVATE_KEY=
# SEPOLIA_RPC_URL=
# ETHERSCAN_API_KEY=

npx hardhat run scripts/deploy.ts --network sepolia
```

El script genera automáticamente `src/lib/deployed-addresses.json` con las direcciones para el frontend.

#### Direcciones de Contratos Desplegados

| Contrato | Dirección en Sepolia |
|---|---|
| ProjectToken (CRD) | `[TODO]` |
| NFTCollection | `[TODO]` |
| NFTMarketplace | `[TODO]` |

---

## Evidencias de Ceremonias

### Sprint Planning

> _[TODO: Agregar fecha, participantes, objetivos definidos y link a grabación o acta]_

### Daily Standups

> _[TODO: Agregar frecuencia, formato y link a evidencias]_

### Sprint Review (para el cliente)

> _[TODO: Agregar fecha, participantes, demo realizada y feedback del cliente]_

### Sprint Retrospective

> _[TODO: Agregar fecha, qué salió bien, qué mejorar y acciones concretas]_

---

## Arquitectura del Sistema

```
┌──────────────────────────┐
│      Usuario Web3        │
└─────────────┬────────────┘
              ▼
┌─────────────────────────────────────────┐
│ Frontend Next.js (App Router)           │
│ /  ·  /dashboard  ·  /send             │
│ /nft/[id]  ·  /auction/[id]            │
└──────────────────┬──────────────────────┘
                   ▼
┌─────────────────────────────────────────┐
│ Hooks (Wagmi + Viem)                    │
│ useWallet · useNfts · useAuctions       │
│ usePlaceBid · useSendTokens · etc.      │
└──────────────────┬──────────────────────┘
                   ▼
┌─────────────────────────────────────────┐
│ Smart Contracts (Solidity 0.8.24)       │
│ ProjectToken (ERC-20)  ←──────────────┐ │
│ NFTCollection (ERC-721) ←───────────┐ │ │
│ NFTMarketplace (orquestador) ────────┘─┘ │
└─────────────────────────────────────────┘
```

### Relación entre Contratos

```
           NFTMarketplace
          (Contrato Central)
          /               \
transferFrom()         transferFrom()
(mueve tokens)         (mueve NFTs)
     |                       |
ProjectToken           NFTCollection
  (ERC-20)              (ERC-721)
```

---

*Última actualización: Sprint 3 — Producto Final*