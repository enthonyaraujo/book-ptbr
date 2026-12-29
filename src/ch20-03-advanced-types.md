## Tipos avançados

O sistema de tipos do Rust tem alguns recursos que já mencionamos, mas ainda não
discutimos. Começaremos discutindo os newtypes em geral ao examinarmos por que
são úteis como tipos. Depois, passaremos aos aliases de tipos, um recurso
semelhante aos newtypes, mas com semântica ligeiramente diferente. Também
discutiremos o tipo `!` e os tipos de tamanho dinâmico.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-newtype-pattern-for-type-safety-and-abstraction"></a>

### Segurança de tipos e abstração com o padrão newtype

Esta seção pressupõe que você tenha lido a seção anterior [“Implementação de
traits externas com o padrão newtype”][newtype]<!-- ignore -->. O padrão newtype
também é útil para tarefas além das que discutimos até agora, incluindo garantir
estaticamente que valores nunca sejam confundidos e indicar as unidades de um
valor. Você viu um exemplo de uso de newtypes para indicar unidades na Listagem
20-16. Lembre-se de que as structs `Millimeters` e `Meters` envolviam valores
`u32` em um newtype. Se escrevêssemos uma função com um parâmetro do tipo
`Millimeters`, não conseguiríamos compilar um programa que acidentalmente
tentasse chamar essa função com um valor do tipo `Meters` ou um simples `u32`.

Também podemos usar o padrão newtype para abstrair alguns detalhes de
implementação de um tipo. O novo tipo pode expor uma API pública diferente da
API do tipo interno privado.

Os newtypes também podem ocultar a implementação interna. Por exemplo,
poderíamos fornecer um tipo `People` para envolver um `HashMap<i32, String>` que
armazena o ID de uma pessoa associado a seu nome. O código que usasse `People`
só interagiria com a API pública que fornecêssemos, como um método para
adicionar uma string de nome à coleção `People`. Esse código não precisaria
saber que atribuímos internamente um ID `i32` aos nomes. O padrão newtype é uma
maneira leve de obter encapsulamento para ocultar detalhes de implementação, que
discutimos na seção [“Encapsulamento que oculta detalhes de
implementação”][encapsulation-that-hides-implementation-details]<!-- ignore -->
do Capítulo 18.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-type-synonyms-with-type-aliases"></a>

### Type Synonyms and Type Aliases

O Rust oferece a possibilidade de declarar um _alias de tipo_ para dar outro
nome a um tipo existente. Para isso, usamos a palavra-chave `type`. Por exemplo,
podemos criar o alias `Kilometers` para `i32` desta forma:

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-04-kilometers-alias/src/main.rs:here}}
```

Agora o alias `Kilometers` é um _sinônimo_ de `i32`. Ao contrário dos tipos
`Millimeters` e `Meters` que criamos na Listagem 20-16, `Kilometers` não é um
tipo novo e separado. Os valores que têm o tipo `Kilometers` serão tratados da
mesma forma que os valores do tipo `i32`:

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-04-kilometers-alias/src/main.rs:there}}
```

Como `Kilometers` e `i32` são o mesmo tipo, podemos somar valores de ambos os
tipos e passar valores `Kilometers` a funções que recebem parâmetros `i32`. No
entanto, ao usar esse método, não obtemos os benefícios de verificação de tipos
que obtemos com o padrão newtype discutido anteriormente. Em outras palavras, se
confundirmos valores `Kilometers` e `i32` em algum lugar, o compilador não nos
dará um erro.

O principal caso de uso dos sinônimos de tipos é reduzir a repetição. Por
exemplo, poderíamos ter um tipo extenso como este:

```rust,ignore
Box<dyn Fn() + Send + 'static>
```

Escrever esse tipo extenso em assinaturas de funções e como anotações de tipo
por todo o código pode ser cansativo e propenso a erros. Imagine ter um projeto
cheio de código como o da Listagem 20-25.

<Listing number="20-25" caption="Uso de um tipo longo em muitos lugares">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-25/src/main.rs:here}}
```

</Listing>

Um alias de tipo torna esse código mais fácil de gerenciar ao reduzir a
repetição. Na Listagem 20-26, introduzimos um alias chamado `Thunk` para o tipo
verboso e podemos substituir todos os usos do tipo pelo alias mais curto
`Thunk`.

<Listing number="20-26" caption="Introdução de um alias de tipo, `Thunk`, para reduzir a repetição">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-26/src/main.rs:here}}
```

</Listing>

Esse código é muito mais fácil de ler e escrever! Escolher um nome significativo
para um alias de tipo também pode ajudar a comunicar sua intenção (_thunk_ é uma
palavra que designa código a ser avaliado em um momento posterior, portanto é um
nome apropriado para uma closure que fica armazenada).

