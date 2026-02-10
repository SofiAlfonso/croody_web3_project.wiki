# 1. Descripción del Problema y Solución Software

## Problema
Actualmente el intercambio de activos digitales (tokens y NFTs) se realiza principalmente a través de plataformas centralizadas que custodian los fondos de los usuarios.  
Este enfoque genera múltiples inconvenientes:

- Pérdida de control sobre los activos
- Altas comisiones por intermediación
- Riesgos de seguridad y hackeos
- Falta de transparencia en las transacciones
- Dependencia de terceros para validar operaciones

Además, estas soluciones contradicen los principios de la Web3, donde los usuarios deberían mantener la propiedad y custodia total de sus activos digitales y poder interactuar directamente con la blockchain sin intermediarios.

## Solución Propuesta
Se propone el desarrollo de una aplicación web descentralizada (DApp) sobre la red Ethereum que integre en un único ecosistema los principales servicios necesarios para la gestión de activos digitales.

La plataforma contará con los siguientes módulos:

### Wallet no custodial
Permite a los usuarios conectar su billetera (MetaMask o WalletConnect) y firmar transacciones localmente desde el navegador.  
El sistema nunca almacena ni gestiona llaves privadas, garantizando seguridad y soberanía total del usuario sobre sus fondos.

### Token nativo (ERC20)
Se implementará una moneda digital propia del proyecto que funcionará como medio de intercambio dentro del ecosistema.  
Los usuarios podrán consultar su saldo en tiempo real y realizar transferencias P2P entre direcciones blockchain.

### Gestión de NFTs (ERC721)
Los usuarios podrán visualizar, enviar y recibir coleccionables digitales directamente desde su wallet.  
Los metadatos de los NFTs se almacenarán en IPFS para garantizar descentralización y disponibilidad.

### Marketplace de subastas
Se integrará un mercado tipo eBay especializado en NFTs donde:
- Los vendedores pueden publicar activos
- Los compradores pueden realizar pujas
- Las subastas tienen duración configurable
- El NFT se transfiere automáticamente al ganador
- El pago se envía automáticamente al vendedor
- Se permite cancelación o venta inmediata por precio objetivo

Toda la lógica será ejecutada mediante smart contracts, eliminando intermediarios y garantizando transparencia.

Esta solución proporciona seguridad, descentralización, trazabilidad y control total de los activos digitales por parte de los usuarios.

---

# 2. Personas y roles del proyecto

| Nombre | Rol | Responsabilidades |
|--------|-------|------------------|
| Ana Sofia Alfonso Moncada | UX Designer | Interaction Design and user experience |
| Juan Nicolás Vasquez Ocampo | SCRUM MASTER | Leadership and team management |
| Mateo Garcia Carreño | Frontend | UI implementation and Web3 integration |
| Mateo Sanz Medina | Backend & QA | System integration and services |
| Samuel Henao Castrillón | Backend & QA| Smart contract integration and server-side logic |

---

# 3. Público Objetivo y Contexto

## Usuarios principales

### Usuario estándar
Persona que utiliza la aplicación principalmente como una billetera digital para administrar sus activos criptográficos.  
Interactúa con el sistema para consultar su saldo, enviar y recibir tokens, y gestionar sus NFTs de forma segura.  
No necesariamente participa activamente en el mercado, pero requiere una experiencia sencilla y confiable.

### Creador de NFTs
Artistas, diseñadores, músicos o desarrolladores que generan contenido digital propio y desean comercializarlo como coleccionables digitales.  
Utilizan la plataforma para mintear NFTs, publicarlos en subastas y recibir pagos automáticos sin intermediarios.  
Buscan autonomía, trazabilidad de propiedad y monetización directa de su trabajo.

### Comprador / Postor
Usuarios interesados en adquirir NFTs por colección, inversión o uso personal.  
Exploran el marketplace, analizan activos disponibles y realizan pujas en subastas.  
Requieren transparencia en precios, seguridad en las transacciones y transferencia automática de propiedad.

## Usuarios secundarios

### Desarrolladores blockchain
Pueden integrarse al ecosistema para extender funcionalidades, auditar contratos o desarrollar nuevas herramientas sobre la plataforma.

### Startups o comunidades Web3
Organizaciones interesadas en utilizar el token o el marketplace como base para sus propios proyectos digitales o económicos.

---

## Contexto tecnológico

El sistema se implementará como una aplicación descentralizada (DApp) bajo el paradigma Web3, donde la lógica de negocio se ejecuta principalmente en la blockchain y los usuarios mantienen el control directo de sus activos mediante wallets no custodiales.  
Para su funcionamiento, la plataforma interactúa con los siguientes componentes tecnológicos:

### Hardware
- **Computadores personales y portátiles:** dispositivos principales para acceder a la aplicación web con todas sus funcionalidades, como gestión de tokens, creación de NFTs y participación en subastas.
- **Dispositivos móviles:** permiten el acceso ligero para consulta de saldos, visualización de activos y seguimiento de subastas desde cualquier ubicación.

