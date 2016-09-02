#Especificação de caso de uso - Criar Perfil

##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 02/09/2016| 1.0| Criação do Documento| Paulo C.|

**Descrição:**

Esse caso de uso permite que um usuário do sistema criar seu perfil para login.
	
**Ator Principal:**

Usuário do sistema interessado em se cadastrar para ter acesso à mais funcionalidades.

**Pré-condições:**

Não há pré-condições para realizar este caso de uso.

**Fluxo Principal - Criar perfil:**

1. O usuário seleciona a opção para criar um perfil.
2. O sistema apresenta o formulário para cadastro de perfil.
3. O usuário preenche o formulário para cadastro de perfil e aciona a opção salvar.**[FE1]****[RN01]**
4. O sistema salva o perfil e apresenta a mensagem de confirmação **[MSG01]**.
5. O caso de uso é encerrado.

**Fluxo de Exceção 1(FE1):**

1. O usuário deixa algum campo em branco e aciona a opção salvar.
2. O sistema apresenta a mensagem **[MSG02]**.
3. O sistema retorna ao passo 3 do fluxo principal.
4. O fluxo de exceção é encerrado.
	
**Mensagens**

**MSG01** - "Perfil criado com sucesso. Seja bem vindo à nossa comunidade!"

**MSG02** - "Todos os campos devem ser preenchidos. Não são muitos, não reclame :) ."


**Dados do formulário**

1. Nome.
2. Sobrenome.
3. Nome de usuário.
4. Senha (e confirmação de senha).
5. Email (e confirmação de email).

**Pós-condições:**

O sistema deve levar o usuário para a página inicial novamente.