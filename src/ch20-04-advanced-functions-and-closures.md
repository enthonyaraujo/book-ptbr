## Funções e closures avançadas

Esta seção explora alguns recursos avançados relacionados a funções e closures,
incluindo ponteiros de função e o retorno de closures.

### Ponteiros para funções

Já falamos sobre como passar closures para funções. Você também pode passar
funções normais para funções! Essa técnica é útil quando você quer passar uma
função que já definiu em vez de definir uma nova closure. As funções sofrem
coerção para o tipo `fn` (com _f_ minúsculo), que não deve ser confundido com a
trait de closure `Fn`. O tipo `fn` é chamado de _ponteiro de função_. Passar
funções com ponteiros de função permitirá que você use funções como argumentos
de outras funções.

A sintaxe para especificar que um parâmetro é um ponteiro de função é semelhante
à das closures, como mostra a Listagem 20-28, em que definimos uma função
`add_one` que soma 1 a seu parâmetro. A função `do_twice` recebe dois
parâmetros, um ponteiro de função para qualquer função que receba um parâmetro
`i32` e retorne um `i32`, e um valor `i32`. A função `do_twice` chama a função
`f` duas vezes, passando a ela o valor de `arg`, e depois soma os resultados das
duas chamadas de função. A função `main` chama `do_twice` com os argumentos
`add_one` e `5`.

<Listing number="20-28" file-name="src/main.rs" caption="Uso do tipo `fn` para aceitar um ponteiro de função como argumento">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-28/src/main.rs}}
```

</Listing>

Esse código imprime `The answer is: 12`. Especificamos que o parâmetro `f` em
`do_twice` é um `fn` que recebe um parâmetro do tipo `i32` e retorna um `i32`.
Podemos então chamar `f` no corpo de `do_twice`. Em `main`, podemos passar o
nome da função `add_one` como primeiro argumento de `do_twice`.

Ao contrário das closures, `fn` é um tipo em vez de uma trait, portanto
especificamos `fn` diretamente como tipo do parâmetro em vez de declarar um
parâmetro de tipo genérico com uma das traits `Fn` como limite de trait.

Os ponteiros de função implementam as três traits de closure (`Fn`, `FnMut` e
`FnOnce`), o que significa que você sempre pode passar um ponteiro de função
como argumento para uma função que espera uma closure. O ideal é escrever
funções usando um tipo genérico e uma das traits de closure para que suas
funções possam aceitar tanto funções quanto closures.

Dito isso, um exemplo de situação em que você gostaria de aceitar apenas `fn` e
não closures é ao interagir com código externo que não dispõe de closures.
Funções C podem aceitar funções como argumentos, mas C não tem closures.

Como exemplo de situação em que você poderia usar tanto uma closure definida no
próprio local de uso quanto uma função nomeada, vamos examinar um uso do método
`map` fornecido pela trait `Iterator` na biblioteca padrão. Para usar o método
`map` para transformar um vetor de números em um vetor de strings, poderíamos
usar uma closure, como na Listagem 20-29.

<Listing number="20-29" caption="Uso de uma closure com o método `map` para converter números em strings">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-29/src/main.rs:here}}
```

</Listing>

Ou poderíamos indicar o nome de uma função como argumento de `map` em vez da
closure. A Listagem 20-30 mostra como isso ficaria.

<Listing number="20-30" caption="Uso da função `String::to_string` com o método `map` para converter números em strings">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-30/src/main.rs:here}}
```

</Listing>

Observe que precisamos usar a sintaxe totalmente qualificada de que falamos na
seção [“Traits avançadas”][advanced-traits]<!-- ignore --> porque há várias
funções disponíveis chamadas `to_string`.

Aqui, usamos a função `to_string` definida na trait `ToString`, que a biblioteca
padrão implementou para qualquer tipo que implemente `Display`.

Lembre-se de que, como vimos na seção [“Valores de
enum”][enum-values]<!-- ignore --> do Capítulo 6, o nome de cada variante de
enum que definimos também se torna uma função inicializadora. Podemos usar essas
funções inicializadoras como ponteiros de função que implementam as traits de
closure, o que significa que podemos especificar as funções inicializadoras como
argumentos para métodos que recebem closures, como se vê na Listagem 20-31.

<Listing number="20-31" caption="Uso de um inicializador de enum com o método `map` para criar uma instância de `Status` a partir de números">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-31/src/main.rs:here}}
```

