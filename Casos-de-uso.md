Código-fonte deste documento versionado em [`docs/casos-de-uso.md`](https://github.com/provatrack-dev/provatrack/blob/main/docs/casos-de-uso.md).

# Casos de uso do ProvaTrack

Os casos de uso mostram o que o sistema oferece a cada tipo de usuário, sem detalhar como é feito por dentro. Cada caso de uso atende a requisitos do [[Requisitos]].

## 1. Diagrama

O retângulo é a fronteira do sistema. Os atores ficam fora dele.

```mermaid
flowchart LR
    V(["👤 Visitante"])
    O(["👤 Organizador"])

    subgraph SIS["ProvaTrack"]
        UC02(["Consultar provas"])
        UC03(["Ver detalhes da prova"])
        UC04(["Consultar atletas"])
        UC05(["Consultar equipes"])
        UC06(["Consultar resultados por prova"])
        UC07(["Consultar ranking geral"])
        F1(["Filtrar listagem"])
        UC01(["Fazer login"])
        UC08(["Manter atletas"])
        UC09(["Manter equipes"])
        UC10(["Manter provas"])
        UC11(["Manter resultados"])
    end

    V --- UC02
    V --- UC03
    V --- UC04
    V --- UC05
    V --- UC06
    V --- UC07
    UC01 --- O
    UC08 --- O
    UC09 --- O
    UC10 --- O
    UC11 --- O

    O -- "é um tipo de" --> V

    F1 -. "«extend»" .-> UC02
    F1 -. "«extend»" .-> UC04
    F1 -. "«extend»" .-> UC07
    UC08 -. "«include»" .-> UC01
    UC09 -. "«include»" .-> UC01
    UC10 -. "«include»" .-> UC01
    UC11 -. "«include»" .-> UC01
```

**Como ler:**
- **Organizador é um tipo de Visitante** (generalização): ele pode fazer tudo que o Visitante faz e mais o cadastro de dados.
- **«include»** (obrigatório): para manter qualquer cadastro, o Organizador precisa fazer login.
- **«extend»** (opcional): filtrar a listagem é uma opção que o usuário pode usar ao consultar provas, atletas ou o ranking.
- "Manter" quer dizer cadastrar, listar, editar e excluir.

## 2. Atores

| Ator | Descrição |
|---|---|
| Visitante | Pessoa sem login que consulta provas, atletas, equipes, resultados e ranking. |
| Organizador | Pessoa com login que organiza as provas. Faz tudo que o Visitante faz e também mantém atletas, equipes, provas e resultados. |

## 3. Lista de casos de uso

| ID | Caso de uso | Ator | Requisitos |
|---|---|---|---|
| UC01 | Fazer login | Organizador | RF01, RN06 |
| UC02 | Consultar provas | Visitante | RF08 |
| UC03 | Ver detalhes da prova | Visitante | RF09 |
| UC04 | Consultar atletas | Visitante | RF06 |
| UC05 | Consultar equipes | Visitante | RF07 |
| UC06 | Consultar resultados por prova | Visitante | RF10 |
| UC07 | Consultar ranking geral | Visitante | RF11, RN05 |
| UC08 | Manter atletas | Organizador | RF02, RF12, RN02 |
| UC09 | Manter equipes | Organizador | RF03, RF12, RN03 |
| UC10 | Manter provas | Organizador | RF04, RF12 |
| UC11 | Manter resultados | Organizador | RF05, RF12, RN01, RN04 |

## 4. Descrição dos principais casos de uso

### UC01 · Fazer login
- **Ator:** Organizador
- **Fluxo principal:**
  1. O Organizador abre a tela de login.
  2. O Organizador informa usuário e senha e clica em "Entrar".
  3. O sistema valida os dados e abre a tela inicial já com o Organizador logado.
- **Fluxo alternativo (dados inválidos):** no passo 3, o sistema mostra uma mensagem de erro e permanece na tela de login.

### UC08 · Manter atletas (cadastrar)
- **Ator:** Organizador (logado)
- **Fluxo principal:**
  1. O Organizador abre a lista de atletas e clica em "Novo atleta".
  2. O Organizador preenche nome, data de nascimento, sexo, cidade, modalidade e equipe.
  3. O Organizador clica em "Salvar".
  4. O sistema grava o atleta, mostra a mensagem de sucesso e volta para a lista.
- **Fluxos alternativos:**
  - Campo obrigatório vazio: o sistema mostra o erro no campo e não grava.
  - Atleta sem equipe: o Organizador deixa a equipe em branco e o atleta fica como avulso (RN02).
  - Cancelar: o sistema volta para a lista sem gravar.
- **Editar e excluir:** seguem o mesmo caminho a partir dos botões "Editar" e "Excluir" da lista. A exclusão pede confirmação antes de apagar.

### UC11 · Manter resultados (lançar resultado)
- **Ator:** Organizador (logado)
- **Fluxo principal:**
  1. O Organizador abre a tela de resultados e clica em "Lançar resultado".
  2. O Organizador escolhe a prova e o atleta e informa posição, tempo e pontos.
  3. O Organizador clica em "Salvar resultado".
  4. O sistema grava o resultado e mostra a classificação da prova atualizada.
- **Fluxo alternativo (resultado repetido):** se o atleta já tem resultado nessa prova, o sistema mostra o erro e não grava (RN01).

### UC07 · Consultar ranking geral
- **Ator:** Visitante
- **Fluxo principal:**
  1. O Visitante abre "Resultados" e clica em "Ranking geral".
  2. O sistema soma os pontos de cada atleta e mostra a lista do maior para o menor (RN05).
- **Fluxo alternativo (filtro):** o Visitante escolhe Ciclismo ou Atletismo e o sistema mostra só os atletas dessa modalidade.