Os aliases de tipos também são comumente usados com o tipo `Result<T, E>` para
reduzir a repetição. Considere o módulo `std::io` da biblioteca padrão. As
operações de E/S costumam retornar um `Result<T, E>` para lidar com situações em
que as operações falham. Essa biblioteca tem uma struct `std::io::Error` que
representa todos os erros de E/S possíveis. Muitas das funções em `std::io`
retornarão `Result<T, E>` em que o `E` é `std::io::Error`, como estas funções da
trait `Write`:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-05-write-trait/src/lib.rs}}
```

O `Result<..., Error>` se repete bastante. Por isso, `std::io` tem esta
declaração de alias de tipo:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-06-result-alias/src/lib.rs:here}}
```

Como essa declaração está no módulo `std::io`, podemos usar o alias totalmente
qualificado `std::io::Result<T>`, ou seja, um `Result<T, E>` com o `E`
preenchido como `std::io::Error`. As assinaturas das funções da trait `Write`
acabam ficando assim:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-06-result-alias/src/lib.rs:there}}
```

O alias de tipo ajuda de duas maneiras. Ele torna o código mais fácil de
escrever _e_ nos dá uma interface consistente em todo o `std::io`. Como é um
alias, é apenas mais um `Result<T, E>`, o que significa que podemos usar com ele
quaisquer métodos que funcionem com `Result<T, E>`, bem como sintaxe especial
como o operador `?`.

### O tipo never, que nunca retorna

O Rust tem um tipo especial chamado `!`, conhecido no jargão da teoria dos tipos
como _tipo vazio_ porque não tem valores. Preferimos chamá-lo de _tipo never_
porque ele ocupa o lugar do tipo de retorno quando uma função nunca retorna.
Veja um exemplo:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-07-never-type/src/lib.rs:here}}
```

Lemos esse código como “a função `bar` retorna never”. As funções que retornam
never são chamadas de _funções divergentes_. Não podemos criar valores do tipo
`!`, portanto não há nenhuma possibilidade de `bar` retornar.

Mas para que serve um tipo para o qual nunca se podem criar valores? Lembre-se
do código da Listagem 2-5, parte do jogo de adivinhar o número. Reproduzimos um
trecho dele aqui na Listagem 20-27.

<Listing number="20-27" caption="Um `match` com um braço que termina em `continue`">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-05/src/main.rs:ch19}}
```

</Listing>

Na ocasião, deixamos de lado alguns detalhes desse código. Na seção [“A
construção de fluxo de controle
`match`”][the-match-control-flow-construct]<!-- ignore --> do Capítulo 6,
discutimos que todos os braços de `match` precisam retornar o mesmo tipo. Assim,
por exemplo, o código a seguir não funciona:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-08-match-arms-different-types/src/main.rs:here}}
```

O tipo de `guess` nesse código teria de ser um inteiro _e_ uma string, e o Rust
exige que `guess` tenha apenas um tipo. Então, o que `continue` retorna? Como
pudemos retornar um `u32` de um braço e ter outro braço que termina com
`continue` na Listagem 20-27?

Como você deve ter adivinhado, `continue` tem um valor `!`. Ou seja, quando o
Rust calcula o tipo de `guess`, ele examina os dois braços de correspondência, o
primeiro com um valor de tipo `u32` e o segundo com um valor `!`. Como `!` nunca
pode ter um valor, o Rust decide que o tipo de `guess` é `u32`.

A maneira formal de descrever esse comportamento é dizer que expressões do tipo
`!` podem sofrer coerção para qualquer outro tipo. Podemos terminar esse braço
de `match` com `continue` porque `continue` não retorna um valor. Em vez disso,
ele transfere o controle de volta ao início do laço, portanto, no caso de `Err`,
nunca atribuímos um valor a `guess`.

O tipo never também é útil com a macro `panic!`. Lembre-se da função `unwrap`
que chamamos em valores `Option<T>` para produzir um valor ou entrar em pânico,
com esta definição:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-09-unwrap-definition/src/lib.rs:here}}
```

Nesse código, acontece o mesmo que no `match` da Listagem 20-27. O Rust vê que
`val` tem o tipo `T` e `panic!` tem o tipo `!`, portanto o resultado da
expressão `match` como um todo é `T`. Esse código funciona porque `panic!` não
produz um valor, ele encerra o programa. No caso de `None`, não retornaremos um
valor de `unwrap`, portanto esse código é válido.

Uma última expressão que tem o tipo `!` é um laço:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-10-loop-returns-never/src/main.rs:here}}
```

Aqui, o laço nunca termina, portanto `!` é o tipo da expressão. No entanto, isso
não seria verdade se incluíssemos um `break`, pois o laço terminaria quando
chegasse ao `break`.

### Dynamically Sized Types and the `Sized` Trait

O Rust precisa saber certos detalhes sobre seus tipos, como quanto espaço alocar
para um valor de determinado tipo. Isso deixa um aspecto de seu sistema de tipos
um pouco confuso à primeira vista, o conceito de _tipos de tamanho dinâmico_. Às
vezes chamados de _DSTs_ ou _tipos sem tamanho definido_, esses tipos nos
permitem escrever código usando valores cujo tamanho só podemos conhecer em
tempo de execução.

