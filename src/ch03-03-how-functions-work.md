## Funções

As funções estão por toda parte no código Rust. Você já viu uma das funções mais
importantes da linguagem: a função `main`, que é o ponto de entrada de muitos
programas. Também viu a palavra-chave `fn`, que permite declarar novas funções.

Por convenção, o código Rust usa o estilo _snake case_ para nomes de funções e
variáveis, em que todas as letras são minúsculas e as palavras são separadas por
sublinhados. Veja um programa com um exemplo de definição de função:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-16-functions/src/main.rs}}
```

Definimos uma função em Rust escrevendo `fn` seguido do nome da função e de um
par de parênteses. As chaves indicam ao compilador onde o corpo da função começa
e termina.

Podemos chamar qualquer função que tenhamos definido escrevendo seu nome seguido
de um par de parênteses. Como `another_function` está definida no programa,
podemos chamá-la de dentro da função `main`. Observe que definimos
`another_function` _depois_ da função `main` no código-fonte. Também poderíamos
tê-la definido antes. Para o Rust, não importa onde você define as funções,
desde que estejam definidas em algum lugar de um escopo visível para quem as
chama.

Vamos iniciar um projeto binário chamado _functions_ para explorar melhor as
funções. Coloque o exemplo de `another_function` em _src/main.rs_ e execute-o.
Você deverá ver a seguinte saída:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-16-functions/output.txt}}
```

As linhas são executadas na ordem em que aparecem na função `main`. Primeiro, a
mensagem “Hello, world!” é impressa e, em seguida, `another_function` é chamada
e sua mensagem é impressa.

### Parâmetros

Podemos definir funções com _parâmetros_, que são variáveis especiais que fazem
parte da assinatura de uma função. Quando uma função tem parâmetros, você pode
fornecer a ela valores concretos para esses parâmetros. Tecnicamente, os valores
concretos são chamados de _argumentos_, mas, em conversas informais, as pessoas
costumam usar as palavras _parâmetro_ e _argumento_ indistintamente tanto para
as variáveis na definição de uma função quanto para os valores concretos
passados na chamada de uma função.

Nesta versão de `another_function`, adicionamos um parâmetro:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-17-functions-with-parameters/src/main.rs}}
```

Experimente executar este programa. Você deverá obter a seguinte saída:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-17-functions-with-parameters/output.txt}}
```

A declaração de `another_function` tem um parâmetro chamado `x`. O tipo de `x` é
especificado como `i32`. Quando passamos `5` para `another_function`, a macro
`println!` coloca `5` onde estava o par de chaves que continha `x` na string de
formatação.

Nas assinaturas de funções, você _deve_ declarar o tipo de cada parâmetro. Essa
é uma decisão deliberada no projeto do Rust: exigir anotações de tipo nas
definições de funções significa que o compilador quase nunca precisa que você as
use em outros trechos do código para descobrir a que tipo se refere. O
compilador também consegue oferecer mensagens de erro mais úteis se souber quais
tipos a função espera.

Ao definir vários parâmetros, separe as declarações dos parâmetros com vírgulas,
assim:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-18-functions-with-multiple-parameters/src/main.rs}}
```

Este exemplo cria uma função chamada `print_labeled_measurement` com dois
parâmetros. O primeiro se chama `value` e é um `i32`. O segundo se chama
`unit_label` e é do tipo `char`. A função então imprime um texto que contém
tanto `value` quanto `unit_label`.

Vamos experimentar executar esse código. Substitua o programa que está
atualmente no projeto _functions_, no arquivo _src/main.rs_, pelo exemplo
anterior e execute-o usando `cargo
run`:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-18-functions-with-multiple-parameters/output.txt}}
```

Como chamamos a função com `5` como valor de `value` e `'h'` como valor de
`unit_label`, a saída do programa contém esses valores.

### Instruções e expressões

O corpo de uma função é composto de uma série de instruções que pode terminar
com uma expressão. Até agora, as funções que vimos não incluíam uma expressão
final, mas você já viu uma expressão como parte de uma instrução. Como o Rust é
uma linguagem baseada em expressões, é importante entender essa distinção.
Outras linguagens não fazem as mesmas distinções, então vamos ver o que são
instruções e expressões e como suas diferenças afetam o corpo das funções.

- _Instruções_ são comandos que realizam alguma ação e não retornam um valor.
- _Expressões_ produzem um valor ao serem avaliadas.

Vamos ver alguns exemplos.

Na verdade, já usamos instruções e expressões. Criar uma variável e atribuir um
valor a ela com a palavra-chave `let` é uma instrução. Na Listagem 3-1,
`let y = 6;` é uma instrução.

