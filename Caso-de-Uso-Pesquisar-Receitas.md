# Especificação de caso de uso - Pesquisar Receitas

## Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 20/09/2016| 1.0| Criação do Documento| Lucas R.|

**Descrição:**

Esse caso de uso permite que um usuário do sistema pesquise receitas a partir dos ingredientes.

**Ator Principal:**

Cozinheiro ou visitante interessado em encontrar alguma receita.

**Pré-condições:**

O usuário deverá ter selecionado os ingredientes da receita.

**Fluxo Principal - Pesquisar Receita:**

1. O sistema dinamicamente apresenta a lista das receitas que contém os ingredientes previamente selecionados.
2. O usuário seleciona a receita desejada caso essa esteja contida no banco de dados.
3. O caso de uso é encerrado.

**Fluxo de Exceção 1(FE1):**

1. Nenhuma receita contém os ingredientes selecionados pelo usuário.
2. O sistema apresenta a mensagem **[MSG01]**.
3. O fluxo de exceção é encerrado.

**Mensagens**

**MSG01** - "Não existem receitas contendo esses ingredientes ):"

**Pós-condições:**

O sistema deve levar o usuário para a página da receita selecionada.
