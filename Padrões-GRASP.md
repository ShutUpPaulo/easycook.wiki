Nessa seção será apresentado os padrões GRASP aplicados no projeto de forma clara e objetiva, bem como as vantagens da utilização deles dentro do projeto.

### Padrão: Criador
#### O problema:

Uma instância da classe "Avaliação Receita" deve ser criada sempre que uma instância da classe "Receita" for criada.

#### A Solução na modelagem:

Atribuiu-se à classe "Receita" a responsabilidade de criação de uma instância da classe "Avaliação Receita" com o intuito de garantir que a mesma seja sempre criada.

![](images/criador.png)

#### A solução no código:

Após a criação de uma receita, cria-se uma instância de "Avaliação Receita" que é vinculada à receita.

***

### Padrão: Especialista
#### O problema:

Foi atribuída à classe "Receita" a responsabilidade de manter seu tipo, porém, o tipo de receita não parece ser uma resopnsabilidade direta da classe "Receita".

#### A Solução na modelagem:

Adicionou-se a classe "Tipo de Receita" com a responsabilidade de manter o tipo de uma receita. Uma receita pode ter apenas um tipo, mas um mesmo tipo pode ser encontrado em várias receitas.

![](images/especialista.png)

#### A solução no código:

Durante a criação de uma receita, o usuário escolhe o tipo que mais se adequa à receita. Então a instância de "Tipo de Receita" com o nome escolhido pelo usuário é vinculada à receita.

***

### Padrão: Invenção Pura
#### O problema:
Permissão de acesso a certas funcionalidades de cada tipo de usuário.

#### A Solução na modelagem:
Foi criada uma classe artifial "Habilidade" com o intuito de gerenciar as autenticações e permissões de cada usuário, baseado em seu papel.

![](images/invencao_pura.png)

#### A solução no código:

Abaixo segue um exemplo de implementação de gerenciamento de ingredientes a partir da autenticação do papel do usuário.

```Ruby
def initialize(user)
  user ||= User.new
  if user.role? 'admin'
    can :manage, :all
  elsif user.role? 'cook'
    can [:read, :create], Ingredient
  else # guest user (not logged in)
    can :read, :all
  end
end
```
