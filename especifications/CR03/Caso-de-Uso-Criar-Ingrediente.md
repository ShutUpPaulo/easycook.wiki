# Especificação de caso de uso - Inserir Ingrediente

## Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 22/09/2016| 1.0| Criação do Documento| Lucas R.|

**Descrição:**

Esse caso de uso permite a um administrador do sistema inserir um ingrediente no banco de dados.

**Ator Principal:**

Administrador do sistema.

**Pré-condições: Administrador**

1. O Administrador deve estar logado no sistema.
2. O Administrador deve ter estar na página de visualização de ingredientes.

**Pré-condições: Cozinheiro**
1. O cozinheiro deve estar logado no sistema.
2. O cozinheiro deve ter estar na página de criação de receitas.

**Fluxo Principal - Criar perfil:**

1. O usuário seleciona a opção para inserir um ingrediente.
2. O sistema apresenta o formulário para inserção de ingrediente.
3. O usuário preenche o formulário para inserção e aciona a opção salvar. **[FE1]**
4. O sistema salva o ingrediente e apresenta a mensagem de confirmação **[MSG01]**.
5. O caso de uso é encerrado.

**Fluxo de Exceção 1(FE1):**

1. O usuário deixa algum campo em branco e aciona a opção salvar.
2. O sistema apresenta a mensagem **[MSG02]**.
3. O sistema retorna ao passo 3 do fluxo principal.
4. O fluxo de exceção é encerrado.

**Mensagens**

**MSG01** - "Ingrediente inserido com sucesso!"

**MSG02** - "Todos os campos devem ser preenchidos."


**Dados do formulário**

1. Nome do Ingrediente.
2. Tipo de Ingrediente.

**Pós-condições:**

O sistema deve levar o usuário para a página de visualização de ingredientes.
