## The Slice Type

Os _slices_ permitem fazer referência a uma sequência contígua de elementos em
uma [coleção](ch08-00-common-collections.md)<!-- ignore -->. Um slice é um tipo
de referência, portanto não tem ownership.

Veja um pequeno problema de programação: escreva uma função que receba uma
string de palavras separadas por espaços e retorne a primeira palavra que
encontrar nessa string. Se a função não encontrar nenhum espaço na string, a
string inteira deve ser uma única palavra, portanto deve ser retornada por
completo.

> Note: Para apresentar os slices, nesta seção vamos considerar apenas ASCII. Há
> uma discussão mais aprofundada sobre o tratamento de UTF-8 na seção
> [“Armazenamento de texto codificado em UTF-8 com
> strings”][strings]<!-- ignore --> do Capítulo 8.

Vamos examinar como escreveríamos a assinatura dessa função sem usar slices para
entender o problema que eles resolverão:

```rust,ignore
fn first_word(s: &String) -> ?
```

A função `first_word` tem um parâmetro do tipo `&String`. Não precisamos do
ownership, então isso é adequado. (Em Rust idiomático, as funções só assumem o
ownership dos argumentos quando precisam, e os motivos ficarão claros à medida
que avançarmos.) Mas o que devemos retornar? Não temos propriamente uma maneira
de falar sobre *parte* de uma string. No entanto, poderíamos retornar o índice
do fim da palavra, indicado por um espaço. Vamos experimentar, como mostra a
Listagem 4-7.

<Listing number="4-7" file-name="src/main.rs" caption="A função `first_word` que retorna o índice de um byte no parâmetro do tipo `String`">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:here}}
```

</Listing>

Como precisamos percorrer a `String` elemento por elemento e verificar se cada
valor é um espaço, converteremos nossa `String` em um array de bytes usando o
método `as_bytes`.

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:as_bytes}}
```

Em seguida, criamos um iterador sobre o array de bytes usando o método `iter`:

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:iter}}
```

Discutiremos os iteradores com mais detalhes no [Capítulo
13][ch13]<!-- ignore -->. Por enquanto, saiba que `iter` é um método que retorna
cada elemento de uma coleção e que `enumerate` envolve o resultado de `iter` e
passa a retornar cada elemento como parte de uma tupla. O primeiro elemento da
tupla retornada por `enumerate` é o índice, e o segundo é uma referência ao
elemento. Isso é um pouco mais conveniente do que calcularmos o índice por conta
própria.

Como o método `enumerate` retorna uma tupla, podemos usar padrões para
desestruturá-la. Discutiremos os padrões mais a fundo no [Capítulo
6][ch6]<!-- ignore -->. No laço `for`, especificamos um padrão com `i` para o
índice na tupla e `&item` para o único byte na tupla. Como recebemos de
`.iter().enumerate()` uma referência ao elemento, usamos `&` no padrão.

Dentro do laço `for`, procuramos o byte que representa o espaço usando a sintaxe
de literal de byte. Se encontrarmos um espaço, retornamos sua posição. Caso
contrário, retornamos o comprimento da string usando `s.len()`.

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:inside_for}}
```

Agora temos uma forma de descobrir o índice do fim da primeira palavra da
string, mas há um problema. Estamos retornando um `usize` isolado, mas esse
número só tem significado no contexto da `&String`. Em outras palavras, como é
um valor separado da `String`, não há garantia de que continuará válido no
futuro. Considere o programa da Listagem 4-8, que usa a função `first_word` da
Listagem 4-7.

