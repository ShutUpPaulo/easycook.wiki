# Especificação de caso de uso - Visualizar Receita

## Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 20/09/2016| 1.0| Criação do Documento| Lucas R.|

**Descrição:**

Esse caso de uso permite que um usuário visualize a descrição e o modo de preparo da receita selecionada pelo mesmo.

**Ator Principal:**

Cozinheiro ou visitante interessado na receita específica.

**Pré-condições:**

O usuário deve ter pesquisado e selecionado a receita.

**Fluxo Principal - Visualizar Receita:**

1. O sistema apresenta a descrição e o modo de preparo da receita ao usuário;
2. O usuário volta ao menu principal;
3. O caso de uso é encerrado.

**Fluxo de Exceção 1(FE1):**

1. A receita não consta no banco de dados do sistema;
2. O sistema apresenta a mensagem **[MSG01]**.
3. O fluxo de exceção é encerrado.

**Mensagens**

**MSG01** - "404 - Não existe a receita que você está procurando ):"

**Pós-condições:**

O sistema deve levar o usuário para a página principal do site.
