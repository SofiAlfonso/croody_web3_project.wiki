# Caso de Negocio — Sprint 1

> Para el Sprint 1 se deben desarrollar las secciones 1, 2 y 3 del Esquema del Caso de Negocio.

---

## Sección 1. Descripción del Negocio

### Descripción del Negocio

Croody es una plataforma de bienestar gamificado que opera bajo el lema **"Emotional Software for the Bureaucratic Age"**. Su ecosistema digital (actualmente en v2.0) integra un compañero de IA llamado **Buddy**, una moneda virtual propia llamada **Luks**, y una tienda digital donde los usuarios pueden adquirir ítems y paquetes de Luks.

Con más de **10,000 usuarios activos** y **2.5 millones de transacciones en Luks** procesadas, Croody busca expandir su ecosistema hacia el mundo Web3. El **Croody NFT Marketplace** es la nueva extensión de la plataforma: un marketplace tipo eBay donde los usuarios pueden crear, comprar, vender y subastar activos digitales (NFTs) utilizando un token propio (CRD/ProjectToken) como moneda de intercambio, operando sobre la blockchain de Ethereum (red de pruebas Sepolia).

Esta expansión permite a Croody ofrecer a sus usuarios una forma de poseer, intercambiar y coleccionar activos digitales únicos dentro de su ecosistema gamificado.

### Misión

Mejorar el bienestar de las personas a través de software emocional y gamificado, integrando tecnologías emergentes como blockchain y NFTs para ofrecer experiencias digitales únicas, transparentes y descentralizadas dentro del ecosistema Croody.

### Visión

Ser la plataforma de referencia que conecta bienestar personal con economía digital, donde los usuarios no solo mejoran su calidad de vida sino que también participan activamente en un ecosistema de activos digitales accesible, seguro y con valor real dentro de la comunidad Croody.

### Propuesta de valor

- **Ecosistema integrado:** el NFT Marketplace se conecta con la economía existente de Luks y el ecosistema Croody, dando más utilidad a los activos de los usuarios.
- **Simplicidad:** interfaz moderna y amigable que reduce la fricción de entrada al mundo Web3.
- **Token propio (CRD):** economía interna que permite transacciones sin depender directamente de ETH para las operaciones del marketplace.
- **Subastas tipo eBay:** un modelo de comercio conocido y probado, adaptado al mundo de los activos digitales.
- **Transparencia:** todas las transacciones son verificables on-chain (Ethereum Sepolia).

---

## Sección 2. Análisis del Mercado

### Investigación de mercado

El mercado de NFTs experimentó un auge significativo entre 2021 y 2022, con plataformas como OpenSea superando los $30 mil millones en volumen de transacciones. Aunque el mercado se ha corregido desde entonces, la tecnología subyacente sigue siendo relevante y se está integrando cada vez más en sectores como gaming, arte digital, música, fitness y certificaciones.

**Fuentes y tendencias:**
- Según DappRadar, el volumen de trading de NFTs en 2024 fue de aproximadamente $8.7 mil millones, mostrando una estabilización del mercado tras la corrección.
- El informe de Chainalysis 2024 destaca que los NFTs están migrando hacia casos de uso con utilidad real (membresías, acceso a eventos, certificaciones, logros gamificados).
- La blockchain de Ethereum sigue dominando el mercado NFT con más del 60% de las transacciones.
- La intersección entre fitness/bienestar y blockchain (Move-to-Earn, logros como NFTs) ha demostrado tracción con proyectos como STEPN y Sweatcoin.

### Segmentación del mercado

| Segmento | Descripción | Necesidades |
|---|---|---|
| Usuarios actuales de Croody | Usuarios activos del ecosistema Croody/Buddy que ya manejan Luks | Nuevas formas de usar sus Luks, coleccionables digitales, recompensas únicas |
| Creadores digitales | Artistas, diseñadores e ilustradores que buscan monetizar su trabajo | Herramientas de minting fáciles, baja barrera de entrada, visibilidad |
| Coleccionistas | Personas interesadas en adquirir y acumular activos digitales únicos | Catálogo diverso, subastas competitivas, verificabilidad de autenticidad |
| Entusiastas Web3 | Usuarios familiarizados con blockchain que buscan nuevas plataformas | Integración con wallets populares, transparencia, token nativo |
| Estudiantes y académicos | Personas explorando blockchain como tecnología educativa | Interfaz amigable, red de pruebas (testnet), bajo costo de experimentación |