<Listing number="4-8" file-name="src/main.rs" caption="Armazenamento do resultado da chamada à função `first_word` e posterior alteração do conteúdo da `String`">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-08/src/main.rs:here}}
```

</Listing>

Esse programa compila sem erros e também compilaria se usássemos `word` depois
de chamar `s.clear()`. Como `word` não tem nenhuma ligação com o estado de `s`,
`word` ainda contém o valor `5`. Poderíamos usar esse valor `5` com a variável
`s` para tentar extrair a primeira palavra, mas isso seria um erro porque o
conteúdo de `s` mudou desde que salvamos `5` em `word`.

Ter de nos preocupar com a possibilidade de o índice em `word` perder a
sincronia com os dados em `s` é tedioso e propenso a erros! O gerenciamento
desses índices fica ainda mais frágil se escrevermos uma função `second_word`.
Sua assinatura teria de ser assim:

```rust,ignore
fn second_word(s: &String) -> (usize, usize) {
```

Agora estamos acompanhando um índice inicial _e_ um índice final e temos ainda
mais valores que foram calculados a partir de dados em determinado estado, mas
não têm nenhuma ligação com esse estado. Temos três variáveis sem relação entre
si que precisam ser mantidas em sincronia.

Felizmente, o Rust tem uma solução para esse problema: os slices de string.

### String Slices

Um _slice de string_ é uma referência a uma sequência contígua de elementos de
uma `String` e tem a seguinte forma:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-17-slice/src/main.rs:here}}
```

Em vez de uma referência à `String` inteira, `hello` é uma referência a uma
parte da `String`, especificada pelo trecho adicional `[0..5]`. Criamos slices
usando um intervalo entre colchetes, especificando
`[starting_index..ending_index]`, em que _`starting_index`_ é a primeira posição
do slice e _`ending_index`_ é a última posição do slice mais um. Internamente, a
estrutura de dados do slice armazena a posição inicial e o comprimento do slice,
que corresponde a _`ending_index`_ menos _`starting_index`_. Assim, no caso de
`let world = &s[6..11];`, `world` seria um slice que contém um ponteiro para o
byte no índice 6 de `s` e tem comprimento `5`.

A Figura 4-7 mostra isso em um diagrama.

<img alt="Três tabelas: uma tabela representa os dados de s na pilha e aponta para o byte
no índice 0 em uma tabela com os dados da string &quot;hello world&quot; no
heap. A terceira tabela representa os dados do slice world na pilha, que tem
comprimento 5 e aponta para o byte 6 da tabela de dados no heap."
src="img/trpl04-07.svg" class="center" style="width: 50%;" />

<span class="caption">Figura 4-7: Um slice de string que faz referência a parte de uma `String`</span>

Com a sintaxe de intervalo `..` do Rust, se quiser começar no índice 0, você
pode omitir o valor antes dos dois pontos consecutivos. Em outras palavras,
estas expressões são equivalentes:

```rust
let s = String::from("hello");

let slice = &s[0..2];
let slice = &s[..2];
```

Da mesma forma, se o slice incluir o último byte da `String`, você pode omitir o
número final. Isso significa que estas expressões são equivalentes:

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[3..len];
let slice = &s[3..];
```

Você também pode omitir os dois valores para obter um slice da string inteira.
Assim, estas expressões são equivalentes:

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[0..len];
let slice = &s[..];
```

> Note: Os índices do intervalo de um slice de string devem coincidir com
> limites válidos de caracteres UTF-8. Se você tentar criar um slice de
> string no meio de um caractere de vários bytes, o programa terminará com
> um erro.

Com todas essas informações em mente, vamos reescrever `first_word` para
retornar um slice. O tipo que significa “slice de string” é escrito como `&str`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-18-first-word-slice/src/main.rs:here}}
```

</Listing>

Obtemos o índice do fim da palavra da mesma maneira que na Listagem 4-7,
procurando a primeira ocorrência de um espaço. Quando encontramos um espaço,
retornamos um slice de string usando o início da string e o índice do espaço
como índices inicial e final.

Agora, quando chamamos `first_word`, recebemos de volta um único valor vinculado
aos dados subjacentes. O valor é composto de uma referência ao ponto inicial do
slice e do número de elementos no slice.

Retornar um slice também funcionaria para uma função `second_word`:

```rust,ignore
fn second_word(s: &String) -> &str {
```

Agora temos uma API simples com a qual é muito mais difícil cometer erros porque
o compilador garantirá que as referências aos dados da `String` permaneçam
válidas. Lembra-se do erro no programa da Listagem 4-8, em que obtivemos o
índice do fim da primeira palavra, mas depois esvaziamos a string, invalidando o
índice? A lógica daquele código estava incorreta, mas ele não apresentava erros
imediatos. Os problemas surgiriam mais tarde se continuássemos tentando usar o
índice da primeira palavra com uma string esvaziada. Os slices tornam esse erro
impossível e nos avisam muito mais cedo de que há um problema no código. Usar a
versão de `first_word` com slice gerará um erro em tempo de compilação:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-19-slice-error/src/main.rs:here}}
```

</Listing>

Veja o erro do compilador:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-19-slice-error/output.txt}}
```

Lembre-se das regras de empréstimo: se temos uma referência imutável a algo, não
podemos obter também uma referência mutável. Como `clear` precisa truncar a
`String`, é preciso obter uma referência mutável. O `println!` depois da chamada
a `clear` usa a referência em `word`, portanto a referência imutável ainda
precisa estar ativa nesse ponto. O Rust não permite que a referência mutável em
`clear` e a referência imutável em `word` existam ao mesmo tempo, e a compilação
falha. Além de tornar nossa API mais fácil de usar, o Rust eliminou toda uma
classe de erros em tempo de compilação!

<!-- Old headings. Do not remove or links may break. -->

<a id="string-literals-are-slices"></a>

#### Literais de string como slices

Lembre-se de que falamos sobre os literais de string serem armazenados dentro do
binário. Agora que conhecemos os slices, podemos entender adequadamente os
literais de string:

```rust
let s = "Hello, world!";
```

O tipo de `s` aqui é `&str`: trata-se de um slice que aponta para aquele ponto
específico do binário. Esse também é o motivo de os literais de string serem
imutáveis: `&str` é uma referência imutável.

#### String Slices as Parameters

Saber que podemos obter slices de literais e de valores de `String` nos leva a
mais uma melhoria em `first_word`, desta vez na assinatura:

```rust,ignore
fn first_word(s: &String) -> &str {
```

Um Rustacean mais experiente escreveria a assinatura mostrada na Listagem 4-9,
pois ela nos permite usar a mesma função tanto com valores `&String` quanto com
valores `&str`.

<Listing number="4-9" caption="Melhoria da função `first_word` pelo uso de um slice de string como tipo do parâmetro `s`">

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:here}}
```

</Listing>

Se tivermos um slice de string, podemos passá-lo diretamente. Se tivermos uma
`String`, podemos passar um slice da `String` ou uma referência à `String`. Essa
flexibilidade aproveita as coerções de deref, um recurso que abordaremos na
seção [“Uso de coerções de deref em funções e métodos”][deref-coercions]<!--
ignore --> do Capítulo 15.

Definir uma função que receba um slice de string em vez de uma referência a uma
`String` torna nossa API mais geral e útil sem perda de funcionalidade:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:usage}}
```

</Listing>

### Outros slices

Os slices de string, como você pode imaginar, são específicos para strings. Mas
também há um tipo de slice mais geral. Considere este array:

```rust
let a = [1, 2, 3, 4, 5];
```

Assim como podemos querer fazer referência a parte de uma string, podemos querer
fazer referência a parte de um array. Faríamos isso assim:

```rust
let a = [1, 2, 3, 4, 5];

