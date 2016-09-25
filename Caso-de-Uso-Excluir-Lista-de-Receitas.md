# Especificação de caso de uso - Excluir Lista de Receitas

## Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 25/09/2016| 1.0| Criação do Documento| Lucas R.|

**Descrição:**

Esse caso de uso permite que um usuário exclua uma lista de receitas.

**Ator Principal:**

Usuário registrado no sistema (Cozinheiro ou Administrador).

**Pré-condições: Administrador**

1. O Administrador deve estar logado no sistema.
2. O Administrador deve ter estar na página de visualização de lista de receitas.

**Pré-condições: Cozinheiro**

1. O cozinheiro deve estar logado no sistema.
2. O cozinheiro deve ter estar na página de visualização de lista de receitas.
3. O cozinheiro só poderá excluir listas que o mesmo tenha criado.

**Fluxo Principal - Excluir perfil:**

1. O usuário seleciona a opção para excluir a lista selecionado.
2. O sistema apresenta a mensagem de confirmação **[MSG01]**.
3. O usuário confirma a exclusão da lista.
4. O sistema apresenta a mensagem de confirmação de exclusão **[MSG02]**.
5. O caso de uso é encerrado.

**Mensagens**

**MSG01** - "Você deseja deletar essa lista de receitas?"

**MSG02** - "Lista excluída."

**Pós-condições:**

O sistema deve levar o usuário para a página de visualização de lista de receitas.
