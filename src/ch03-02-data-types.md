## Data Types

Todo valor em Rust tem um determinado _tipo de dado_, que informa ao Rust que
espécie de dado está sendo especificada para que ele saiba como trabalhar com
esse dado. Veremos dois subconjuntos de tipos de dados: escalares e compostos.

Lembre-se de que o Rust é uma linguagem de _tipagem estática_, o que significa
que precisa conhecer os tipos de todas as variáveis em tempo de compilação. Em
geral, o compilador consegue inferir qual tipo queremos usar com base no valor e
na maneira como o usamos. Nos casos em que vários tipos são possíveis, como
quando convertemos uma `String` em um tipo numérico usando `parse` na seção
[“Comparação do palpite com o número
secreto”][comparing-the-guess-to-the-secret-number]<!-- ignore --> do Capítulo
2, precisamos adicionar uma anotação de tipo, assim:

```rust
let guess: u32 = "42".parse().expect("Not a number!");
```

Se não adicionarmos a anotação de tipo `: u32` mostrada no código anterior, o
Rust exibirá o erro a seguir, que significa que o compilador precisa que
forneçamos mais informações para saber qual tipo queremos usar:

```console
{{#include ../listings/ch03-common-programming-concepts/output-only-01-no-type-annotations/output.txt}}
```

Você verá anotações de tipo diferentes para outros tipos de dados.

### Tipos escalares

Um tipo _escalar_ representa um único valor. O Rust tem quatro tipos escalares
principais: inteiros, números de ponto flutuante, booleanos e caracteres. Talvez
você já os conheça de outras linguagens de programação. Vamos ver como funcionam
em Rust.

#### Integer Types

Um _inteiro_ é um número sem parte fracionária. Usamos um tipo inteiro no
Capítulo 2, o tipo `u32`. Essa declaração de tipo indica que o valor associado a
ela deve ser um inteiro sem sinal (os tipos inteiros com sinal começam com `i`
em vez de `u`) que ocupa 32 bits de espaço. A Tabela 3-1 mostra os tipos
inteiros nativos do Rust. Podemos usar qualquer uma dessas variantes para
declarar o tipo de um valor inteiro.

<span class="caption">Tabela 3-1: Tipos inteiros em Rust</span>

| Tamanho  | Com sinal  | Sem sinal |
| ------- | ------- | -------- |
| 8 bits   | `i8`    | `u8`     |
| 16 bits  | `i16`   | `u16`    |
| 32 bits  | `i32`   | `u32`    |
| 64 bits  | `i64`   | `u64`    |
| 128 bits | `i128`  | `u128`   |
| Depende da arquitetura | `isize` | `usize`  |

Cada variante pode ter ou não sinal e tem um tamanho explícito. Os termos _com
sinal_ e _sem sinal_ referem-se à possibilidade de o número ser negativo, ou
seja, indicam se o número precisa ter um sinal (com sinal) ou se será sempre
positivo e, portanto, poderá ser representado sem sinal (sem sinal). É como
escrever números no papel: quando o sinal importa, mostramos o número com um
sinal de mais ou de menos. Quando é seguro presumir que o número é positivo,
mostramos o número sem sinal. Os números com sinal são armazenados usando a
representação em [complemento de dois][twos-complement]<!-- ignore
-->.

Cada variante com sinal pode armazenar números de −(2<sup>n − 1</sup>) a
2<sup>n −
1</sup> − 1, inclusive, em que _n_ é o número de bits usados por essa variante.
Assim, um `i8` pode armazenar números de −(2<sup>7</sup>) a 2<sup>7</sup> − 1, o
que equivale a −128 a 127. As variantes sem sinal podem armazenar números de 0 a
2<sup>n</sup> − 1, de modo que um `u8` pode armazenar números de 0 a
2<sup>8</sup> − 1, o que equivale a 0 a 255.

Além disso, os tipos `isize` e `usize` dependem da arquitetura do computador em
que o programa é executado: 64 bits em uma arquitetura de 64 bits e 32 bits em
uma arquitetura de 32 bits.

Você pode escrever literais inteiros em qualquer uma das formas mostradas na
Tabela 3-2. Observe que os literais numéricos que podem ser de vários tipos
numéricos admitem um sufixo que designa o tipo, como em `57u8`. Os literais
numéricos também podem usar `_` como separador visual para facilitar a leitura
do número, como em `1_000`, que terá o mesmo valor que se você tivesse
especificado `1000`.

