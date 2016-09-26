# Especificação de caso de uso - Editar Cozinheiro

## Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 25/09/2016| 1.0| Criação do Documento| Lucas R.|

**Descrição:**

Esse caso de uso permite um usuário editar um cozinheiro.

**Ator Principal:**

Administrador registrado no sistema.

**Pré-condições:**

1. O Administrador deve estar logado no sistema.
2. O Administrador deve ter estar na página de visualização de cozinheiros.

**Fluxo Principal - Editar perfil:**

1. O administrador seleciona a opção para editar um cozinheiro listado.
2. O sistema apresenta o formulário para edição de cozinheiro.
3. O usuário edita seu formulário e aciona a opção salvar. **[FE1]**
4. O sistema salva o cozinheiro e apresenta a mensagem de confirmação **[MSG01]**.
5. O caso de uso é encerrado.

**Fluxo de Exceção 1 (FE1):**

1. O administrador edita o formulário, deixa algum campo em branco e aciona a opção salvar.
2. O sistema apresenta a mensagem **[MSG02]**.
3. O sistema retorna ao passo 2 do fluxo principal.
4. O fluxo de exceção é encerrado.

**Mensagens**

**MSG01** - "Alterações salvas."

**MSG02** - "Todos os campos devem ser preenchidos."


**Dados do formulário a serem editados**

1. Tempo de banimento.
2. FALTA ISSO!!!!!.

**Pós-condições:**

Não se aplica.
