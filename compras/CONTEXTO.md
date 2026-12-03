# Compras — contexto

## Objetivo
Com o histórico de compras, chegar a uma **lista-base mensal enxuta** que:
1. reflita o que a Anna realmente consome (não o que ela compra);
2. cubra receitas simples de café, almoço e janta (`receitas/`);
3. reduza o gasto mês a mês.

## Mercados
| Mercado | Onde | Observação |
|---|---|---|
| Assaí Atacadista | Av. Roberto Freire, Natal | primeira compra registrada em 03/12/2026 |

## Como os dados entram
- **Durante a compra:** a Anna dita item, preço e quantidade no chat → vai para `notas/AAAA-MM-DD-mercado.md`.
- **No fim:** foto do cupom fiscal → confere e completa a nota (cupom é a fonte oficial de preço).
- **Consumo:** quando algo acabar ("acabou o café"), registra em `consumo.md` com a data. É isso que mostra o consumo real.

## Arquivos
- `REGRAS.md` — como registrar e classificar.
- `notas/` — uma nota por compra.
- `precos.md` — histórico de preço por item e mercado.
- `consumo.md` — quando cada item acabou (duração real).
- `lista-base.md` — feira mensal enxuta (nasce depois de 2–3 meses de dados).
- `receitas/` — receitas simples que usam a lista-base.
