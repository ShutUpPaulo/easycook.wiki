### Histórico de Versão

| Data| Versão| Descrição| Autor|
|:---:|:---:|:---:|:---:|
| 18/08/2016| 0.1| Criação da estrutura do Documento| Paulo Markes|
| 22/08/2016| 0.2| Atualização do Documento| Felipe Duerno e Leonardo Cambraia|
| 22/08/2016| 0.3| Atualização da seção 3.3<br>Atualização da seção 5| Lucas Rufino Travassos|

***
## 1 - Introdução

Esse documento tem por objetivo apresentar o contexto de forma mais detalhada, abordando pontos mais específicos do projeto _EasyCook_. Entre esses pontos estão as necessidades, características e requisitos funcionais do projeto, além de apresentar a descrição de todos os envolvidos e suas principais necessidades.

## 2 - Problema

Esse tópico apresentará de forma detalhada o problema a ser solucionado, bem como o diagrama de causa-efeito e a sentença de posição do produto. A principal função dessa seção é explicar a motivação por trás do projeto.

### 2.1 - Descrição do problema

Foi utilizado um _framework_ de descrição de problemas para apresentar de forma mais intuitiva, objetiva e organizada o problema.

|   |   |
| :---: |:---|
| **O problema:**| Não conseguir cozinhar|
| **Afeta:**| Pessoas que querem fazer receitas mas não fazem ideia de por onde começar|
| **Cujo impacto é:**| Prejuízo na saúde das pessoas que acabam tendendo a consumir _fast food_ ou alimentos instantâneos, com muitos elementos nocivos à saúde.|
| **Uma solução bem sucedida seria:**| Um sistema que auxiliasse a pessoa a elaborar um prato com os ingredientes disponíveis em sua casa, diferente de outras opções que apenas listam as receitas.|

### 2.2 - Diagrama de causa-efeito

O diagrama de causa-efeito, também conhecido como _fishbone_, apresenta as principais causas que levam ao problema. A figura abaixo apresenta as causas e o problema principal que levam ao _EasyCook_.

Figura 1 - Fishbone. Fonte: Autor.

### 2.3 - Sentença de posição do produto

Nesse item é apresentado o objetivo principal do _EasyCook_ e sua importância para seus usuários. Além disso, é apresentada uma breve comparação com outra ferramenta que pode ser considerada uma concorrente.

|   |   |
| :---|:---|
| **Para** | Pessoas que não sabem cozinhar ou com pouca experiência na cozinha |
| **Que** | Tem vontade de preparar novas receitas, mas não sabem o que preparar com os alimentos que possuem |
| **O** | _EasyCook_ |
| **Que** | Auxilia na busca por receitas com os ingredientes disponíveis em casa |
| **Ao contrário do** | [Tudo Gostoso](http://www.tudogostoso.com.br/) |
| **O nosso produto** | Não se limita a ser apenas uma base de dados de receitas. |

## 3 - Descrição dos Envolvidos e Usuários

Essa seção apresenta quem são os _stakeholders_ do projeto, os tipos de usuários e as características e necessidades de ambos.

### 3.1 - Descrição dos _Stakeholders_

Esse tópico apresenta uma tabela com a descrição de todos os _stakeholders_, isso é, todos os envolvidos no projeto.

| Responsabilidades| Descrição| Nome|
|:---:|:---:|:---:|
| Desenvolvedor| Responsável por desenvolver e testar o sistema de acordo com as regras predefinidas | Felipe Duerno, Leonardo Cambraia, Lucas Rufino, Paulo Markes |
| Gerente de projeto| Responsável por gerenciar a equipe, analisar a qualidade dos artefatos elaborados e realizar a integração entre todos os _stakeholders_ | Paulo Markes |
| Revisor| Responsável por avaliar os artefatos produzidos durante o projeto, dando um _feedback_ para os desenvolvedores e o gerente, deste modo, auxiliando na manutenção da qualidade dos artefatos gerados | Leonardo Cambraia |

### 3.2 - Descrição dos usuários

A tabela abaixo determina as principais responsabilidades de cada usuário.

| Nome| Descrição| Responsabilidades|
|:---:|:---:|:---:|
| Usuário registrado| Usuário que possui cadastro e realizou _login_ na aplicação| É responsável por pesquisar receitas disponíveis na aplicação, avalia-las e inserir novas receitas|
| Usuário não-registrado| Usuário que não possui cadastro na aplicação| É responsável por pesquisar receitas disponíveis na aplicação|
| Administrador| Administrador da aplicação| É responsável por manter a integridade dos dados fornecidos pelos usuários registrados|

### <a name="pnue"></a> 3.3 - Principais necessidades dos usuários e envolvidos

A tabela a baixo apresenta as necessidades identificadas até o momento e as soluções propostas. A cada necessidade será atribuído um identificador para garantir a rastreabilidade das características e requisitos que surgirão a partir das necessidades.

| Identificador | Necessidade | Soluções Propostas |
|:---:|:---:|:---:|
| NC01| Gerenciar Usuário| Sistema de Login|
| NC02| Gerenciar Ingredientes| Página para a inclusão, exclusão e edição de ingredientes|
| NC03| Gerenciar Receitas| Página para inclusão, exclusão, edição e avaliação de receitas|

## 4 - Visão Geral do Produto

O _EasyCook_ é uma aplicação que tem por objetivo facilitar o acesso a receitas, e seu compartilhamento, tendo como diferencial a possibilidade de busca de receitas através dos ingredientes disponíveis no momento.

## 5 - Recursos do Produto

A partir da análise das necessidades observadas no [tópico 3.3](#pnue), foi possível determinar as características que levaram aos principais recursos do sistema, conforme pode ser observado na tabela a seguir.

| Identificador de Necessidades | Identificador das Características | Descrição |
|:---:|:---:|:---:|
| NC01| CR01<br><br>CR02| Permitir a criação de um perfil<br><br>Permitir avaliar receitas|
| NC02| CR03<br><br>CR04| Permitir controle de ingredientes<br><br>Permitir a busca de receitas por ingredientes|
| NC03| CR05<br><br><br>CR06<br><br><br>CR07| Permitir controle de recitas no banco de dados<br><br>Permitir a busca de receitas utilizando filtros<br><br>Permitir análise da avaliação da receita|

## 6 - Requisitos

(INSERT TEXT)

### 6.1 - Funcionais

A tabela contida nessa seção apresenta todos os requisitos identificados a partir das características, mostrando as funcionalidades que estarão presentes no sistema.

| Identificador da Característica | Identificador dos Requisitos | Descrição |
|:---:|:---:|:---:|
| CR01 | RF01 | ...|

### 6.2 - Não-funcionais

(INSERT TEXT)
