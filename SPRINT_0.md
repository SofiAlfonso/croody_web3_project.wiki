# Weeklies
* [weekly 29/01/2026](weekly_29-01-2026)

# Product Owner Meetings
* [PO Meeting 31/01/2026](#)

# Retrospective
* [Retro S0](#)

# Entregables

## Definición del Producto

> ### [Generalidades del proyecto](#)

#### 1. Descripción del Problema y Solución Software

##### Problema
Actualmente el intercambio de activos digitales (tokens y NFTs) se realiza principalmente a través de plataformas centralizadas que custodian los fondos de los usuarios.  
Este enfoque genera múltiples inconvenientes:

- Pérdida de control sobre los activos
- Altas comisiones por intermediación
- Riesgos de seguridad y hackeos
- Falta de transparencia en las transacciones
- Dependencia de terceros para validar operaciones

Además, estas soluciones contradicen los principios de la Web3, donde los usuarios deberían mantener la propiedad y custodia total de sus activos digitales.

##### Solución Propuesta
Se propone el desarrollo de una aplicación web descentralizada (DApp) sobre la red Ethereum que integre:

- Wallet no custodial con firma de transacciones del lado del cliente
- Token nativo del sistema (ERC20) con transferencias P2P y saldo en tiempo real
- Gestión completa de NFTs (visualizar, enviar y recibir)
- Marketplace de subastas tipo eBay donde:
  - Los usuarios pueden publicar NFTs
  - Otros usuarios pueden realizar pujas
  - Las subastas tienen tiempo límite configurable
  - El NFT se transfiere automáticamente al ganador
  - El pago se envía automáticamente al vendedor
  - El vendedor puede cancelar la subasta o definir un precio objetivo de venta inmediata

Esta solución garantiza seguridad, descentralización, transparencia y control total de los activos por parte del usuario.

---

#### 2. Personas y roles del proyecto

| Nombre | Rol | Responsabilidades |
|--------|-------|------------------|
| Ana Sofia Alfonso Moncada | UX Designer | Interaction Design and user experience |
| Juan Nicolás Vasquez Ocampo | QA | Testing and validation of requirements |
| Mateo Garcia Carreño | Frontend | UI implementation and Web3 integration |
| Mateo Sanz Medina | Backend | System integration and services |
| Samuel Henao Castrillón | Backend | Smart contract integration and server-side logic |

---

#### 3. Público Objetivo y Contexto

##### Usuarios principales
- Traders de NFTs
- Creadores digitales
- Coleccionistas
- Usuarios interesados en Web3 y blockchain

##### Usuarios secundarios
- Desarrolladores blockchain
- Startups que deseen utilizar el token del ecosistema

##### Contexto tecnológico
El sistema interactúa con:

Hardware:
- Computadores personales
- Dispositivos móviles

Software:
- Navegadores web (Chrome, Brave, Firefox)
- Wallets como MetaMask o WalletConnect

Infraestructura:
- Smart Contracts desplegados en Ethereum Testnet

<img width="1174" height="285" alt="image" src="https://github.com/user-attachments/assets/55c91fd8-6b2c-4f34-8c02-dc96b87405c1" />

---

#### 4. Proceso de Interacción

##### Usuario estándar
1. Conecta su wallet al sistema
2. Visualiza saldo de tokens
3. Envía y recibe tokens P2P
4. Visualiza, envía y recibe NFTs dentro del ecosistema
5. Participa en subastas

##### Creador / Vendedor de NFTs
1. Mintea un NFT
2. Define precio inicial, duración y precio objetivo
3. Publica la subasta
4. Puede cancelarla antes de finalizar
5. Recibe automáticamente el pago si se vende

##### Comprador / Postor
1. Explora el marketplace
2. Realiza pujas sobre NFTs
3. Espera el cierre automático de la subasta
4. Si gana, el NFT se transfiere automáticamente a su wallet

---

#### 5. Glosario

- **Blockchain:** Registro distribuido e inmutable de transacciones
- **Smart Contract:** Programa que ejecuta reglas automáticamente en la blockchain
- **Wallet:** Billetera digital para firmar y enviar transacciones
- **DApp:** Aplicación descentralizada que opera sobre blockchain
- **Token (ERC20):** Activo digital fungible
- **NFT (ERC721):** Activo digital único no fungible
- **MetaMask:** Wallet no custodial para interactuar con Ethereum
- **Gas:** Costo computacional por ejecutar transacciones en la red


> ### [Determinación de necesidades](#)

> ### [User Story Mapping y Backlog del Producto](#)

## [Diseño de la Arquitectura](#)

## [Diseño de Interfaces](#)