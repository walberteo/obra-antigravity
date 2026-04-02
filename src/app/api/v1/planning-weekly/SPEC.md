# Especifições (SPEC): Planejamento Semanal e Restrições

## Invariantes (Regras de Negócio Invioláveis)
1. **Status de Tarefa:** Uma tarefa não pode transicionar para o status "Pronta para Execução" ou "Em Andamento" se houver alguma `Restrição` (Material, Projeto, Mão de Obra, Clima) atrelada que não esteja resolvida.
2. Cada tarefa deve pertencer a uma `obraId`.

## Contratos / Endpoints
### `GET /api/v1/planning-weekly/tasks`
Responde a lista de tarefas da semana para a obra em contexto.

### `POST /api/v1/planning-weekly/tasks`
Cria nova tarefa vinculada à obra.

### `POST /api/v1/planning-weekly/tasks/:id/constraints`
Adiciona um impedimento/restrição à tarefa.
Payload Base:
```json
{
  "type": "MATERIAL" | "PROJETO" | "MAO_DE_OBRA" | "CLIMA",
  "description": "string",
  "resolved": false
}
```

## Cenários de Comportamento (BDD)
```gherkin
Contexto: Gestão de Restrições Semanal
  Dado que eu tenho uma tarefa "Concretagem da Laje 1"
  E que existe uma Restrição do tipo "MATERIAL" ("Cimento faltando") marcada como "resolved: false"
  
Cenário: Tentativa de Iniciar Tarefa Bloqueada
  Quando eu fizer uma requisição PUT para atualizar o status da tarefa para "Em Andamento"
  Então a API deve me retornar o erro Http 400 (Bad Request)
  E a mensagem "Não é possível iniciar esta tarefa pois há restrições ativas".
```
