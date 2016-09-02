#Especificação de caso de uso - Editar Perfil

##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 02/09/2016| 1.0| Criação do Documento| Paulo C.|

**Descrição:**

Esse caso de uso permite um usuário editar seu perfil.
	
**Ator Principal:**

Usuário registrado no sistema.

**Pré-condições:**

O usuário deve estar logado no sistema.

**Fluxo Principal - Editar perfil:**

1. O usuário seleciona a opção para editar perfil.
2. O sistema apresenta o formulário para edição de perfil.
3. O usuário edita seu formulário e aciona a opção salvar.**[FE1]****[RN01]**
4. O sistema salva o perfil e apresenta a mensagem de confirmação **[MSG01]**.
5. O caso de uso é encerrado.

**Fluxo de Exceção 1(FE1):**

1. O usuário edita o formulário,deixa algum campo em branco e aciona a opção salvar.
2. O sistema apresenta a mensagem **[MSG02]**.
3. O sistema retorna ao passo 2 do fluxo principal.
4. O fluxo de exceção é encerrado.
	
**Mensagens**

**MSG01** - "Alterações salvas."

**MSG02** - "Todos os campos devem ser preenchidos."


**Dados do formulário a serem editados**

1. Nome.
2. Sobrenome.
3. Nome de Usuário.
4. Senha (e confirmação da senha).
5. Email (e confirmação do email).


**Pós-condições:**

Não se aplica.