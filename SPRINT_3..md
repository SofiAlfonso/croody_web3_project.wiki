<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Desarrollo MVP — Sprint 3</h1>
<blockquote>
<p><strong>Entregable:</strong> Un desarrollo funcional mínimo viable (MVP) que contenga las funcionalidades planeadas en el Sprint 3.</p>
</blockquote>
<hr>
<h2>Sprint Goal</h2>
<p>Concluir y pulir la implementación del producto, incorporando las funcionalidades finales comprometidas: historial de transacciones, historial de pujas, mensajes de error claros y confirmación de acciones críticas. Este sprint busca dejar el producto listo para despliegue y entrega al cliente.</p>
<hr>
<h2>Cumplimiento Funcional</h2>
<h3>Historias de Usuario — Sprint 3</h3>

HU | Funcionalidad | Estado | Notas
-- | -- | -- | --
HU-06 | Ver historial de transacciones | ✅ Implementada | El usuario puede ver todas sus transacciones de tokens CRD
HU-16 | Ver historial de pujas | ✅ Implementada | El usuario puede consultar el historial de pujas por subasta
HU-19 | Mensajes de error claros | ✅ Implementada | Feedback visual ante errores de red, wallet o contrato
HU-20 | Confirmar acciones críticas | ✅ Implementada | Modal de confirmación antes de acciones irreversibles (transferir, pujar, etc.)


<h3>Documentación del Proceso</h3>
&lt;!-- TODO: Agregar capturas del panel de Vercel o pipeline CI/CD si aplica --&gt;
<blockquote>
<p><em>[Agregar evidencia del despliegue: screenshot del dashboard de Vercel, logs de deploy, etc.]</em></p>
</blockquote>
<hr>
<h2>Evidencias de Ceremonias</h2>
<h3>Sprint Planning</h3>
&lt;!-- TODO: Agregar link a grabación o acta --&gt;
<blockquote>
<p><em>[Fecha, participantes, objetivos definidos, link a evidencia]</em></p>
</blockquote>
<h3>Daily Standups</h3>
&lt;!-- TODO: Agregar resumen o link a evidencias --&gt;
<blockquote>
<p><em>[Frecuencia, formato utilizado, link a evidencias]</em></p>
</blockquote>
<h3>Sprint Review</h3>
&lt;!-- TODO: Agregar link a grabación o acta --&gt;
<blockquote>
<p><em>[Fecha, participantes, demo realizada, feedback del cliente]</em></p>
</blockquote>
<h3>Sprint Retrospective</h3>
&lt;!-- TODO: Agregar link a grabación o acta --&gt;
<blockquote>
<p><em>[Fecha, participantes, qué salió bien, qué mejorar, acciones concretas]</em></p>
</blockquote>
<hr>
<h2>Arquitectura del Sistema (Referencia)</h2>
<pre><code>┌──────────────────────────┐
│      Usuario Web3        │
└─────────────┬────────────┘
              ▼
┌─────────────────────────────────────────┐
│ Frontend Next.js (App Router)           │
│ / · /dashboard · /send                  │
│ /nft/[id] · /auction/[id]              │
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
│ ProjectToken (ERC-20)                   │
│ NFTCollection (ERC-721)                 │
│ NFTMarketplace                          │
└─────────────────────────────────────────┘
</code></pre>
<hr>
<p><em>Última actualización: Sprint 3 — Producto Final</em></p></body></html><!--EndFragment-->
</body>
</html># Desarrollo MVP — Sprint 3

> **Entregable:** Un desarrollo funcional mínimo viable (MVP) que contenga las funcionalidades planeadas en el Sprint 3.

---

## Sprint Goal

Concluir y pulir la implementación del producto, incorporando las funcionalidades finales comprometidas: historial de transacciones, historial de pujas, mensajes de error claros y confirmación de acciones críticas. Este sprint busca dejar el producto listo para despliegue y entrega al cliente.

---

## Cumplimiento Funcional

### Historias de Usuario — Sprint 3

| HU | Funcionalidad | Estado | Notas |
|---|---|---|---|
| HU-06 | Ver historial de transacciones | ✅ Implementada | El usuario puede ver todas sus transacciones de tokens CRD |
| HU-16 | Ver historial de pujas | ✅ Implementada | El usuario puede consultar el historial de pujas por subasta |
| HU-19 | Mensajes de error claros | ✅ Implementada | Feedback visual ante errores de red, wallet o contrato |
| HU-20 | Confirmar acciones críticas | ✅ Implementada | Modal de confirmación antes de acciones irreversibles (transferir, pujar, etc.) |

---

## Gestión Técnica del Desarrollo

### Uso de Git

