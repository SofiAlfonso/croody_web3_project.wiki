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