### Clientes objetivo

**Perfil principal:** jóvenes entre 18 y 35 años, con interés en tecnología, bienestar, arte digital o finanzas descentralizadas. Familiarizados con el ecosistema Croody o dispuestos a unirse, y con experiencia o curiosidad por el uso de billeteras digitales (MetaMask).

**Insights clave:**
- Los usuarios actuales de Croody ya están habituados a una economía virtual (Luks), lo que facilita la adopción de tokens blockchain.
- Prefieren plataformas con interfaz limpia y proceso de onboarding sencillo.
- Valoran la transparencia en costos y comisiones.
- Buscan comunidades activas donde puedan descubrir nuevos creadores.
- Están dispuestos a usar redes de prueba (testnet) para experimentar antes de invertir en mainnet.

---

## Sección 3. Producto o Servicio

### 3.1 Descripción del Producto / Servicio

**¿Qué es Croody NFT Marketplace?**

Croody NFT Marketplace es una extensión Web3 del ecosistema Croody. Funciona como una mini-plataforma tipo eBay donde los usuarios pueden comprar, vender y subastar activos digitales (NFTs) utilizando un token propio como moneda de intercambio. Opera sobre la blockchain de Ethereum (red de pruebas Sepolia) y combina contratos inteligentes con una interfaz web moderna.

**Componentes Principales**

**1. Billetera Digital (Wallet)**
- Token propio `ProjectToken` (ERC-20) como moneda nativa del marketplace
- Balance en tiempo real con actualización automática
- Transferencias P2P: envío de tokens a otros usuarios
- Visualización y gestión de NFTs en posesión del usuario

**2. Colección de NFTs (ERC-721)**
- Creación / Minting de NFTs propios con metadata e imagen almacenados en IPFS
- Exploración de la colección disponible en el marketplace
- Transferencia directa de NFTs a otras direcciones

**3. Marketplace con Sistema de Subastas**
- Compra directa: adquisición de NFTs a precio fijo pagando con `ProjectToken`
- Subastas tipo eBay con tiempo límite y sistema de pujas
- Finalización automática: al terminar el tiempo, el NFT pasa al ganador y el vendedor recibe los tokens
- Devolución automática de tokens a pujadores que no ganan

**Stack Tecnológico**

| Capa | Tecnologías |
|---|---|
| Frontend | Next.js 16 · React 19 · TypeScript 5 · Tailwind CSS 4 |
| Blockchain | Solidity 0.8.24 · Hardhat · OpenZeppelin 5.0 |
| Conexión Web3 | Wagmi · Viem · RainbowKit (MetaMask, WalletConnect) |
| Almacenamiento | IPFS (metadata/imágenes NFT) · Firebase/Supabase (datos off-chain) |
| Infraestructura | Ethereum Sepolia Testnet · Vercel |

### 3.2 Propuesta de Valor

Croody NFT Marketplace resuelve el problema de la complejidad en el acceso al mercado de NFTs. Mientras que plataformas existentes como OpenSea o Rarible pueden resultar intimidantes para usuarios nuevos, Croody ofrece:

1. **Experiencia simplificada:** conexión con un clic vía MetaMask, sin necesidad de configuraciones complejas.
2. **Economía interna con CRD:** los usuarios operan con un token propio, lo que permite un ecosistema controlado y predecible para las transacciones.
3. **Continuidad con Croody:** los usuarios que ya conocen la economía de Luks encontrarán un modelo familiar adaptado a blockchain.
4. **Modelo de subastas familiar:** inspirado en eBay, un modelo que millones de personas ya conocen y entienden.
5. **Seguridad por diseño:** contratos inteligentes auditables basados en estándares OpenZeppelin, con liquidación automática de subastas.
6. **Entorno de pruebas:** al operar en Sepolia Testnet, permite a los usuarios experimentar sin riesgo financiero real.

**Beneficios clave para el cliente:**
- Crear y vender NFTs sin conocimiento técnico profundo
- Participar en subastas competitivas con reglas claras y automatizadas
- Gestionar su portafolio de activos digitales desde un solo lugar
- Transferir tokens y NFTs de forma directa a otros usuarios
