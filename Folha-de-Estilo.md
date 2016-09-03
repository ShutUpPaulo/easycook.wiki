### Histórico de Versão

| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 02/09/2016| 0.1| Criação da versão inicial do documento| Felipe Duerno|

***

## 1 - Introdução

O objetivo deste documento é padronizar todo o código do projeto _EasyCook_. Nele são descritos ou referenciados todos os padrões a serem seguidos por qualquer um que queria contribuir com o desenvolvimento do projeto. É importante ressaltar que, para que o código mantenha seu nível de legibilidade e manutenibilidade, todas as regras deste guia devem ser seguidas com rigor. Desta forma, qualquer variação será tratada como um erro e deve ser corrigida antes da submissão para o nosso repositório.

Este documento é uma extensão das folhas de estilo padrões da linguagem _Ruby_ ([The Ruby Style Guide](https://github.com/bbatsov/ruby-style-guide)) e do seu _framework web_, o _Ruby on Rails_ ([The Rails Style Guide](https://github.com/bbatsov/rails-style-guide)). Desta forma, apenas as personalizações e incrementos às folhas de estilo citadas serão descritas aqui e seu conhecimento é essencial para realizar contribuições neste projeto.

Para realizar uma análise automatizada da qualidade do código do _EasyCook_, a ferramenta de análise estática de código [RuboCop](https://github.com/bbatsov/rubocop) está sendo utilizada.

## 2 - A folha de estilo do _EasyCook_

### Layout do código fonte

* O código deve sempre ser escrito em inglês, a língua da linguagem _Ruby_.
* Use um **tab** por nível de recuo (conhecido como _hard tab_).

```Ruby
# ruim - dois espaços
def algum_metodo
    fazer_algo
end

# bom - um tab
def algum_metodo
	fazer_algo
end
```

* Evite o formato de linha único para as definições de classe sem corpo.

```Ruby
# ruim
class FooError < StandardError; end

# ruim
FooError = Class.new(StandardError)

# bom
class FooError < StandardError
end
```

* Sempre evite o formato de linha único para a definição de métodos, mesmo que ele não tenha nenhum argumento.

```Ruby
# ruim
def muito; alguma_coisa; alguma_outra_coisa; end

# ruim
def metodo_sem_parenteses; corpo end

# ruim
def metodo() corpo end

# bom
def algum_metodo
  corpo
end

# bom
def outro_metodo
end
```

* Idente `when` um nível acima do `case`.

```Ruby
# ruim
case
when musica.nome == 'Misty'
  puts 'Não!'
when musica.duracao > 120
  puts 'Muito tempo'!
when Time.now.hour > 21
  puts "É tarde demais"
else
  musica.play
end

# bom
case
  when musica.nome == 'Misty'
    puts 'Não!'
  when musica.duracao > 120
    puts 'Muito tempo'!
  when Time.now.hour > 21
    puts "É tarde demais"
  else
    musica.Play
end
```

* Evite o uso do `then`.
* Evite atribuir resultados de expressões condicionais à variáveis.
* Evite o encadeamento multi-linha. Caso necessário, incluir o `.` na primeira linha para indicar que a expressão continua.

### Sintaxe

* Evite utilizar o operador ternário, ele dificulta a legibilidade do código.
* Evite utilizar expressões condicionais de única linha, de modo geral.
* A palavra reservada `do` deve ser omitida sempre que possível.

### Strings

* Prefira o uso de insterpolação de strings ao invés de concatenação e formatação.

```Ruby
# ruim
email_com_nome = usuario.nome + ' <' + usuario.email + '>'

# ok
email_com_nome = format('%s <%s>', usuario.nome, usuario.email)

# bom
email_com_nome = "#{usuario.nome} <#{usuario.email}>"
```

* Prefira o uso de aspas simples, a não ser que você precise utilizar interpolação ou símbolos especiais, como `\t`, `\n`, `'` e etc.

```Ruby
# bad
name = "Bozhidar"

# good
name = 'Bozhidar'
```

## 3 - Utilização do RuboCop

1. Instale o _RuboCop_ via terminal:

```Bash
$ gem install rubocop
```

2. Execute o comando a seguir na raíz do projeto para que o _RuboCop_ realize a análise estática do código de forma correta:

```Bash
$ rubocop
```