- Repositorio: [[croody_web3_project](https://github.com/SofiAlfonso/croody_web3_project)](https://github.com/SofiAlfonso/croody_web3_project)
- Ramas utilizadas por historia de usuario
- Pull Requests revisados antes de hacer merge a `main`
- Commits atómicos con mensajes descriptivos

### Estado del Backlog

- **Sprint 3:** 4 historias de usuario — todas implementadas
- **Sprints anteriores cerrados:** ✅
- **Items en Done (acumulado):** 26+

---

## Caso de Negocio — Versión Final

### Sección 6: Viabilidad del Proyecto

#### Análisis de Viabilidad

**Viabilidad Técnica**

El proyecto fue desarrollado con tecnologías modernas y ampliamente soportadas (Next.js 16, Solidity 0.8.24, Hardhat, OpenZeppelin). Los smart contracts siguen estándares auditados (ERC-20, ERC-721) con protecciones contra ataques de reentrancia. El stack es mantenible y escalable.

**Viabilidad Operativa**

<!-- TODO: Completar con análisis del equipo -->
> _[Describir aquí cómo el equipo puede mantener y operar el sistema a futuro, recursos necesarios, curva de aprendizaje para usuarios, etc.]_

**Análisis Costo-Beneficio**

<!-- TODO: Completar con datos financieros del equipo -->
> _[Incluir aquí costos de desarrollo, costos de operación en red de pruebas vs mainnet, beneficios esperados del marketplace, comparación con alternativas]_

#### Conclusión

<!-- TODO: Completar con conclusión coherente al análisis -->
> _[La conclusión debe responder si el proyecto es viable técnica y económicamente, y qué se recomienda como siguiente paso]_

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

<!-- TODO: Pegar aquí el output de los tests o captura de pantalla -->
> _[Agregar aquí los resultados de la ejecución de pruebas: número de tests pasados, cobertura, etc.]_

---

## Pruebas de Usabilidad

### Protocolo Aplicado

Las pruebas se realizaron siguiendo el protocolo definido en el Sprint 2 (`S2_protocolo_de_pruebas_de_usabilidad`).

**Participantes:** <!-- TODO: Número y perfil de participantes -->

**Tareas evaluadas:**

1. Conectar wallet con MetaMask
2. Ver balance de tokens CRD en el dashboard
3. Explorar NFTs propios y acceder al detalle
4. Realizar una puja en una subasta activa
5. Ver el historial de transacciones
6. Ver el historial de pujas
7. Provocar un error y verificar el mensaje mostrado
8. Ejecutar una acción crítica y verificar la confirmación

### Resultados

<!-- TODO: Completar con datos reales recopilados -->

| Tarea | Tiempo promedio | Tasa de éxito | Errores observados |
|---|---|---|---|
| Conectar wallet | | | |
| Ver balance | | | |
| Explorar NFTs | | | |
| Realizar puja | | | |
| Ver historial transacciones | | | |
| Ver historial pujas | | | |

**Satisfacción general (escala 1–5):** <!-- TODO -->

### Observaciones Cualitativas

<!-- TODO: Agregar hallazgos, citas de usuarios, comportamientos inesperados -->
> _[Describir aquí patrones observados, puntos de confusión, comentarios destacados de los participantes]_

### Conclusiones y Ajustes

<!-- TODO: Completar -->
> _[Indicar qué ajustes se aplicaron antes de la entrega final y cuáles quedarían para un hipotético Sprint 4 por su complejidad]_

---

## Manual de Usuario

### Requisitos Previos

- Navegador web moderno (Chrome recomendado)
- Extensión [[MetaMask](https://metamask.io/)](https://metamask.io/) instalada
- Cuenta en MetaMask con acceso a la red local o Sepolia Testnet

---

### 1. Conectar tu Wallet

1. Ingresa a la aplicación en `[URL de despliegue]`
2. En la pantalla de inicio, haz clic en **"Connect Wallet"**
3. MetaMask abrirá una ventana — selecciona tu cuenta y aprueba la conexión
4. Serás redirigido automáticamente al **Dashboard**

> 💡 Si no tienes MetaMask, puedes usar el **modo demo** que carga una dirección de prueba automáticamente.

---

### 2. Dashboard Principal

Una vez conectado verás:

- **Balance CRD:** tu saldo actual de tokens ProjectToken (CRD)
- **Mis NFTs:** galería con todos los NFTs que posees
- **Subastas activas:** listado de subastas en curso

---

### 3. Enviar Tokens CRD

1. Desde el Dashboard, haz clic en **"Enviar Tokens"** o ve a `/send`
2. Ingresa la dirección del destinatario (formato `0x...`)
3. Ingresa la cantidad de CRD a enviar
4. Confirma la acción en el modal de confirmación
5. Aprueba la transacción en MetaMask

---

### 4. Ver detalle de un NFT

1. En la sección "Mis NFTs" del Dashboard, haz clic sobre cualquier NFT
2. Serás llevado a `/nft/[id]` con:
   - Imagen y metadata del NFT
   - Opciones: **Transferir NFT** o **Crear Subasta**

---

### 5. Crear una Subasta

1. En el detalle del NFT (siendo el owner), haz clic en **"Crear Subasta"**
2. Ingresa el precio inicial y la duración en horas
3. Aprueba el NFT al marketplace en MetaMask
4. Confirma la creación de la subasta

---

### 6. Ver y Participar en Subastas

1. Desde el Dashboard, haz clic en una subasta activa
2. Serás llevado a `/auction/[id]` con:
   - Puja actual más alta
   - Tiempo restante
   - Historial de pujas
3. Para pujar: ingresa tu monto, aprueba los tokens en MetaMask y confirma

---

### 7. Ver Historial de Transacciones

1. En el Dashboard, ve a la sección **"Historial de Transacciones"**
2. Verás todas tus transferencias de tokens CRD: fecha, destinatario y monto

---

### 8. Ver Historial de Pujas

1. Ingresa al detalle de cualquier subasta en `/auction/[id]`
2. En la sección **"Historial de Pujas"** verás todas las pujas registradas con dirección del pujador y monto

---

### 9. Mensajes de Error

Si ocurre un problema (red caída, fondos insuficientes, wallet desconectada), la app mostrará un mensaje de error claro indicando qué salió mal y qué hacer.

---

### 10. Confirmación de Acciones Críticas

Antes de ejecutar acciones irreversibles (transferir NFT, enviar tokens, finalizar subasta), aparecerá un **modal de confirmación** con el resumen de la acción. Debes confirmar explícitamente antes de proceder.

---

## Despliegue de la Aplicación

### URL de la Aplicación

> 🔗 **[Agregar link aquí]**

### Plataforma de Despliegue

**Frontend:** Vercel (integración nativa con Next.js)

**Contratos:** <!-- TODO: Indicar si están en Sepolia Testnet o red local -->

### Proceso de Despliegue

#### Frontend en Vercel

```bash
# Opción 1: Despliegue automático via GitHub
# Conectar el repositorio en vercel.com — cada push a main despliega automáticamente

# Opción 2: Despliegue manual con CLI
npm install -g vercel
vercel --prod
```

#### Variables de Entorno en Vercel

Configurar en el panel de Vercel → Settings → Environment Variables:

```
NEXT_PUBLIC_WALLET_CONNECT_PROJECT_ID=
NEXT_PUBLIC_PROJECT_TOKEN_ADDRESS=
NEXT_PUBLIC_NFT_COLLECTION_ADDRESS=
NEXT_PUBLIC_MARKETPLACE_ADDRESS=
```

#### Contratos en Sepolia Testnet

```bash
cd contracts
npx hardhat run scripts/deploy.ts --network sepolia
```

<!-- TODO: Agregar direcciones de contratos desplegados -->
| Contrato | Dirección en Sepolia |
|---|---|
| ProjectToken | `0x...` |
| NFTCollection | `0x...` |
| NFTMarketplace | `0x...` |

### Documentación del Proceso

<!-- TODO: Agregar capturas del panel de Vercel o pipeline CI/CD si aplica -->
> _[Agregar evidencia del despliegue: screenshot del dashboard de Vercel, logs de deploy, etc.]_

---

## Evidencias de Ceremonias

### Sprint Planning

<!-- TODO: Agregar link a grabación o acta -->
> _[Fecha, participantes, objetivos definidos, link a evidencia]_

### Daily Standups

<!-- TODO: Agregar resumen o link a evidencias -->
> _[Frecuencia, formato utilizado, link a evidencias]_

### Sprint Review

<!-- TODO: Agregar link a grabación o acta -->
> _[Fecha, participantes, demo realizada, feedback del cliente]_

### Sprint Retrospective

<!-- TODO: Agregar link a grabación o acta -->
> _[Fecha, participantes, qué salió bien, qué mejorar, acciones concretas]_

---

## Arquitectura del Sistema (Referencia)

```
┌──────────────────────────┐
│      Usuario Web3        │
└─────────────┬────────────┘
              ▼
┌─────────────────────────────────────────┐
│ Frontend Next.js (App Router)           │
│ / · /dashboard · /send                  │
│ /nft/[id] · /auction/[id]              │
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
│ ProjectToken (ERC-20)                   │
│ NFTCollection (ERC-721)                 │
│ NFTMarketplace                          │
└─────────────────────────────────────────┘
```

---

*Última actualización: Sprint 3 — Producto Final*