let slice = &a[1..3];

assert_eq!(slice, &[2, 3]);
```

Este slice tem o tipo `&[i32]`. Ele funciona da mesma forma que os slices de
string, armazenando uma referência ao primeiro elemento e um comprimento. Você
usará esse tipo de slice para vários outros tipos de coleções. Discutiremos
essas coleções em detalhes quando falarmos sobre vetores no Capítulo 8.

## Resumo

Os conceitos de ownership, empréstimos e slices garantem a segurança de memória
nos programas Rust em tempo de compilação. A linguagem Rust dá a você controle
sobre o uso da memória da mesma forma que outras linguagens de programação de
sistemas. Mas o fato de o proprietário dos dados liberá-los automaticamente ao
sair de escopo significa que você não precisa escrever e depurar código
adicional para ter esse controle.

O ownership afeta o funcionamento de muitas outras partes do Rust, por isso
voltaremos a falar sobre esses conceitos ao longo do restante do livro. Vamos
passar ao Capítulo 5 e ver como agrupar dados em uma `struct`.

[ch13]: ch13-02-iterators.html
[ch6]: ch06-02-match.html#patterns-that-bind-to-values
[strings]: ch08-02-strings.html#storing-utf-8-encoded-text-with-strings
[deref-coercions]: ch15-02-deref.html#using-deref-coercions-in-functions-and-methods
