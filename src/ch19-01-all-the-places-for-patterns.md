## Todos os lugares em que se podem usar padrões

Os padrões aparecem em vários lugares em Rust, e você os tem usado bastante sem
perceber! Esta seção discute todos os lugares em que os padrões são válidos.

### Braços de `match`

Como discutimos no Capítulo 6, usamos padrões nos braços de expressões `match`.
Formalmente, as expressões `match` são definidas pela palavra-chave `match`, um
valor cuja correspondência será verificada e um ou mais braços de
correspondência que consistem em um padrão e uma expressão a ser executada se o
valor corresponder ao padrão daquele braço, assim:

<!--
  Manually formatted rather than using Markdown intentionally: Markdown does not
  support italicizing code in the body of a block like this!
-->

<pre><code>match <em>VALUE</em> {
    <em>PATTERN</em> => <em>EXPRESSION</em>,
    <em>PATTERN</em> => <em>EXPRESSION</em>,
    <em>PATTERN</em> => <em>EXPRESSION</em>,
}</code></pre>

Por exemplo, aqui está a expressão `match` da Listagem 6-5 que verifica a
correspondência de um valor `Option<i32>` na variável `x`:

```rust,ignore
match x {
    None => None,
    Some(i) => Some(i + 1),
}
```

Os padrões nessa expressão `match` são o `None` e o `Some(i)` à esquerda de cada
seta.

Um requisito das expressões `match` é que sejam exaustivas, no sentido de que
todas as possibilidades para o valor na expressão `match` devem ser
contempladas. Uma maneira de garantir que você cobriu todas as possibilidades é
ter um padrão abrangente no último braço. Por exemplo, um nome de variável que
corresponde a qualquer valor nunca pode falhar e, portanto, cobre todos os casos
restantes.

O padrão especial `_` corresponde a qualquer coisa, mas nunca se vincula a uma
variável, por isso é usado com frequência no último braço de correspondência. O
padrão `_` pode ser útil quando você quer ignorar qualquer valor não
especificado, por exemplo. Abordaremos o padrão `_` em mais detalhes em [“Como
ignorar valores em um padrão”][ignoring-values-in-a-pattern]<!-- ignore --> mais
adiante neste capítulo.

### Instruções `let`

Antes deste capítulo, só havíamos discutido explicitamente o uso de padrões com
`match` e `if let`, mas, na verdade, também usamos padrões em outros lugares,
inclusive em instruções `let`. Por exemplo, considere esta atribuição simples a
uma variável com `let`:

```rust
let x = 5;
```

Toda vez que usou uma instrução `let` como essa, você estava usando padrões,
embora talvez não tenha percebido! Mais formalmente, uma instrução `let` tem a
seguinte forma:

<!--
  Manually formatted rather than using Markdown intentionally: Markdown does not
  support italicizing code in the body of a block like this!
-->

<pre>
<code>let <em>PATTERN</em> = <em>EXPRESSION</em>;</code>
</pre>

Em instruções como `let x = 5;`, com um nome de variável na posição PATTERN, o
nome da variável é apenas uma forma particularmente simples de padrão. O Rust
compara a expressão com o padrão e faz atribuições a todos os nomes que
encontra. Assim, no exemplo `let x = 5;`, `x` é um padrão que significa “vincule
o que corresponder aqui à variável `x`”. Como o nome `x` é o padrão inteiro, na
prática esse padrão significa “vincule tudo à variável `x`, seja qual for o
valor”.

Para ver mais claramente o aspecto de correspondência de padrões de `let`,
considere a Listagem 19-1, que usa um padrão com `let` para desestruturar uma
tupla.


<Listing number="19-1" caption="Uso de um padrão para desestruturar uma tupla e criar três variáveis de uma só vez">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-01/src/main.rs:here}}
```

</Listing>

Aqui, verificamos a correspondência de uma tupla com um padrão. O Rust compara o
valor `(1, 2, 3)` com o padrão `(x, y, z)` e vê que o valor corresponde ao
padrão, ou seja, vê que o número de elementos é o mesmo nos dois, por isso
vincula `1` a `x`, `2` a `y` e `3` a `z`. Você pode pensar nesse padrão de tupla
como tendo três padrões de variável individuais aninhados dentro dele.

Se o número de elementos no padrão não corresponder ao número de elementos na
tupla, o tipo como um todo não corresponderá e obteremos um erro do compilador.
Por exemplo, a Listagem 19-2 mostra uma tentativa de desestruturar uma tupla de
três elementos em duas variáveis, o que não funcionará.

<Listing number="19-2" caption="Construção incorreta de um padrão cuja quantidade de variáveis não corresponde ao número de elementos da tupla">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-02/src/main.rs:here}}
```

</Listing>

Tentar compilar esse código resulta neste erro de tipo:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-02/output.txt}}
```

Para corrigir o erro, poderíamos ignorar um ou mais dos valores da tupla usando
`_` ou `..`, como você verá na seção [“Como ignorar valores em um
padrão”][ignoring-values-in-a-pattern]<!-- ignore -->. Se o problema for termos
variáveis demais no padrão, a solução é fazer os tipos corresponderem removendo
variáveis até que o número de variáveis seja igual ao número de elementos na
tupla.

### Expressões condicionais `if let`

No Capítulo 6, discutimos como usar expressões `if let` principalmente como uma
forma mais curta de escrever o equivalente a um `match` que só verifica a
correspondência com um caso. Opcionalmente, `if let` pode ter um `else`
correspondente contendo código a ser executado se o padrão em `if let` não
corresponder.

A Listagem 19-3 mostra que também é possível combinar expressões `if let`, `else
if` e `else if let` de várias maneiras. Isso nos dá mais flexibilidade do que
uma expressão `match`, na qual só podemos expressar um valor para comparar com
os padrões. Além disso, o Rust não exige que as condições em uma série de braços
`if
let`, `else if` e `else if let` tenham relação entre si.

O código da Listagem 19-3 determina qual cor usar no plano de fundo com base em
uma série de verificações de diversas condições. Para este exemplo, criamos
variáveis com valores fixados diretamente no código que um programa real poderia
receber como entrada do usuário.

<Listing number="19-3" file-name="src/main.rs" caption="Combinação de `if let`, `else if`, `else if let` e `else`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-03/src/main.rs}}
```