<span class="caption">Tabela 3-2: Literais inteiros em Rust</span>

| Literais numéricos  | Exemplo       |
| ---------------- | ------------- |
| Decimal          | `98_222`      |
| Hexadecimal              | `0xff`        |
| Octal            | `0o77`        |
| Binário           | `0b1111_0000` |
| Byte (apenas `u8`) | `b'A'`        |

Então, como saber qual tipo inteiro usar? Em caso de dúvida, os padrões do Rust
geralmente são um bom ponto de partida: o tipo inteiro padrão é `i32`. A
principal situação em que você usaria `isize` ou `usize` é ao indexar algum tipo
de coleção.

> ##### Overflow de inteiros
>
> Suponha que você tenha uma variável do tipo `u8` que pode conter valores entre
> 0 e
> 255. Se você tentar alterar a variável para um valor fora desse intervalo,
> como 256, ocorrerá um _overflow de inteiro_, que pode resultar em um de
> dois comportamentos. Quando você compila em modo de depuração, o Rust
> inclui verificações de overflow de inteiros que fazem o programa _entrar
> em pânico_ em tempo de execução se isso ocorrer. O Rust usa a expressão
> _entrar em pânico_ quando um programa termina com um erro. Discutiremos
> os pânicos com mais profundidade na seção [“Erros irrecuperáveis com
> `panic!`”][unrecoverable-errors-with-panic]<!-- ignore --> do Capítulo 9.
>
> Quando você compila em modo de lançamento com a opção `--release`, o Rust
> _não_ inclui verificações de overflow de inteiros que causam pânicos. Em vez
> disso, se ocorrer um overflow, o Rust realiza um _retorno cíclico em
> complemento de dois_. Em resumo, valores superiores ao valor máximo que o tipo
> pode conter “dão a volta” e recomeçam no menor valor que o tipo pode conter.
> No caso de um `u8`, o valor 256 se torna 0, o valor 257 se torna 1 e assim por
> diante. O programa não entrará em pânico, mas a variável terá um valor que
> provavelmente não é o que você esperava. Depender desse comportamento cíclico
> do overflow de inteiros é considerado um erro.
>
> Para tratar explicitamente a possibilidade de overflow, você pode usar estas
> famílias de métodos que a biblioteca padrão fornece para tipos numéricos
> primitivos:
>
> - Usar o comportamento cíclico em todos os modos de compilação com os métodos
>   `wrapping_*`, como `wrapping_add`.
> - Retornar o valor `None` se houver overflow com os métodos `checked_*`.
> - Retornar o valor e um booleano que indica se houve overflow com os métodos
>   `overflowing_*`.
> - Limitar o resultado ao valor mínimo ou máximo com os métodos `saturating_*`.

#### Tipos de ponto flutuante

O Rust também tem dois tipos primitivos para _números de ponto flutuante_, que
são números com um separador decimal. Os tipos de ponto flutuante do Rust são
`f32` e `f64`, que têm 32 bits e 64 bits de tamanho, respectivamente. O tipo
padrão é `f64` porque, nas CPUs modernas, tem aproximadamente a mesma velocidade
que `f32`, mas oferece maior precisão. Todos os tipos de ponto flutuante têm
sinal.

Veja um exemplo de números de ponto flutuante em ação:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-06-floating-point/src/main.rs}}
```

Os números de ponto flutuante são representados de acordo com o padrão IEEE-754.

#### Operações numéricas

Para todos os tipos numéricos, o Rust oferece as operações matemáticas básicas
que você esperaria: adição, subtração, multiplicação, divisão e resto. A divisão
inteira trunca o resultado em direção a zero até o inteiro mais próximo. O
código a seguir mostra como usar cada operação numérica em uma instrução `let`:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-07-numeric-operations/src/main.rs}}
```

Cada expressão nessas instruções usa um operador matemático e resulta em um
único valor, que é então vinculado a uma variável. O [Apêndice
B][appendix_b]<!-- ignore --> contém uma lista de todos os operadores que o Rust
oferece.

#### O tipo booleano

