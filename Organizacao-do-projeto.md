# Organização do projeto

## Metodologia
Scrum adaptado, em sprints, com Kanban no GitHub Projects (**prova-track**): Backlog, To Do, In Progress e Done.

## Sprints

| Sprint | Foco | Itens da proposta |
|---|---|---|
| Sprint 1 | Repositório, board, ideia, requisitos e protótipos | 01, 02, 03 |
| Sprint 2 | Telas com navegação (HTML e CSS) | 04 |
| Sprint 3 | Models e banco de dados | 05 |
| Sprint 4 | Etapa 2: apps por entidade, telas ligadas ao banco, CRUD com validação, login, ranking, testes e documentação | 06, 07, 08, 09 |

## Divisão de tarefas
Cada issue tem um responsável, tipo (Task), prioridade e esforço. A divisão é feita para refletir o esforço de cada integrante. O detalhe de quem fez o quê está no board e no histórico de commits.

## Fluxo de trabalho no GitHub
1. Uma issue para cada tarefa, com critérios de aceite.
2. Uma branch por issue (`feature/nome`). Nunca se commita na `main`.
3. Commits no padrão `tipo: descrição (#N)`.
4. Pull Request com `Closes #N`, colega como Reviewer, Labels, Project e Milestone.
5. O autor do PR faz o merge depois do Approve do colega.
6. Migrations: só se roda `makemigrations` depois de `git pull` na `main`.