</Listing>

Se o usuário especificar uma cor favorita, essa cor será usada como plano de
fundo. Se nenhuma cor favorita for especificada e hoje for terça-feira, a cor de
fundo será verde. Caso contrário, se o usuário especificar sua idade como uma
string e conseguirmos interpretá-la como um número, a cor será roxa ou laranja,
dependendo do valor do número. Se nenhuma dessas condições se aplicar, a cor de
fundo será azul.

Essa estrutura condicional nos permite atender a requisitos complexos. Com os
valores que fixamos aqui no código, este exemplo imprimirá `Using purple as the
background color`.

Você pode ver que `if let` também pode introduzir novas variáveis que sombreiam
variáveis existentes da mesma forma que os braços de `match`. A linha
`if let Ok(age) = age` introduz uma nova variável `age` que contém o valor
dentro da variante `Ok`, sombreando a variável `age` existente. Isso significa
que precisamos colocar a condição `if age >
30` dentro desse bloco. Não podemos combinar essas duas condições em `if
let Ok(age) = age && age > 30`. A nova `age` que queremos comparar com 30 só é
válida quando o novo escopo começa com a abertura de chaves.

A desvantagem de usar expressões `if let` é que o compilador não verifica a
exaustividade, enquanto com expressões `match` ele faz essa verificação. Se
omitíssemos o último bloco `else` e, portanto, deixássemos de tratar alguns
casos, o compilador não nos alertaria sobre o possível erro de lógica.

### Laços condicionais `while let`

De construção semelhante à de `if let`, o laço condicional `while let` permite
que um laço `while` seja executado enquanto um padrão continuar correspondendo.
Na Listagem 19-4, mostramos um laço `while let` que espera por mensagens
enviadas entre threads, mas neste caso verificando um `Result` em vez de um
`Option`.

<Listing number="19-4" caption="Uso de um laço `while let` para imprimir valores enquanto `rx.recv()` retornar `Ok`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-04/src/main.rs:here}}
```

</Listing>

Este exemplo imprime `1`, `2` e depois `3`. O método `recv` retira a primeira
mensagem do lado receptor do canal e retorna um `Ok(value)`. Quando vimos `recv`
pela primeira vez no Capítulo 16, desembrulhamos o erro diretamente ou
interagimos com ele como um iterador usando um laço `for`. No entanto, como
mostra a Listagem 19-4, também podemos usar `while let`, pois o método `recv`
retorna um `Ok` toda vez que chega uma mensagem, enquanto o transmissor existir,
e depois produz um `Err` assim que o lado transmissor se desconecta.

### Laços `for`

Em um laço `for`, o valor que vem logo após a palavra-chave `for` é um padrão.
Por exemplo, em `for x in y`, o `x` é o padrão. A Listagem 19-5 demonstra como
usar um padrão em um laço `for` para desestruturar, ou separar em partes, uma
tupla como parte do laço `for`.


<Listing number="19-5" caption="Uso de um padrão em um laço `for` para desestruturar uma tupla">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-05/src/main.rs:here}}
```

</Listing>

O código da Listagem 19-5 imprimirá o seguinte:


```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-05/output.txt}}
```

Adaptamos um iterador usando o método `enumerate` para que ele produza um valor
e o índice desse valor, reunidos em uma tupla. O primeiro valor produzido é a
tupla `(0, 'a')`. Quando esse valor é comparado com o padrão `(index,
value)`, index será `0` e value será `'a'`, imprimindo a primeira linha da
saída.


### Parâmetros de funções

Os parâmetros de funções também podem ser padrões. O código da Listagem 19-6,
que declara uma função chamada `foo` que recebe um parâmetro chamado `x` do tipo
`i32`, a esta altura já deve parecer familiar.

<Listing number="19-6" caption="Uma assinatura de função que usa padrões nos parâmetros">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-06/src/main.rs:here}}
```

</Listing>

A parte `x` é um padrão! Assim como fizemos com `let`, poderíamos verificar a
correspondência de uma tupla nos argumentos de uma função com o padrão. A
Listagem 19-7 separa os valores de uma tupla ao passá-la a uma função.

<Listing number="19-7" file-name="src/main.rs" caption="Uma função com parâmetros que desestruturam uma tupla">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-07/src/main.rs}}
```

</Listing>

Esse código imprime `Current location: (3, 5)`. Os valores `&(3, 5)`
correspondem ao padrão `&(x, y)`, portanto `x` tem o valor `3` e `y` tem o valor
`5`.

Também podemos usar padrões em listas de parâmetros de closures da mesma forma
que em listas de parâmetros de funções, pois as closures são semelhantes a
funções, como discutimos no Capítulo 13.

A esta altura, você já viu várias maneiras de usar padrões, mas eles não
funcionam da mesma forma em todos os lugares em que podemos usá-los. Em alguns
lugares, os padrões precisam ser irrefutáveis. Em outras circunstâncias, podem
ser refutáveis. Discutiremos esses dois conceitos a seguir.

[ignoring-values-in-a-pattern]: ch19-03-pattern-syntax.html#ignoring-values-in-a-pattern
