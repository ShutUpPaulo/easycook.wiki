# Especificação de caso de uso - Desaprovar Receita

## Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 26/09/2016| 1.0| Criação do Documento| Felipe D.|

**Descrição:**

Esse caso de uso permite a um usuário do sistema desaprovar uma receita cadastrada.

**Ator Principal:**

Usuário Registrado.

**Pré-condições:**

1. O usuário deve estar logado no sistema.
2. O usuário deve ter estar na página de visualização da receita.

**Fluxo Principal - Desaprovar Receita:**

1. O usuário clica no botão que representa a desaprovação da receita;
2. O sistema atualiza o número de desaprovações da receita no banco de dados (somando um);
3. O sistema atualiza o índice de aprovação da receita;
4. O caso de uso é encerrado.

**Fluxo Alternativo 1- Cancelar Desaprovação de Receita:**

1. O sistema deixa em evidência que a receita já foi desaprovada pelo usuário;
2. O usuário clica no botão que representa a desaprovação da receita;
3. O sistema atualiza o número de desaprovações da receita no banco de dados (subtraindo um);
4. O sistema atualiza o índice de aprovação da receita;
5. O caso de uso é encerrado.

**Fluxo Alternativo 1- Cancelar Aprovação e Desaprovar Receita:**

1. O sistema deixa em evidência que a receita já foi aprovada pelo usuário;
2. O usuário clica no botão que representa a desaprovação da receita;
3. O sistema atualiza o número de aprovações da receita no banco de dados (subtraindo um);
4. O sistema atualiza o número de desaprovações da receita no banco de dados (somando um);
5. O sistema atualiza o índice de aprovação da receita;
6. O caso de uso é encerrado.

**Pós-condições:**

Caso de uso sem pós-condições.
