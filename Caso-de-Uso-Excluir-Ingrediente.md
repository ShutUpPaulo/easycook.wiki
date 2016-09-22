# Especificação de caso de uso - Excluir Ingrediente

## Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 22/09/2016| 1.0| Criação do Documento| Lucas R.|

**Descrição:**

Esse caso de uso permite que um usuário exclua um ingrediente.

**Ator Principal:**

Administrador do sistema.

**Pré-condições:**

1. O Administrador deve estar logado no sistema.
2. O Administrador deve ter estar na página de visualização de ingredientes.

**Fluxo Principal - Excluir perfil:**

1. O administrador seleciona a opção para excluir o ingrediente selecionado.
2. O sistema apresenta a mensagem de confirmação **[MSG01]**.
3. O administrador confirma a exclusão do ingrediente.
4. O sistema apresenta a mensagem de confirmação de exclusão **[MSG02]**.
5. O caso de uso é encerrado.

**Mensagens**

**MSG01** - "Você deseja deletar esse ingrediete?"

**MSG02** - "Ingrediente excluído."


**Pós-condições:**

O sistema deve levar o usuário para a página de visualização de ingredientes.
