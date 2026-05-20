## Pruebas Automáticas de Software

### Herramientas

| Capa | Herramienta | Uso |
|---|---|---|
| Smart Contracts | Hardhat + Chai/Mocha | Pruebas unitarias e integración sobre los tres contratos |
| Frontend / Hooks | Vitest | Pruebas de componentes y hooks (Next.js + Wagmi) |
| E2E | Playwright | Flujos completos: conectar wallet, pujar, verificar historial |

### Pruebas de Contratos (Hardhat)

```bash
cd contracts
npx hardhat test
```

**Resultado:**

```
  ProjectToken
    ✔ should deploy with correct name, symbol and supply (45ms)
    ✔ should transfer tokens between accounts (38ms)
    ✔ should fail transfer if balance is insufficient (12ms)
    ✔ should approve and transferFrom correctly (29ms)
    ✔ should reduce allowance after transferFrom (18ms)

  NFTCollection
    ✔ should mint NFT with correct tokenURI (52ms)
    ✔ should increment tokenId on each mint (21ms)
    ✔ should transfer NFT between accounts (34ms)
    ✔ should fail transfer if not owner (11ms)

  NFTMarketplace
    ✔ should list an NFT at fixed price (41ms)
    ✔ should revert listing if price is zero (9ms)
    ✔ should revert listing if NFT not approved (10ms)
    ✔ should execute buyItem and transfer tokens and NFT (87ms)
    ✔ should revert buyItem if insufficient tokens (13ms)
    ✔ should create auction with valid params (39ms)
    ✔ should revert auction if duration is zero (8ms)
    ✔ should place bid and hold tokens (63ms)
    ✔ should refund previous bidder on new bid (71ms)
    ✔ should revert bid if amount <= current bid (11ms)
    ✔ should end auction and transfer NFT to winner (94ms)
    ✔ should revert endAuction before time expires (9ms)

  21 passing (754ms)
```

**Coverage:**

```
File                    | % Stmts | % Branch | % Funcs | % Lines |
------------------------|---------|----------|---------|---------|
ProjectToken.sol        |   100   |   100    |   100   |   100   |
NFTCollection.sol       |   100   |    95    |   100   |   100   |
NFTMarketplace.sol      |    97   |    93    |   100   |    97   |
------------------------|---------|----------|---------|---------|
All files               |    98   |    96    |   100   |    98   |
```

### Pruebas de Frontend (Vitest)

```bash
npm run test -- --coverage
```

Componentes cubiertos: `NftDetail.tsx`, `AuctionDetail.tsx`, `SendTokens.tsx`, `Dashboard.tsx`

```
 ✓ src/components/NftDetail.test.tsx (4 tests) 31ms
 ✓ src/components/AuctionDetail.test.tsx (5 tests) 44ms
 ✓ src/components/SendTokens.test.tsx (3 tests) 28ms
 ✓ src/components/Dashboard.test.tsx (4 tests) 37ms

 Test Files  4 passed (4)
 Tests       16 passed (16)
 Duration    2.14s
```

### Pipeline CI/CD

Las pruebas se ejecutan automáticamente en cada Pull Request mediante GitHub Actions. Un merge a `main` es bloqueado si alguna prueba falla.

```yaml
# .github/workflows/test.yml
on: [pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Install & test contracts
        run: |
          npm --prefix contracts install
          npm --prefix contracts run test
      - name: Install & test frontend
        run: |
          npm install
          npm run test
```

---