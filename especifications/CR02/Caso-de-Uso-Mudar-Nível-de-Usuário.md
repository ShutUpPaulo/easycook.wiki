# Especificação de caso de uso - Mudar Nível de Usuário

## Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 02/09/2016| 1.0| Criação do Documento| Felipe D.|

**Descrição:**

Esse caso de uso permite aos administradores modificarem o nível de acesso de um usuário.

**Ator Principal:**

Administrador.

**Pré-condições:**

O usuário deve estar registrado e ser um administrador.

**Fluxo Principal - Mudar Nível de Usuário:**

1. O administrador clica no menu de opções;
2. O sistema mostra o menu de opções;
3. O administrador seleciona a opção "Usuários";
4. O sistema carrega a página de listagem de usuários;
5. O administrador seleciona um usuário específico;
6. O sistema carrega a página de edição do perfil do usuário;
7. O administrador altera o nível do usuário selecionado;
8. O administrador seleciona o botão de salvar as alterações;
9. O sistema retorna para a página de gerenciar usuários com a mensagem **[MSG01]**;
10. O caso de uso é encerrado.

**Mensagens**

**MSG01** - "Usuário atualizado com sucesso."

**Pós-condições:**

O sistema deve levar o administrador para a página de gerenciar usuários, novamente.
