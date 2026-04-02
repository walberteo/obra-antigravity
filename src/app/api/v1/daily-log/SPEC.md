# Especificações (SPEC): Diário de Obra Mobile

## Invariantes (Regras de Negócio Invioláveis)
1. **Timestamp e Geo:** Toda foto submetida no diário de obras de hoje deve OBRIGATORIAMENTE possuir a data de envio.
2. Só pode existir apenas 1 diário ativo aberto (não submetido/finalizado) por obra por dia.

## Contratos / Endpoints
### `POST /api/v1/daily-log`
Cria o diário de obra para a data atual.

### `POST /api/v1/daily-log/:id/media`
Adiciona uma foto ao diário.
- Body deve ser um Multipart FormData para carregar a imagem.

### `POST /api/v1/daily-log/:id/finalize`
Tranca o diário e envia o trigger para gerar o relatório consolidado em PDF.

## Cenários de Comportamento (BDD)
```gherkin
Cenário: Tentativa de Recriar o Diário no Mesmo Dia
  Dado que um Mestre de Obras já criou um diário na data de hoje ("YYYY-MM-DD")
  Quando ele tentar criar um novo diário principal para a mesma obra e mesma data
  Então o sistema deve retornar http 409 (Conflict) e devolver o ID do diário já existente.
```
