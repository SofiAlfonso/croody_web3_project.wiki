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