Vamos nos aprofundar nos detalhes de um tipo de tamanho dinâmico chamado `str`,
que temos usado ao longo do livro. Isso mesmo, não é `&str`, e sim `str` por si
só que é um DST. Em muitos casos, como ao armazenar texto inserido por um
usuário, só podemos saber o comprimento da string em tempo de execução. Isso
significa que não podemos criar uma variável do tipo `str` nem receber um
argumento do tipo `str`. Considere o código a seguir, que não funciona:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-11-cant-create-str/src/main.rs:here}}
```

O Rust precisa saber quanta memória alocar para qualquer valor de um determinado
tipo, e todos os valores de um tipo devem usar a mesma quantidade de memória. Se
o Rust nos permitisse escrever esse código, esses dois valores `str` precisariam
ocupar a mesma quantidade de espaço. Mas eles têm comprimentos diferentes.
Enquanto `s1` precisa de 12 bytes de armazenamento, `s2` precisa de 15. É por
isso que não é possível criar uma variável que armazene um tipo de tamanho
dinâmico.

Então, o que fazemos? Neste caso, você já sabe a resposta. Definimos o tipo de
`s1` e `s2` como slice de string (`&str`) em vez de `str`. Lembre-se de que,
como vimos na seção [“Slices de string”][string-slices]<!-- ignore --> do
Capítulo 4, a estrutura de dados de um slice armazena apenas a posição inicial e
o comprimento do slice. Assim, embora `&T` seja um único valor que armazena o
endereço de memória em que o `T` está localizado, um slice de string consiste em
_dois_ valores, o endereço do `str` e seu comprimento. Desse modo, podemos saber
o tamanho de um valor de slice de string em tempo de compilação. Ele é o dobro
do tamanho de um `usize`. Ou seja, sempre sabemos o tamanho de um slice de
string, independentemente do comprimento da string a que ele se refere. Em
geral, é dessa maneira que os tipos de tamanho dinâmico são usados em Rust. Eles
têm um metadado extra que armazena o tamanho da informação dinâmica. A regra de
ouro dos tipos de tamanho dinâmico é que devemos sempre colocar os valores de
tipos de tamanho dinâmico por trás de algum tipo de ponteiro.

Podemos combinar `str` com todos os tipos de ponteiros, por exemplo, `Box<str>`
ou `Rc<str>`. Na verdade, você já viu isso antes, mas com outro tipo de tamanho
dinâmico, as traits. Toda trait é um tipo de tamanho dinâmico ao qual podemos
nos referir usando o nome da trait. Na seção [“Uso de objetos de trait para
abstrair o comportamento
compartilhado”][using-trait-objects-to-abstract-over-shared-behavior]<!--
ignore --> do Capítulo 18, mencionamos que, para usar traits como objetos de
trait, precisamos colocá-las por trás de um ponteiro, como `&dyn Trait` ou
`Box<dyn
Trait>` (`Rc<dyn Trait>` também funcionaria).

Para trabalhar com DSTs, o Rust fornece a trait `Sized` para determinar se o
tamanho de um tipo é conhecido em tempo de compilação ou não. Essa trait é
implementada automaticamente para tudo cujo tamanho é conhecido em tempo de
compilação. Além disso, o Rust adiciona implicitamente um limite de `Sized` a
toda função genérica. Ou seja, uma definição de função genérica como esta:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-12-generic-fn-definition/src/lib.rs}}
```

na verdade é tratada como se tivéssemos escrito isto:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-13-generic-implicit-sized-bound/src/lib.rs}}
```

Por padrão, funções genéricas funcionarão apenas com tipos de tamanho conhecido
em tempo de compilação. No entanto, você pode usar a seguinte sintaxe especial
para flexibilizar essa restrição:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-14-generic-maybe-sized/src/lib.rs}}
```

Um limite de trait `?Sized` significa “`T` pode ou não ser `Sized`”, e essa
notação substitui a regra padrão de que os tipos genéricos devem ter tamanho
conhecido em tempo de compilação. A sintaxe `?Trait` com esse significado só
está disponível para `Sized`, e não para outras traits.

Observe também que trocamos o tipo do parâmetro `t` de `T` para `&T`. Como o
tipo pode não ser `Sized`, precisamos usá-lo por trás de algum tipo de ponteiro.
Neste caso, escolhemos uma referência.

A seguir, falaremos sobre funções e closures!

[encapsulation-that-hides-implementation-details]: ch18-01-what-is-oo.html#encapsulation-that-hides-implementation-details
[string-slices]: ch04-03-slices.html#string-slices
[the-match-control-flow-construct]: ch06-02-match.html#the-match-control-flow-construct
[using-trait-objects-to-abstract-over-shared-behavior]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[newtype]: ch20-02-advanced-traits.html#implementing-external-traits-with-the-newtype-pattern