Assim como na maioria das outras linguagens de programação, um tipo booleano em
Rust tem dois valores possíveis: `true` e `false`. Os booleanos ocupam um byte.
O tipo booleano em Rust é especificado com `bool`. Por exemplo:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-08-boolean/src/main.rs}}
```

A principal maneira de usar valores booleanos é por meio de condicionais, como
uma expressão `if`. Abordaremos o funcionamento das expressões `if` em Rust na
seção [“Controle de fluxo”][control-flow]<!-- ignore -->.

#### O tipo caractere

O tipo `char` do Rust é o tipo alfabético mais primitivo da linguagem. Veja
alguns exemplos de declaração de valores `char`:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-09-char/src/main.rs}}
```

Observe que especificamos literais de `char` com aspas simples, ao contrário dos
literais de string, que usam aspas duplas. O tipo `char` do Rust tem 4 bytes de
tamanho e representa um valor escalar Unicode, o que significa que pode
representar muito mais do que apenas ASCII. Letras acentuadas, caracteres
chineses, japoneses e coreanos, emojis e espaços de largura zero são todos
valores `char` válidos em Rust. Os valores escalares Unicode vão de `U+0000` a
`U+D7FF` e de `U+E000` a `U+10FFFF`, inclusive. No entanto, um “caractere” não é
propriamente um conceito em Unicode, portanto sua intuição humana sobre o que é
um “caractere” pode não corresponder ao que é um `char` em Rust. Discutiremos
esse assunto em detalhes em [“Armazenamento de texto codificado em UTF-8 com
strings”][strings]<!-- ignore --> no Capítulo 8.

### Tipos compostos

Os _tipos compostos_ podem agrupar vários valores em um único tipo. O Rust tem
dois tipos compostos primitivos: tuplas e arrays.

#### The Tuple Type

Uma _tupla_ é uma maneira geral de agrupar vários valores de tipos variados em
um único tipo composto. As tuplas têm comprimento fixo: depois de declaradas,
não podem aumentar nem diminuir de tamanho.

Criamos uma tupla escrevendo uma lista de valores separados por vírgulas entre
parênteses. Cada posição da tupla tem um tipo, e os tipos dos diferentes valores
da tupla não precisam ser iguais. Neste exemplo, adicionamos anotações de tipo
opcionais:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-10-tuples/src/main.rs}}
```

A variável `tup` vincula-se à tupla inteira porque uma tupla é considerada um
único elemento composto. Para obter os valores individuais de uma tupla, podemos
usar a correspondência de padrões para desestruturar um valor de tupla, assim:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-11-destructuring-tuples/src/main.rs}}
```

Este programa primeiro cria uma tupla e a vincula à variável `tup`. Em seguida,
usa um padrão com `let` para transformar `tup` em três variáveis separadas, `x`,
`y` e `z`. Chamamos isso de _desestruturação_ porque a operação divide a tupla
em três partes. Por fim, o programa imprime o valor de `y`, que é `6.4`.

Também podemos acessar diretamente um elemento da tupla usando um ponto (`.`)
seguido do índice do valor que queremos acessar. Por exemplo:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-12-tuple-indexing/src/main.rs}}
```

Este programa cria a tupla `x` e depois acessa cada elemento da tupla usando o
respectivo índice. Como na maioria das linguagens de programação, o primeiro
índice de uma tupla é 0.

A tupla sem nenhum valor tem um nome especial, _unidade_. Tanto esse valor
quanto o tipo correspondente são escritos como `()` e representam um valor vazio
ou um tipo de retorno vazio. As expressões retornam implicitamente o valor
unitário se não retornarem nenhum outro valor.

#### O tipo array

Outra maneira de ter uma coleção de vários valores é usar um _array_. Ao
contrário do que ocorre em uma tupla, todos os elementos de um array precisam
ter o mesmo tipo. Diferentemente dos arrays de algumas outras linguagens, os
arrays em Rust têm comprimento fixo.

Escrevemos os valores de um array como uma lista separada por vírgulas entre
colchetes:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-13-arrays/src/main.rs}}
```

Os arrays são úteis quando você quer alocar os dados na pilha, como nos outros
tipos que vimos até agora, em vez de alocá-los no heap (discutiremos a pilha e o
heap em mais detalhes no [Capítulo 4][stack-and-heap]<!-- ignore -->), ou quando
quer garantir que sempre terá um número fixo de elementos. No entanto, um array
não é tão flexível quanto o tipo vetor. Um vetor é um tipo de coleção
semelhante, fornecido pela biblioteca padrão, que _pode_ aumentar ou diminuir de
tamanho porque seu conteúdo fica no heap. Se estiver em dúvida entre usar um
array e um vetor, é provável que deva usar um vetor. O [Capítulo
8][vectors]<!-- ignore --> discute os vetores em mais detalhes.

