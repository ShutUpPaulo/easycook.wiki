# Especificação de caso de uso - Visualizar Lista de Receitas

## Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 26/09/2016| 1.0| Criação do Documento| Felipe D.|

**Descrição:**

Esse caso de uso permite que um usuário visualize a descrição e o conjunto de receitas que compõem uma lista de receitas.

**Ator Principal:**

Usuário Não-Registrado.

**Pré-condições:**

O usuário deve ter pesquisado e selecionado a lista de receitas.

**Fluxo Principal - Visualizar Lista de Receitas:**

1. O sistema apresenta a descrição e o conjunto de receitas daquela lista ao usuário;
2. O usuário seleciona uma receita da lista;
3. O sistema apresenta a visualização da receita selecionada;
4. O caso de uso é encerrado.

**Fluxo de Exceção 1(FE1):**

1. A lista de receitas não está cadastrada no sistema;
2. O sistema apresenta a mensagem **[MSG01]**.
3. O fluxo de exceção é encerrado.

**Mensagens**

**MSG01** - "404 - A lista de receitas que você procura, não existe ):"

**Pós-condições:**

Caso de uso sem pós-condições.
