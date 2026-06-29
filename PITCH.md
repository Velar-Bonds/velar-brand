# Guion del pitch (demo)

Duración objetivo: ~3–4 min. Orden sugerido:

1. **Problema (30s)** — Los bonos políticos se negocian con poca trazabilidad:
   ¿quién es el dueño actual?, ¿a qué precio se transfirió?, ¿alguien alteró el registro?
2. **Solución (30s)** — VELAR los lleva a Stellar: cada bono es un token on-chain;
   cada emisión, transferencia y validación queda registrada de forma inmutable.
3. **Demo en vivo (90s)**
   - Emisión de un bono desde el panel del TSE → aparece on-chain.
   - Transferencia entre partidos vía escrow (Trustless Work).
   - **Verificación pública** en `/verificar`: pegamos el ID → historial completo +
     enlace directo al ledger de Stellar. *(El momento "wow": es real, está on-chain.)*
4. **Diferenciador (30s)** — Capa de auditoría + contrato Soroban `VelarBond` +
   arquitectura multi-país (CR hoy, LATAM en roadmap).
5. **Cierre (20s)** — Infraestructura pública y abierta. Repos, docs y contrato
   disponibles en la organización.

## Tips

- Tené datos de demo cargados (`npm run seed`) antes de presentar.
- Mostrá el enlace real al explorer de Stellar testnet; es la prueba de que no es un mock.
