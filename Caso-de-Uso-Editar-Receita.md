# Especificação de caso de uso - Editar Receita

## Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 25/09/2016| 1.0| Criação do Documento| Lucas R.|

**Descrição:**

Esse caso de uso permite um usuário editar uma receita.

**Ator Principal:**

Usuário registrado no sistema (Cozinheiro ou Administrador).

**Pré-condições:**

1. O usuário deve estar logado no sistema.
2. O usuário deve ter estar na página de visualização de receitas.

**Fluxo Principal - Editar perfil:**

1. O usuário seleciona a opção para editar uma receita.
2. O sistema apresenta o formulário para edição de receita.
3. O usuário edita seu formulário e aciona a opção salvar. **[FE1]**
4. O sistema salva a receita e apresenta a mensagem de confirmação **[MSG01]**.
5. O caso de uso é encerrado.

**Fluxo de Exceção 1 (FE1):**

1. O usuário edita o formulário, deixa algum campo em branco e aciona a opção salvar.
2. O sistema apresenta a mensagem **[MSG02]**.
3. O sistema retorna ao passo 2 do fluxo principal.
4. O fluxo de exceção é encerrado.

**Mensagens**

**MSG01** - "Alterações salvas."

**MSG02** - "Todos os campos devem ser preenchidos."


**Dados do formulário a serem editados**

1. Nome da receita.
2. Ingredientes.
3. Modo de preparo.
4. Tags.

**Pós-condições:**

Não se aplica.