<Listing number="3-1" file-name="src/main.rs" caption="Declaração de uma função `main` que contém uma instrução">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-01/src/main.rs}}
```

</Listing>

Definições de funções também são instruções. O exemplo anterior inteiro é, por
si só, uma instrução. (No entanto, como veremos em breve, chamar uma função não
é uma instrução.)

As instruções não retornam valores. Portanto, você não pode atribuir uma
instrução `let` a outra variável, como o código a seguir tenta fazer. Você
receberá um erro:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-19-statements-vs-expressions/src/main.rs}}
```

Quando você executar este programa, receberá um erro como este:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-19-statements-vs-expressions/output.txt}}
```

A instrução `let y = 6` não retorna um valor, portanto não há nada a que
vincular `x`. Isso difere do que ocorre em outras linguagens, como C e Ruby, em
que a atribuição retorna o valor atribuído. Nessas linguagens, você pode
escrever `x = y = 6` e fazer com que tanto `x` quanto `y` tenham o valor `6`. Em
Rust, isso não é possível.

As expressões resultam em um valor e compõem a maior parte do restante do código
que você escreverá em Rust. Considere uma operação matemática como `5 + 6`, que
é uma expressão cujo resultado é o valor `11`. As expressões podem fazer parte
de instruções: na Listagem 3-1, o `6` na instrução `let y = 6;` é uma expressão
cujo resultado é o valor `6`. Chamar uma função é uma expressão. Chamar uma
macro é uma expressão. Um novo bloco de escopo criado com chaves é uma
expressão, por exemplo:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-20-blocks-are-expressions/src/main.rs}}
```

Esta expressão:

```rust,ignore
{
    let x = 3;
    x + 1
}
```

é um bloco que, neste caso, resulta em `4`. Esse valor é vinculado a `y` como
parte da instrução `let`. Observe a linha `x + 1` sem ponto e vírgula no final,
diferente da maioria das linhas que você viu até agora. As expressões não
incluem um ponto e vírgula no final. Se você adicionar um ponto e vírgula ao
final de uma expressão, ela se tornará uma instrução e não retornará um valor.
Lembre-se disso ao explorar, a seguir, os valores de retorno das funções e as
expressões.

### Funções com valores de retorno

As funções podem retornar valores ao código que as chama. Não damos nomes aos
valores de retorno, mas precisamos declarar seu tipo depois de uma seta (`->`).
Em Rust, o valor de retorno da função é o valor da última expressão do bloco que
constitui o corpo da função. Você pode retornar antecipadamente de uma função
usando a palavra-chave `return` e especificando um valor, mas a maioria das
funções retorna implicitamente a última expressão. Veja um exemplo de função que
retorna um valor:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-21-function-return-values/src/main.rs}}
```

Não há chamadas de função, macros ou sequer instruções `let` na função `five`,
apenas o número `5` sozinho. Essa é uma função perfeitamente válida em Rust.
Observe que o tipo de retorno da função também está especificado, como `-> i32`.
Experimente executar esse código. A saída deverá ser semelhante a esta:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-21-function-return-values/output.txt}}
```

O `5` em `five` é o valor de retorno da função, por isso o tipo de retorno é
`i32`. Vamos examinar isso em mais detalhes. Há dois pontos importantes:
primeiro, a linha `let x = five();` mostra que estamos usando o valor de retorno
de uma função para inicializar uma variável. Como a função `five` retorna um
`5`, essa linha equivale à seguinte:

```rust
let x = 5;
```

Segundo, a função `five` não tem parâmetros e define o tipo do valor de retorno,
mas seu corpo contém apenas um `5` sem ponto e vírgula porque se trata de uma
expressão cujo valor queremos retornar.

Vamos ver outro exemplo:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-22-function-parameter-and-return/src/main.rs}}
```

A execução desse código imprimirá `The value of x is: 6`. Mas o que acontecerá
se colocarmos um ponto e vírgula no fim da linha que contém `x + 1`,
transformando a expressão em uma instrução?

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-23-statements-dont-return-values/src/main.rs}}
```

A compilação desse código produzirá o seguinte erro:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-23-statements-dont-return-values/output.txt}}
```

A mensagem de erro principal, `mismatched types`, revela o problema central
desse código. A definição da função `plus_one` diz que ela retornará um `i32`,
mas as instruções não resultam em um valor, o que é expresso por `()`, o tipo
unitário. Portanto, nada é retornado, o que contradiz a definição da função e
resulta em erro. Nessa saída, o Rust apresenta uma mensagem que pode ajudar a
resolver o problema: sugere remover o ponto e vírgula, o que corrigiria o erro.
