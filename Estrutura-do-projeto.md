# Estrutura do projeto

Código-fonte no [repositório](https://github.com/provatrack-dev/provatrack). Como instalar e executar está no README.

## Apps do Django

```text
provatrack/
├── provatrack/   configuração do projeto (settings e urls)
├── core/         home, login, base.html, estáticos e o comando carregar_dados
├── equipes/      model, forms, views, urls e templates de equipes
├── atletas/      model, forms, views, urls e templates de atletas
├── provas/       model, forms, views, urls e templates de provas
├── resultados/   model, forms, views, urls, templates de resultados e ranking
├── templates/    base.html e fragments
└── docs/         documentação e protótipos
```

Cada app tem seu `urls.py` com `app_name` (namespace), incluído no `urls.py` do projeto. Por isso as rotas se chamam `atletas:lista`, `provas:detalhe` e assim por diante.

## Rotas

| Caminho | Nome da rota | O que faz | Exige login |
|---|---|---|---|
| `/` | `home` | Página inicial | Não |
| `/login/` | `login` | Entrar | Não |
| `/atletas/` | `atletas:lista` | Lista de atletas | Não |
| `/atletas/novo/` | `atletas:novo` | Cadastro de atleta | Não |
| `/atletas/<pk>/editar/` | `atletas:editar` | Editar atleta | Sim |
| `/atletas/<pk>/excluir/` | `atletas:excluir` | Excluir atleta | Sim |
| `/equipes/` | `equipes:lista` | Lista de equipes | Não |
| `/equipes/nova/` | `equipes:nova` | Cadastro de equipe | Sim |
| `/equipes/<pk>/editar/` | `equipes:editar` | Editar equipe | Sim |
| `/equipes/<pk>/excluir/` | `equipes:excluir` | Excluir equipe | Sim |
| `/provas/` | `provas:lista` | Lista de provas | Não |
| `/provas/<pk>/` | `provas:detalhe` | Detalhe e classificação | Não |
| `/provas/nova/` | `provas:nova` | Cadastro de prova | Sim |
| `/provas/<pk>/editar/` | `provas:editar` | Editar prova | Sim |
| `/provas/<pk>/excluir/` | `provas:excluir` | Excluir prova | Sim |
| `/resultados/` | `resultados:lista` | Resultados por prova | Não |
| `/resultados/novo/` | `resultados:novo` | Lançar resultado | Sim |
| `/resultados/<pk>/editar/` | `resultados:editar` | Editar resultado | Sim |
| `/resultados/<pk>/excluir/` | `resultados:excluir` | Excluir resultado | Sim |
| `/resultados/ranking/` | `resultados:ranking` | Ranking geral | Não |