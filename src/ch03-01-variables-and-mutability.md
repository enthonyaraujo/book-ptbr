## Variables and Mutability

Como mencionamos na seção [“Armazenamento de valores em
variáveis”][storing-values-with-variables]<!-- ignore -->, por padrão, as
variáveis são imutáveis. Essa é uma das muitas maneiras pelas quais o Rust
incentiva você a escrever código que aproveite a segurança e a facilidade de
trabalhar com concorrência que a linguagem oferece. No entanto, você ainda tem a
opção de tornar as variáveis mutáveis. Vamos explorar como e por que o Rust
incentiva você a dar preferência à imutabilidade e por que às vezes pode ser
interessante abrir mão dela.

Quando uma variável é imutável, depois que um valor é vinculado a um nome, você
não pode mudar esse valor. Para ilustrar isso, gere um projeto chamado
_variables_ no diretório _projects_ usando `cargo new variables`.

Em seguida, no novo diretório _variables_, abra _src/main.rs_ e substitua o
código pelo seguinte, que ainda não compilará:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-01-variables-are-immutable/src/main.rs}}
```

Salve e execute o programa usando `cargo run`. Você deverá receber uma mensagem
de erro relacionada à imutabilidade, como mostra esta saída:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-01-variables-are-immutable/output.txt}}
```

Este exemplo mostra como o compilador ajuda você a encontrar erros nos
programas. Erros de compilação podem ser frustrantes, mas, na verdade,
significam apenas que seu programa ainda não faz o que você quer de maneira
segura. Eles _não_ significam que você não saiba programar bem! Mesmo Rustaceans
experientes ainda recebem erros de compilação.

Você recebeu a mensagem de erro
`` cannot assign twice to immutable variable `x` `` porque tentou atribuir um
segundo valor à variável imutável `x`.

É importante recebermos erros em tempo de compilação quando tentamos alterar um
valor definido como imutável, pois é justamente essa situação que pode causar
erros no programa. Se uma parte do código pressupõe que um valor nunca mudará e
outra parte altera esse valor, é possível que a primeira parte do código não
faça aquilo para que foi projetada. Pode ser difícil rastrear a causa desse tipo
de erro depois que ele ocorre, sobretudo quando o segundo trecho de código muda
o valor apenas _às vezes_. O compilador do Rust garante que, quando você declara
que um valor não mudará, ele realmente não mudará, de modo que você não precisa
monitorá-lo por conta própria. Assim, fica mais fácil raciocinar sobre o código.

Mas a mutabilidade pode ser muito útil e facilitar a escrita do código. Embora
as variáveis sejam imutáveis por padrão, você pode torná-las mutáveis
adicionando `mut` antes do nome da variável, como fez no [Capítulo
2][storing-values-with-variables]<!-- ignore -->. Adicionar `mut` também
comunica sua intenção aos futuros leitores do código, indicando que outras
partes do código alterarão o valor dessa variável.

Por exemplo, vamos alterar _src/main.rs_ para que fique assim:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-02-adding-mut/src/main.rs}}
```

Agora, quando executamos o programa, obtemos o seguinte:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-02-adding-mut/output.txt}}
```

Podemos mudar o valor vinculado a `x` de `5` para `6` quando usamos `mut`. Em
última análise, cabe a você decidir se vai usar a mutabilidade, dependendo do
que considerar mais claro naquela situação específica.

<!-- Old headings. Do not remove or links may break. -->
<a id="constants"></a>

### Declaring Constants

Assim como as variáveis imutáveis, as _constantes_ são valores vinculados a um
nome que não podem mudar, mas há algumas diferenças entre constantes e
variáveis.

Primeiro, não é permitido usar `mut` com constantes. As constantes são sempre
imutáveis, e não apenas por padrão. Você declara constantes com a palavra-chave
`const` em vez da palavra-chave `let`, e a anotação do tipo do valor é
_obrigatória_. Abordaremos os tipos e as anotações de tipo na próxima seção,
[“Tipos de dados”][data-types]<!-- ignore -->, então não se preocupe com os
detalhes agora. Basta saber que você deve sempre anotar o tipo.

As constantes podem ser declaradas em qualquer escopo, inclusive no escopo
global, o que as torna úteis para valores que muitas partes do código precisam
conhecer.

A última diferença é que só se pode atribuir a uma constante uma expressão
constante, e não o resultado de um cálculo que só possa ser feito em tempo de
execução.

Veja um exemplo de declaração de constante:

```rust
const THREE_HOURS_IN_SECONDS: u32 = 60 * 60 * 3;
```

O nome da constante é `THREE_HOURS_IN_SECONDS`, e seu valor é o resultado da
multiplicação de 60 (o número de segundos em um minuto) por 60 (o número de
minutos em uma hora) por 3 (o número de horas que queremos contar neste
programa). A convenção de nomenclatura do Rust para constantes é usar apenas
letras maiúsculas, com sublinhados entre as palavras. O compilador consegue
avaliar um conjunto limitado de operações em tempo de compilação, o que nos
permite escrever esse valor de uma maneira mais fácil de entender e verificar em
vez de atribuir a essa constante o valor 10.800. Consulte a [seção sobre
avaliação de constantes da Rust Reference][const-eval] para saber mais sobre as
operações que podem ser usadas na declaração de constantes.

As constantes são válidas durante toda a execução do programa, dentro do escopo
em que foram declaradas. Essa propriedade as torna úteis para valores do domínio
da aplicação que várias partes do programa talvez precisem conhecer, como o
número máximo de pontos que um jogador pode ganhar em um jogo ou a velocidade da
luz.

Dar nomes aos valores fixos usados ao longo do programa, declarando-os como
constantes, ajuda a comunicar o significado desses valores a quem vier a fazer a
manutenção do código. Também é útil ter um único lugar no código que precise ser
alterado caso seja necessário atualizar o valor fixo no futuro.

### Shadowing

Como vimos no tutorial do jogo de adivinhação no [Capítulo
2][comparing-the-guess-to-the-secret-number]<!-- ignore -->, você pode declarar
uma nova variável com o mesmo nome de uma variável anterior. Os Rustaceans dizem
que a primeira variável é _sombreada_ pela segunda, o que significa que a
segunda variável é a que o compilador verá quando você usar o nome da variável.
Na prática, a segunda variável encobre a primeira, de modo que todos os usos do
nome da variável passam a se referir à segunda até que ela própria seja
sombreada ou o escopo termine. Podemos sombrear uma variável usando o mesmo nome
e repetindo o uso da palavra-chave `let` da seguinte forma:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-03-shadowing/src/main.rs}}
```

Este programa primeiro vincula `x` ao valor `5`. Em seguida, cria uma nova
variável `x` repetindo `let x =`, tomando o valor original e somando `1` a ele
para que o valor de `x` seja `6`. Depois, em um escopo interno criado com as
chaves, a terceira instrução `let` também sombreia `x` e cria uma nova variável,
multiplicando o valor anterior por `2` para dar a `x` o valor `12`. Quando esse
escopo termina, o sombreamento interno acaba e `x` volta a valer `6`. Quando
executarmos este programa, ele produzirá a seguinte saída:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-03-shadowing/output.txt}}
```

O sombreamento é diferente de marcar uma variável como `mut` porque receberemos
um erro em tempo de compilação se, por engano, tentarmos atribuir um novo valor
a essa variável sem usar a palavra-chave `let`. Com `let`, podemos fazer algumas
transformações em um valor e, depois de concluí-las, manter a variável imutável.

A outra diferença entre `mut` e o sombreamento é que, como efetivamente criamos
uma nova variável quando usamos a palavra-chave `let` outra vez, podemos mudar o
tipo do valor e reutilizar o mesmo nome. Por exemplo, suponha que nosso programa
peça ao usuário que indique quantos espaços deseja entre trechos de texto
digitando caracteres de espaço e que, depois, queiramos armazenar essa entrada
como um número:

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-04-shadowing-can-change-types/src/main.rs:here}}
```

A primeira variável `spaces` é de um tipo string, e a segunda variável `spaces`
é de um tipo numérico. Assim, o sombreamento nos poupa o trabalho de inventar
nomes diferentes, como `spaces_str` e `spaces_num`, e podemos reutilizar o nome
mais simples, `spaces`. No entanto, se tentarmos usar `mut` para isso, como
mostramos aqui, receberemos um erro em tempo de compilação:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-05-mut-cant-change-types/src/main.rs:here}}
```

O erro diz que não podemos alterar o tipo de uma variável:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-05-mut-cant-change-types/output.txt}}
```

Agora que exploramos como as variáveis funcionam, vamos conhecer outros tipos de
dados que elas podem ter.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[data-types]: ch03-02-data-types.html#data-types
[storing-values-with-variables]: ch02-00-guessing-game-tutorial.html#storing-values-with-variables
[const-eval]: ../reference/const_eval.html
