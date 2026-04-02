# Especificações (SPEC): Gestão de Custos ABC

## Invariantes (Regras de Negócio Invioláveis)
1. **Consumo Máximo:** Sempre que o input de um consumo real de um material chegar a bater 100% da quantidade orçada antes do término da tarefa relacionada, o sistema deve disparar um estado de `ALERTA` no material.

## Contratos / Endpoints
### `GET /api/v1/costs/curve-abc`
Base dos dados da curva ABC para montar o dashboard do engenheiro.
Retorna uma array contendo os desvios de orçamento.

### `POST /api/v1/costs/consumption`
Registra a entrada e consumo de novos lotes de material no estoque da obra.
