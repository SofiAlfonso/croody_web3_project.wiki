## Cumplimiento Funcional

### Sprint Goal

Concluir y pulir la implementación del producto, incorporando las funcionalidades finales comprometidas: historial de transacciones, historial de pujas, mensajes de error claros y confirmación de acciones críticas. Este sprint deja el producto listo para despliegue público y entrega al cliente.

### Historias de Usuario — Sprint 3

| HU | Funcionalidad | Estado | Notas |
|---|---|---|---|
| HU-06 | Ver historial de transacciones |  Implementada | El usuario puede ver todas sus transferencias de tokens CRD |
| HU-16 | Ver historial de pujas |  Implementada | Visible en el detalle de cada subasta `/auction/[id]` |
| HU-19 | Mensajes de error claros |  Implementada | Feedback visual ante errores de red, wallet o contrato |
| HU-20 | Confirmar acciones críticas |  Implementada | Modal de confirmación antes de acciones irreversibles |

### Gestión Técnica del Desarrollo

- **Repositorio:** [croody_web3_project](https://github.com/SofiAlfonso/croody_web3_project)
- Ramas por historia de usuario, con Pull Requests revisados antes de merge a `main`
- Commits atómicos con mensajes descriptivos siguiendo convención `feat:`, `fix:`, `test:`
- El repositorio contiene todo el código del MVP: contratos, frontend y pruebas

### Estado del Backlog

- **Sprint 3:** 4 historias de usuario — todas implementadas 
- **Sprints anteriores:** cerrados 
- **Items en Done (acumulado):** 26+

---