No entanto, os arrays são mais úteis quando você sabe que o número de elementos
não precisará mudar. Por exemplo, se usasse os nomes dos meses em um programa,
provavelmente usaria um array em vez de um vetor, pois sabe que ele sempre
conterá 12 elementos:

```rust
let months = ["January", "February", "March", "April", "May", "June", "July",
              "August", "September", "October", "November", "December"];
```

Para escrever o tipo de um array, coloque entre colchetes o tipo de cada
elemento, um ponto e vírgula e, em seguida, o número de elementos do array,
assim:

```rust
let a: [i32; 5] = [1, 2, 3, 4, 5];
```

Aqui, `i32` é o tipo de cada elemento. Após o ponto e vírgula, o número `5`
indica que o array contém cinco elementos.

Você também pode inicializar um array para que todos os elementos tenham o mesmo
valor. Para isso, especifique entre colchetes o valor inicial, seguido de um
ponto e vírgula e do comprimento do array, como mostramos aqui:

```rust
let a = [3; 5];
```

O array chamado `a` conterá `5` elementos, todos com o valor inicial `3`. É o
mesmo que escrever `let a = [3, 3, 3, 3, 3];`, mas de forma mais concisa.

<!-- Old headings. Do not remove or links may break. -->
<a id="accessing-array-elements"></a>

#### Acesso aos elementos de um array

Um array é um único bloco de memória de tamanho fixo e conhecido que pode ser
alocado na pilha. Você pode acessar os elementos de um array por meio de
indexação, assim:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-14-array-indexing/src/main.rs}}
```

Neste exemplo, a variável chamada `first` receberá o valor `1` porque esse é o
valor no índice `[0]` do array. A variável chamada `second` receberá o valor `2`
do índice `[1]` do array.

#### Acesso inválido a elementos de um array

Vamos ver o que acontece se você tentar acessar um elemento além do fim do
array. Suponha que você execute este código, semelhante ao jogo de adivinhação
do Capítulo 2, para obter do usuário um índice de array:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust,ignore,panics
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-15-invalid-array-access/src/main.rs}}
```

Esse código compila com sucesso. Se você executá-lo com `cargo run` e digitar
`0`, `1`, `2`, `3` ou `4`, o programa imprimirá o valor correspondente a esse
índice no array. Se, em vez disso, digitar um número além do fim do array, como
`10`, verá uma saída como esta:

<!-- manual-regeneration
cd listings/ch03-common-programming-concepts/no-listing-15-invalid-array-access
cargo run
10
-->

```console
thread 'main' panicked at src/main.rs:19:19:
index out of bounds: the len is 5 but the index is 10
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

O programa gerou um erro em tempo de execução no momento em que usou um valor
inválido na operação de indexação. O programa terminou com uma mensagem de erro
e não executou a instrução `println!` final. Quando você tenta acessar um
elemento por meio de indexação, o Rust verifica se o índice especificado é menor
que o comprimento do array. Se o índice for maior ou igual ao comprimento, o
Rust entrará em pânico. Essa verificação precisa ocorrer em tempo de execução,
especialmente neste caso, porque o compilador não tem como saber qual valor um
usuário digitará quando executar o código mais tarde.

Esse é um exemplo dos princípios de segurança de memória do Rust em ação. Em
muitas linguagens de baixo nível, esse tipo de verificação não é feito e, quando
você fornece um índice incorreto, pode ocorrer um acesso inválido à memória. O
Rust protege você desse tipo de erro encerrando a execução imediatamente em vez
de permitir o acesso à memória e continuar. O Capítulo 9 aborda mais aspectos do
tratamento de erros do Rust e mostra como escrever código legível e seguro que
não entre em pânico nem permita acessos inválidos à memória.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[twos-complement]: https://en.wikipedia.org/wiki/Two%27s_complement
[control-flow]: ch03-05-control-flow.html#control-flow
[strings]: ch08-02-strings.html#storing-utf-8-encoded-text-with-strings
[stack-and-heap]: ch04-01-what-is-ownership.html#the-stack-and-the-heap
[vectors]: ch08-01-vectors.html
[unrecoverable-errors-with-panic]: ch09-01-unrecoverable-errors-with-panic.html
[appendix_b]: appendix-02-operators.md
