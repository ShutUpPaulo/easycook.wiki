# Especificação de caso de uso - Pesquisar Ingredientes

## Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 20/09/2016| 1.0| Criação do Documento| Lucas R.|

**Descrição:**

Esse caso de uso permite que um usuário do sistema pesquise ingredientes que estão contidos na receita que o mesmo deseja.

**Ator Principal:**

Cozinheiro ou visitante interessado em encontrar alguma receita.

**Pré-condições:**

Sem pré condições.

**Fluxo Principal - Pesquisar Receita:**

1. O usuário digita os ingredientes em um campo.
2. O sistema dinamicamente apresenta os ingredientes em pequenas checkboxes para facilitar a escolha dos mesmos.
3. O usuário seleciona o ingrediente desejado caso essa esteja contida no banco de dados.
4. O caso de uso é encerrado.

**Fluxo de Exceção 1 (FE1):**

1. Nenhuma receita contém os ingredientes selecionados pelo usuário.
2. O sistema apresenta a mensagem **[MSG01]**.
3. O fluxo de exceção é encerrado.

**Mensagens**

**MSG01** - "O ingrediente especificado não foi encontrado ):"

**Pós-condições:**

O sistema dinamicamente apresenta a lista das receitas que contém os ingredientes previamente selecionados.
