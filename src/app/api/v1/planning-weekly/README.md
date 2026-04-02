# Endpoint: Planejamento Semanal e Restrições (Feature 1.1)

## Contexto de Negócio
Segundo os princípios do Last Planner System na construção enxuta (Lean Construction), o planejamento de curto prazo foca na remoção antecipada de barreiras. Este módulo de API é responsável por gerenciar tarefas de uma obra específicas de uma determinada semana e suas potenciais **Restrições**.

## Responsabilidade
- Fornecer endpoints CRUD de `Tarefas (Tasks)`.
- Fornecer endpoints CRUD de `Restrições (Constraints)` vinculadas a tarefas.
- Garantir a "Verdade Digital" entre o planejamento (o que deve ser feito) e as condições de execução.