### Software
- **Navegadores web modernos (Chrome, Brave, Firefox):** entorno de ejecución de la DApp, donde se carga la interfaz gráfica y se establece la conexión con la blockchain.
- **Wallets como MetaMask o WalletConnect:** herramientas de autenticación y firma criptográfica que permiten a los usuarios aprobar transacciones de forma segura sin exponer sus llaves privadas.
- **Frontend Web3 (DApp):** interfaz desarrollada con tecnologías web que conecta al usuario con los smart contracts mediante librerías blockchain, permitiendo enviar transacciones y consultar información on-chain.

### Infraestructura blockchain
- **Smart Contracts:** programas desplegados en Ethereum que implementan la lógica del negocio, incluyendo el token ERC20, la gestión de NFTs (ERC721) y el marketplace de subastas.
- **Red Ethereum (Testnet):** red descentralizada donde se almacenan las transacciones y estados del sistema, garantizando inmutabilidad, seguridad y transparencia durante el desarrollo y pruebas.
- **IPFS:** sistema de almacenamiento distribuido utilizado para guardar archivos y metadatos de los NFTs, evitando depender de servidores centralizados.


<img width="1071" height="410" alt="image" src="https://github.com/user-attachments/assets/44f2f8c3-4910-46d9-939a-17955baf213a" />


---

# 4. Proceso de Interacción

A continuación, se describe cómo cada tipo de usuario interactúa con la plataforma y cuáles son sus objetivos principales dentro del ecosistema.

---

## Usuario estándar

El usuario estándar utiliza la plataforma como una billetera digital para gestionar sus activos criptográficos y participar ocasionalmente en el mercado de NFTs.  
Su objetivo principal es administrar sus tokens y coleccionables de forma segura y descentralizada.

Flujo de interacción:

1. Accede a la aplicación web desde su navegador
2. Conecta su wallet (MetaMask o WalletConnect)
3. Consulta su saldo de tokens en tiempo real
4. Envía y recibe tokens mediante transferencias P2P
5. Visualiza, envía y recibe NFTs dentro del ecosistema
6. Explora el marketplace y participa en subastas si lo desea
7. Firma todas las transacciones localmente desde su wallet

---

## Creador / Vendedor de NFTs

El creador es un usuario que genera contenido digital propio (arte, música, ilustraciones, coleccionables, etc.) y desea comercializarlo mediante tecnología blockchain.  
Su objetivo es tokenizar sus activos como NFTs y venderlos en el marketplace sin intermediarios.

Flujo de interacción:

1. Conecta su wallet a la plataforma
2. Crea (mintea) un NFT registrándolo en la blockchain
3. Almacena los metadatos del activo en IPFS
4. Define las condiciones de venta:
   - precio inicial
   - duración de la subasta
   - precio objetivo de venta inmediata (opcional)
5. Publica el NFT en el marketplace
6. Puede cancelar la subasta antes de finalizar si lo desea
7. Recibe automáticamente los fondos cuando el NFT es vendido

---

## Comprador / Postor

El comprador o postor es un usuario interesado en adquirir NFTs para colección, uso personal o inversión.  
Busca explorar los activos disponibles y participar en subastas de manera transparente y segura.

Flujo de interacción:

1. Conecta su wallet
2. Explora el catálogo de NFTs disponibles en el marketplace
3. Consulta información del activo (precio actual, tiempo restante, historial de pujas)
4. Realiza pujas sobre los NFTs de interés
5. Espera el cierre automático de la subasta
6. Si resulta ganador:
   - el NFT se transfiere automáticamente a su wallet
   - el pago se ejecuta de forma automática mediante smart contracts

---

# 5. Glosario

- **Blockchain:** Registro distribuido, descentralizado e inmutable donde se almacenan transacciones de forma segura y verificable.

- **Smart Contract:** Programa desplegado en la blockchain que ejecuta reglas de negocio automáticamente sin intermediarios.

- **DApp (Decentralized Application):** Aplicación que opera sobre una red blockchain y cuya lógica principal se ejecuta mediante smart contracts.

- **Wallet:** Billetera digital que permite a los usuarios almacenar claves criptográficas, firmar transacciones y gestionar activos digitales.

- **Wallet no custodial:** Tipo de wallet donde el usuario mantiene el control exclusivo de sus llaves privadas, sin que un servidor externo las almacene.

- **Token (ERC20):** Activo digital fungible que representa una unidad de valor intercambiable dentro de la red Ethereum.

- **NFT (ERC721):** Token no fungible que representa un activo digital único con identidad y propiedad verificables.

- **Marketplace:** Plataforma digital donde los usuarios pueden comprar, vender o intercambiar activos digitales.

- **Subasta:** Mecanismo de venta en el que múltiples usuarios realizan pujas por un activo durante un tiempo determinado.

- **Puja (Bid):** Oferta económica realizada por un usuario para intentar adquirir un NFT en una subasta.

- **Transacción P2P:** Transferencia directa de activos entre dos usuarios sin intermediarios.

- **MetaMask:** Wallet no custodial que permite a los usuarios interactuar con aplicaciones Web3 desde el navegador.

- **IPFS (InterPlanetary File System):** Sistema de almacenamiento distribuido utilizado para guardar archivos y metadatos de forma descentralizada.

- **Testnet:** Red de prueba de Ethereum utilizada para desarrollar y validar aplicaciones sin usar dinero real.

- **Gas:** Costo computacional necesario para ejecutar operaciones y transacciones en la blockchain de Ethereum.
