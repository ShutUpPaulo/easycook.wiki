# Especificação de caso de uso - Inserir Receita

## Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 25/09/2016| 1.0| Criação do Documento| Lucas R.|

**Descrição:**

Esse caso de uso permite a um usuário do sistema inserir uma lista de receitas no banco de dados.

**Ator Principal:**

Usuário registrado no sistema (Cozinheiro ou Administrador).

**Pré-condições:**

1. O usuário deve estar logado no sistema.
2. O usuário deve ter estar na página de visualização de lista de receitas.

**Fluxo Principal - Criar perfil:**

1. O usuário seleciona a opção para inserir uma lista.
2. O sistema apresenta o formulário para inserção de lista.
3. O usuário preenche o formulário para inserção e aciona a opção salvar. **[FE1]**
4. O sistema salva a lista e apresenta a mensagem de confirmação **[MSG01]**.
5. O caso de uso é encerrado.

**Fluxo de Exceção 1(FE1):**

1. O usuário deixa algum campo em branco e aciona a opção salvar.
2. O sistema apresenta a mensagem **[MSG02]**.
3. O sistema retorna ao passo 3 do fluxo principal.
4. O fluxo de exceção é encerrado.

**Mensagens**

**MSG01** - "Lista de receitas criada com sucesso!"

**MSG02** - "Todos os campos devem ser preenchidos."


**Dados do formulário**

1. Nome da Lista.
2. Tipo de Receitas.
3. Receitas.
4. Tags.

**Pós-condições:**

O sistema deve levar o usuário para a página de visualização de listas de receitas.
