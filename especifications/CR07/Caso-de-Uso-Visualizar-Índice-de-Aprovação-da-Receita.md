# Especificação de caso de uso - Visualizar Índice de Aprovação de Receita

## Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 26/09/2016| 1.0| Criação do Documento| Felipe D.|

**Descrição:**

Esse caso de uso permite que um usuário visualize o índice de aprovação de uma receita.

**Ator Principal:**

Usuário Não-Registrado.

**Pré-condições:**

O usuário deve ter pesquisado e selecionado uma receita.

**Fluxo Principal - Visualizar Índice de Aprovação de Receita:**

1. O sistema apresenta a página de descrição da receita;
2. O usuário apenas visualiza o índice de aprovação da receita;
4. O caso de uso é encerrado.

**Fluxos de Exceção:**

1. A receita não consta no banco de dados do sistema;
2. O sistema apresenta a mensagem **[MSG01]**.
3. O fluxo de exceção é encerrado.

**Mensagens**

**MSG01** - "404 - Não existe a receita que você está procurando ):"

**Pós-condições:**

O usuário se encontra na página de visualizar receita.
