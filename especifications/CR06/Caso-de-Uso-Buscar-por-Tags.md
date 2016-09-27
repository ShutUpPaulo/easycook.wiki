# Especificação de caso de uso - Buscar Receitas por Tags

## Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 26/09/2016| 1.0| Criação do Documento| Felipe D.|

**Descrição:**

Esse caso de uso permite que um usuário do sistema busque receitas por tags associadas a elas.

**Ator Principal:**

Usuário Não-Registrado.

**Pré-condições:**

O usuário deverá estar na página inicial.

**Fluxo Principal - Buscar Receitas por Tags:**

1. O usuário seleciona a barra de pesquisa.
2. O usuário insere tags à pesquisa.
3. O sistema apresenta a lista das receitas que contem as tags inseridas.
4. O usuário seleciona a receita desejada.
3. O caso de uso é encerrado.

**Fluxo de Exceção 1(FE1):**

1. Nenhuma receita contem as tags inseridas pelo usuário.
2. O sistema apresenta a mensagem **[MSG01]**.
3. O fluxo de exceção é encerrado.

**Mensagens**

**MSG01** - "Não existem receitas contendo as tags inseridas ):"

**Pós-condições:**

O sistema deve levar o usuário para a página da receita selecionada.
