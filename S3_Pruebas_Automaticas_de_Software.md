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

**Coverage:**
<img width="615" height="224" alt="image" src="https://github.com/user-attachments/assets/5251bf65-48c5-4acf-a7f1-aebe2128eba4" />

### Pruebas de Frontend (Vitest)

```bash
npm run test -- --coverage
```
<img width="948" height="567" alt="image" src="https://github.com/user-attachments/assets/23452570-577b-4618-9672-02282781777c" />
