## Despliegue de la Aplicación

### URL de la Aplicación

> 🔗 **[https://croodyweb.vercel.app/](https://croodyweb.vercel.app/)**

### Plataforma

| Capa | Plataforma |
|---|---|
| Frontend | Vercel (integración nativa con Next.js) |
| Contratos | Ethereum Sepolia Testnet |
| Imágenes / Metadata NFTs | IPFS |

### Proceso de Despliegue

#### Frontend en Vercel (Automático)

El frontend se despliega automáticamente con cada push a la rama `main` gracias a la integración de Vercel con GitHub:

1. Conectar el repositorio en [vercel.com](https://vercel.com).
2. Configurar las variables de entorno (ver tabla abajo).
3. Cada push a `main` dispara un deploy automático.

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

