# Especificações Visuais e Comportamentais (SPEC): Planejamento Semanal e Restrições

## Estados da Interface (Invariantes Visuais)
- Se uma tarefa possui uma restrição bloqueante não resolvida: A tarefa deve receber um Badge visual da cor Vermelha / Âmbar, e o botão de "Iniciar Tarefa" deve ficar **disabled**.
- Feedback claro deve ser fornecido quando o usuário tenta remover uma restrição, informando o sistema do backend da ação.

## Aspectos Visuais Orientados por IA
Lembre-se da regra global do projeto: `Design rico, premium, moderno`.
- Utilize **micro-interações / animações** suaves na hora de mover tarefas, abrir dropdowns de restrição (glassmorphism/blur pode ser bem vindo no formulário modal).
- Fontes modernas e claras, hierarquia de texto que facilite a vida do obreiro em campo ou o engenheiro rápido.
