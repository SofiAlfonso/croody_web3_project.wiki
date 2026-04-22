## Pruebas Automáticas de Software

### Estrategia general

Todas las funcionalidades entregadas en el Sprint 2 deben estar cubiertas por al menos **dos pruebas automáticas**: una para el happy path y otra para un flujo alternativo o de error.

### Tabla de estrategia de pruebas

Las pruebas de contratos se implementan con **Hardhat + Chai/Mocha**. Las pruebas de frontend e integración usan **Vitest** (compatible con Next.js 15+ y Wagmi). Las pruebas E2E usan **Playwright**.

| Funcionalidad | Tipo de Prueba | Herramienta | Justificación |
|---|---|---|---|
| `ProjectToken` — despliegue y mint inicial (happy path) | Unitaria | Hardhat + Chai | Verificar que el contrato se despliega con el nombre, símbolo y supply correcto. No depende de otros contratos. |
| `ProjectToken` — transferencia P2P entre wallets | Unitaria | Hardhat + Chai | Validar que `transfer()` descuenta el saldo del emisor y acredita al receptor correctamente, y que falla si el saldo es insuficiente. |
| `ProjectToken` — approve y allowance | Unitaria | Hardhat + Chai | El patrón `approve → transferFrom` es crítico para el marketplace; se prueba que el allowance se registra y se consume correctamente. |
| `NFTCollection` — mint de NFT con metadata | Unitaria | Hardhat + Chai | Verificar que el tokenId se incrementa, el owner es correcto y el tokenURI queda asignado. Flujo alternativo: mint sin URI válida. |
| `NFTMarketplace` — listado de NFT a precio fijo | Unitaria + Escenarios | Hardhat + Chai | Unitaria: listing exitoso. Escenarios: precio = 0, NFT no aprobado al marketplace, NFT ya listado. |
| `NFTMarketplace` — compra directa (`buyItem`) | Integración | Hardhat + Chai | Verificar el flujo completo: `approve` de tokens → `buyItem` → transferencia de tokens al vendedor y NFT al comprador. Flujo alternativo: tokens insuficientes. |
| `NFTMarketplace` — creación de subasta | Unitaria + Escenarios | Hardhat + Chai | Unitaria: subasta creada con precio y duración válidos. Escenarios: duración = 0, NFT no aprobado, precio base negativo. |
| `NFTMarketplace` — sistema de pujas (`placeBid`) | Integración | Hardhat + Chai | Verificar que la puja se registra, los tokens quedan retenidos y se hace refund al pujador anterior superado. Flujo alternativo: puja ≤ puja actual (debe revertir). |
| `NFTMarketplace` — finalización de subasta (`endAuction`) | Integración | Hardhat + Chai | Verificar que al expirar el tiempo: NFT se transfiere al ganador y tokens se transfieren al vendedor. Flujo alternativo: llamada antes de que expire (debe revertir). |
| Conexión y desconexión de wallet (RainbowKit) | E2E | Playwright | Simular el flujo completo: usuario abre la app → conecta MetaMask → se muestra el dashboard con su balance → desconecta → regresa al Home. |
| Flujo E2E de puja en el marketplace | E2E | Playwright | Simular: conectar wallet → navegar a subasta activa → aprobar tokens → pujar → verificar que la puja aparece en el historial de `AuctionDetail.tsx`. |

---

### Extras comprometidos para Sprint 2

- [ ] Corregir todos los errores detectados por el análisis estático de código del Sprint 1.
- [ ] Configurar CI/CD para ejecutar pruebas automáticas en cada Pull Request y bloquear el merge si alguna falla.
- [ ] Implementar reporte de coverage y mantenerlo visible en el README del repositorio.

---