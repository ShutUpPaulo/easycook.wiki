# Especificação de caso de uso - Excluir Cozinheiro

## Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 22/09/2016| 1.0| Criação do Documento| Lucas R.|

**Descrição:**

Esse caso de uso permite que um usuário exclua um cozinheiro.

**Ator Principal:**

Administrador do sistema.

**Pré-condições:**

1. O Administrador deve estar logado no sistema.
2. O Administrador deve ter estar na página de visualização de cozinheiros.

**Fluxo Principal - Excluir perfil:**

1. O administrador seleciona a opção para excluir o cozinheiro selecionado.
2. O sistema apresenta a mensagem de confirmação **[MSG01]**.
3. O administrador confirma a exclusão do cozinheiro.
4. O sistema apresenta a mensagem de confirmação de exclusão **[MSG02]**.
5. O caso de uso é encerrado.

**Mensagens**

**MSG01** - "Você deseja deletar esse usuário?"

**MSG02** - "Usuário excluído."

**Pós-condições:**

O sistema deve levar o usuário para a página de visualização de cozinheiros.