</Listing>

Aqui, criamos instâncias de `Status::Value` usando cada valor `u32` do intervalo
no qual `map` é chamado, por meio da função inicializadora de `Status::Value`.
Algumas pessoas preferem esse estilo e outras preferem usar closures. Ambos são
compilados no mesmo código, portanto use o estilo que lhe parecer mais claro.

### Retorno de closures

As closures são representadas por traits, o que significa que você não pode
retornar closures diretamente. Na maioria dos casos em que você poderia querer
retornar uma trait, pode usar em seu lugar o tipo concreto que implementa a
trait como valor de retorno da função. No entanto, em geral não é possível fazer
isso com closures porque elas não têm um tipo concreto que possa ser retornado.
Por exemplo, você não pode usar o ponteiro de função `fn` como tipo de retorno
se a closure capturar qualquer valor de seu escopo.

Em vez disso, normalmente você usará a sintaxe `impl Trait` que aprendemos no
Capítulo 10. Você pode retornar qualquer tipo de função usando `Fn`, `FnOnce` e
`FnMut`. Por exemplo, o código da Listagem 20-32 compilará sem problemas.

<Listing number="20-32" caption="Retorno de uma closure a partir de uma função usando a sintaxe `impl Trait`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-32/src/lib.rs}}
```

</Listing>

No entanto, como observamos na seção [“Inferência e anotação de tipos de
closures”][closure-types]<!-- ignore --> do Capítulo 13, cada closure também tem
seu próprio tipo distinto. Se precisar trabalhar com várias funções que tenham a
mesma assinatura, mas implementações diferentes, você precisará usar um objeto
de trait para elas. Considere o que acontece se escrever código como o da
Listagem 20-33.

<Listing file-name="src/main.rs" number="20-33" caption="Criação de um `Vec<T>` de closures definidas por funções que retornam tipos `impl Fn`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-33/src/main.rs}}
```

</Listing>

Aqui temos duas funções, `returns_closure` e `returns_initialized_closure`, que
retornam ambas `impl Fn(i32) -> i32`. Observe que as closures que elas retornam
são diferentes, embora implementem o mesmo tipo. Se tentarmos compilar isso, o
Rust nos informará que não vai funcionar:

```text
{{#include ../listings/ch20-advanced-features/listing-20-33/output.txt}}
```

A mensagem de erro nos diz que, sempre que retornamos um `impl Trait`, o Rust
cria um _tipo opaco_ único, um tipo em que não podemos ver os detalhes do que o
Rust constrói para nós nem adivinhar o tipo que o Rust gerará para escrevê-lo
por conta própria. Assim, embora essas funções retornem closures que implementam
a mesma trait, `Fn(i32) -> i32`, os tipos opacos que o Rust gera para cada uma
são distintos. (Isso é semelhante à maneira como o Rust produz tipos concretos
diferentes para blocos assíncronos distintos mesmo quando eles têm o mesmo tipo
de saída, como vimos em [“O tipo `Pin` e a trait
`Unpin`”][future-types]<!-- ignore --> no Capítulo 17.) Já vimos algumas vezes
uma solução para esse problema. Podemos usar um objeto de trait, como na
Listagem 20-34.

<Listing number="20-34" caption="Criação de um `Vec<T>` de closures definidas por funções que retornam `Box<dyn Fn>` para que tenham o mesmo tipo">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-34/src/main.rs:here}}
```

</Listing>

Esse código compilará sem problemas. Para saber mais sobre objetos de trait,
consulte a seção [“Uso de objetos de trait para abstrair o comportamento
compartilhado”][trait-objects]<!-- ignore --> no Capítulo 18.

A seguir, vamos examinar as macros!

[advanced-traits]: ch20-02-advanced-traits.html#advanced-traits
[enum-values]: ch06-01-defining-an-enum.html#enum-values
[closure-types]: ch13-01-closures.html#closure-type-inference-and-annotation
[future-types]: ch17-03-more-futures.html
[trait-objects]: ch18-02-trait-objects.html
