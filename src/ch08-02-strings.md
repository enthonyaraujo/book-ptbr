## Storing UTF-8 Encoded Text with Strings

Falamos sobre strings no Capítulo 4, mas agora vamos examiná-las mais a fundo. É
comum os Rustaceans iniciantes terem dificuldades com strings por uma combinação
de três motivos: a tendência de Rust a expor possíveis erros, o fato de as
strings serem uma estrutura de dados mais complicada do que muitos programadores
imaginam e o UTF-8. Esses fatores se combinam de uma maneira que pode parecer
difícil para quem vem de outras linguagens de programação.

Discutimos as strings no contexto das coleções porque elas são implementadas
como uma coleção de bytes, com alguns métodos adicionais que oferecem
funcionalidades úteis quando esses bytes são interpretados como texto. Nesta
seção, falaremos sobre as operações em `String` que todo tipo de coleção
oferece, como criação, atualização e leitura. Também discutiremos o que
distingue `String` das outras coleções, em particular, como as diferenças entre
a maneira pela qual as pessoas e os computadores interpretam os dados de uma
`String` complicam a indexação de uma `String`.

<!-- Old headings. Do not remove or links may break. -->

<a id="what-is-a-string"></a>

### Definição de strings

Primeiro, vamos definir o que queremos dizer com o termo _string_. Rust tem
apenas um tipo de string no núcleo da linguagem, o slice de string `str`, que
costumamos ver na forma de empréstimo, `&str`. No Capítulo 4, falamos sobre
slices de string, que são referências a dados de string codificados em UTF-8 e
armazenados em outro lugar. Os literais de string, por exemplo, são armazenados
no binário do programa e, portanto, são slices de string.

O tipo `String`, fornecido pela biblioteca padrão de Rust em vez de implementado
no núcleo da linguagem, é um tipo de string que pode crescer, é mutável, detém o
ownership dos dados e usa a codificação UTF-8. Quando os Rustaceans falam de
“strings” em Rust, podem estar se referindo tanto ao tipo `String` quanto ao
tipo slice de string `&str`, e não exclusivamente a um deles. Embora esta seção
trate principalmente de `String`, ambos os tipos são muito usados na biblioteca
padrão de Rust, e tanto `String` quanto os slices de string usam a codificação
UTF-8.

### Criação de uma string

Muitas das operações disponíveis com `Vec<T>` também estão disponíveis com
`String` porque, na verdade, `String` é implementado como um tipo que encapsula
um vetor de bytes com algumas garantias, restrições e funcionalidades
adicionais. Um exemplo de função que funciona da mesma forma com `Vec<T>` e
`String` é a função `new` para criar uma instância, mostrada na Listagem 8-11.

<Listing number="8-11" caption="Criação de uma nova `String` vazia">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-11/src/main.rs:here}}
```

</Listing>

Essa linha cria uma nova string vazia chamada `s`, na qual podemos então
carregar dados. Muitas vezes, teremos alguns dados iniciais com os quais
queremos começar a string. Para isso, usamos o método `to_string`, disponível em
qualquer tipo que implemente a trait `Display`, como fazem os literais de
string. A Listagem 8-12 mostra dois exemplos.

<Listing number="8-12" caption="Uso do método `to_string` para criar uma `String` a partir de um literal de string">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-12/src/main.rs:here}}
```

</Listing>

Esse código cria uma string que contém `initial contents`.

Também podemos usar a função `String::from` para criar uma `String` a partir de
um literal de string. O código da Listagem 8-13 equivale ao código da Listagem
8-12 que usa `to_string`.

<Listing number="8-13" caption="Uso da função `String::from` para criar uma `String` a partir de um literal de string">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-13/src/main.rs:here}}
```

</Listing>

Como as strings são usadas para tantas coisas, podemos usar muitas APIs
genéricas diferentes para strings, o que nos dá inúmeras opções. Algumas podem
parecer redundantes, mas todas têm sua utilidade! Nesse caso, `String::from` e
`to_string` fazem a mesma coisa, de modo que a escolha entre elas é uma questão
de estilo e legibilidade.

Lembre-se de que as strings são codificadas em UTF-8, portanto podemos incluir
nelas quaisquer dados devidamente codificados, como mostra a Listagem 8-14.

<Listing number="8-14" caption="Armazenamento de saudações em diferentes idiomas em strings">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:here}}
```

</Listing>

Todos esses são valores válidos de `String`.

### Atualização de uma string

Uma `String` pode crescer e seu conteúdo pode mudar, assim como o conteúdo de um
`Vec<T>`, se você inserir mais dados nela. Além disso, você pode usar o operador
`+` ou a macro `format!` para concatenar valores de `String` de forma prática.

<!-- Old headings. Do not remove or links may break. -->

<a id="appending-to-a-string-with-push_str-and-push"></a>

#### Como acrescentar dados com `push_str` ou `push`

Podemos aumentar uma `String` usando o método `push_str` para acrescentar um
slice de string ao final, como mostra a Listagem 8-15.

<Listing number="8-15" caption="Adição de um slice de string ao final de uma `String` com o método `push_str`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-15/src/main.rs:here}}
```

</Listing>

Após essas duas linhas, `s` conterá `foobar`. O método `push_str` recebe um
slice de string porque não queremos necessariamente assumir o ownership do
parâmetro. Por exemplo, no código da Listagem 8-16, queremos poder usar `s2`
depois de acrescentar seu conteúdo ao final de `s1`.

<Listing number="8-16" caption="Uso de um slice de string depois de acrescentar seu conteúdo ao final de uma `String`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-16/src/main.rs:here}}
```

</Listing>

Se o método `push_str` assumisse o ownership de `s2`, não poderíamos imprimir
seu valor na última linha. No entanto, esse código funciona como esperávamos!

O método `push` recebe um único caractere como parâmetro e o adiciona à
`String`. A Listagem 8-17 adiciona a letra _l_ a uma `String` usando o método
`push`.

<Listing number="8-17" caption="Adição de um caractere a um valor de `String` com `push`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-17/src/main.rs:here}}
```

</Listing>

Como resultado, `s` conterá `lol`.

<!-- Old headings. Do not remove or links may break. -->

<a id="concatenation-with-the--operator-or-the-format-macro"></a>

#### Concatenating with `+` or `format!`

Muitas vezes, você vai querer combinar duas strings existentes. Uma maneira de
fazer isso é usar o operador `+`, como mostra a Listagem 8-18.

<Listing number="8-18" caption="Uso do operador `+` para combinar dois valores de `String` em um novo valor de `String`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-18/src/main.rs:here}}
```

</Listing>

A string `s3` conterá `Hello, world!`. O motivo pelo qual `s1` deixa de ser
válida após a adição e o motivo pelo qual usamos uma referência a `s2` têm a ver
com a assinatura do método chamado quando usamos o operador `+`. O operador `+`
usa o método `add`, cuja assinatura é mais ou menos assim:

```rust,ignore
fn add(self, s: &str) -> String {
```

Na biblioteca padrão, você verá que `add` é definido com genéricos e tipos
associados. Aqui, colocamos tipos concretos em seu lugar, que é o que acontece
quando chamamos esse método com valores de `String`. Discutiremos os genéricos
no Capítulo 10. Essa assinatura nos dá as pistas de que precisamos para
compreender os detalhes mais complicados do operador `+`.

Primeiro, `s2` tem um `&`, o que significa que estamos adicionando uma
referência à segunda string à primeira string. Isso se deve ao parâmetro `s` da
função `add`. Só podemos adicionar um slice de string a uma `String`. Não
podemos somar dois valores de `String`. Mas espere, o tipo de `&s2` é `&String`,
e não `&str`, como especificado no segundo parâmetro de `add`. Então, por que a
Listagem 8-18 compila?

Podemos usar `&s2` na chamada a `add` porque o compilador pode converter o
argumento `&String` em um `&str` por coerção. Quando chamamos o método `add`,
Rust usa uma coerção por desreferenciação, que aqui transforma `&s2` em
`&s2[..]`. Discutiremos a coerção por desreferenciação mais a fundo no Capítulo 15.
Como `add` não assume o ownership do parâmetro `s`, `s2` continuará sendo uma
`String` válida após essa operação.

Segundo, podemos ver na assinatura que `add` assume o ownership de `self` porque
`self` _não_ tem um `&`. Isso significa que `s1` na Listagem 8-18 será movida
para a chamada a `add` e deixará de ser válida depois disso. Assim, embora
pareça que `let s3 = s1 + &s2;` vai copiar as duas strings e criar uma nova, na
verdade essa instrução assume o ownership de `s1`, acrescenta ao final uma cópia
do conteúdo de `s2` e então retorna o ownership do resultado. Em outras
palavras, parece que está fazendo muitas cópias, mas não está. A implementação é
mais eficiente do que a cópia.

Se precisarmos concatenar várias strings, o comportamento do operador `+` se
torna difícil de manejar:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-01-concat-multiple-strings/src/main.rs:here}}
```

Neste ponto, `s` será `tic-tac-toe`. Com tantos caracteres `+` e `"`, é difícil
ver o que está acontecendo. Para combinar strings de maneiras mais complicadas,
podemos usar a macro `format!`:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-02-format/src/main.rs:here}}
```

Esse código também define o valor de `s` como `tic-tac-toe`. A macro `format!`
funciona como `println!`, mas, em vez de imprimir a saída na tela, retorna uma
`String` com o conteúdo. A versão do código que usa `format!` é muito mais fácil
de ler, e o código gerado pela macro `format!` usa referências para que essa
chamada não assuma o ownership de nenhum de seus parâmetros.

### Indexação de strings

Em muitas outras linguagens de programação, acessar caracteres individuais de
uma string fazendo referência a eles por índice é uma operação válida e comum.
No entanto, se você tentar acessar partes de uma `String` usando a sintaxe de
indexação em Rust, receberá um erro. Considere o código inválido da Listagem
8-19.

<Listing number="8-19" caption="Tentativa de usar a sintaxe de indexação com uma `String`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-19/src/main.rs:here}}
```

</Listing>

Esse código resultará no seguinte erro:

```console
{{#include ../listings/ch08-common-collections/listing-08-19/output.txt}}
```

O erro diz tudo: as strings de Rust não admitem indexação. Mas por quê? Para
responder a essa pergunta, precisamos discutir como Rust armazena strings na
memória.

#### Representação interna

Uma `String` encapsula um `Vec<u8>`. Vamos examinar algumas das strings de
exemplo da Listagem 8-14, devidamente codificadas em UTF-8. Primeiro, esta:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:spanish}}
```

Nesse caso, `len` será `4`, o que significa que o vetor que armazena a string
`"Hola"` tem 4 bytes de comprimento. Cada uma dessas letras ocupa 1 byte quando
codificada em UTF-8. A linha a seguir, porém, pode surpreender você (observe que
essa string começa com a letra cirílica maiúscula _Ze_, e não com o número 3):

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:russian}}
```

Se alguém lhe perguntasse qual é o comprimento da string, talvez você dissesse 12.
Na verdade, a resposta de Rust é 24. Esse é o número de bytes necessários para
codificar “Здравствуйте” em UTF-8, porque cada valor escalar Unicode nessa
string ocupa 2 bytes de armazenamento. Portanto, um índice nos bytes da string
nem sempre corresponderá a um valor escalar Unicode válido. Para demonstrar
isso, considere este código Rust inválido:

```rust,ignore,does_not_compile
let hello = "Здравствуйте";
let answer = &hello[0];
```

Você já sabe que `answer` não será `З`, a primeira letra. Na codificação UTF-8,
o primeiro byte de `З` é `208` e o segundo é `151`, de modo que parece que
`answer` deveria, de fato, ser `208`, mas `208` por si só não é um caractere
válido. Provavelmente, quem pedisse a primeira letra dessa string não gostaria
de receber `208`. No entanto, esse é o único dado que Rust tem no índice de byte 0.
Em geral, os usuários não querem receber o valor do byte, mesmo que a string
contenha apenas letras latinas. Se `&"hi"[0]` fosse um código válido que
retornasse o valor do byte, retornaria `104`, e não `h`.

A resposta, então, é que, para evitar retornar um valor inesperado e causar bugs
que talvez não fossem descobertos de imediato, Rust simplesmente não compila
esse código e evita mal-entendidos já no início do processo de desenvolvimento.

<!-- Old headings. Do not remove or links may break. -->

<a id="bytes-and-scalar-values-and-grapheme-clusters-oh-my"></a>

#### Bytes, valores escalares e agrupamentos de grafemas

Outro aspecto do UTF-8 é que, na verdade, há três maneiras relevantes de ver as
strings da perspectiva de Rust: como bytes, valores escalares e agrupamentos de
grafemas (o que mais se aproxima do que chamaríamos de _letras_).

Se examinarmos a palavra em hindi “नमस्ते”, escrita no sistema de escrita
devanágari, veremos que ela é armazenada como um vetor de valores `u8` com a
seguinte aparência:

```text
[224, 164, 168, 224, 164, 174, 224, 164, 184, 224, 165, 141, 224, 164, 164,
224, 165, 135]
```

São 18 bytes, e é assim que os computadores, em última análise, armazenam esses
dados. Se os examinarmos como valores escalares Unicode, que é o que o tipo
`char` de Rust representa, esses bytes ficarão assim:

```text
['न', 'म', 'स', '्', 'त', 'े']
```

Temos aqui seis valores de `char`, mas o quarto e o sexto não são letras. São
sinais diacríticos que não fazem sentido por si sós. Por fim, se os examinarmos
como agrupamentos de grafemas, obteremos o que uma pessoa chamaria de quatro
letras que compõem a palavra em hindi:

```text
["न", "म", "स्", "ते"]
```

Rust oferece diferentes maneiras de interpretar os dados brutos das strings que
os computadores armazenam, de modo que cada programa possa escolher a
interpretação de que precisa, independentemente do idioma em que os dados
estejam.

Um último motivo pelo qual Rust não nos permite indexar uma `String` para obter
um caractere é que se espera que as operações de indexação sempre levem tempo
constante (O(1)). Mas não é possível garantir esse desempenho com uma `String`,
porque Rust teria que percorrer o conteúdo desde o início até o índice para
determinar quantos caracteres válidos havia.

### Fatiamento de strings

Indexar uma string costuma ser uma má ideia porque não fica claro qual deveria
ser o tipo de retorno da operação de indexação da string: o valor de um byte, um
caractere, um agrupamento de grafemas ou um slice de string. Por isso, se você
realmente precisa usar índices para criar slices de string, Rust pede que seja
mais específico.

Em vez de indexar com `[]` e um único número, você pode usar `[]` com um
intervalo para criar um slice de string que contenha bytes específicos:

```rust
let hello = "Здравствуйте";

let s = &hello[0..4];
```

Aqui, `s` será um `&str` que contém os primeiros 4 bytes da string. Mencionamos
anteriormente que cada um desses caracteres ocupava 2 bytes, o que significa que
`s` será `Зд`.

Se tentássemos criar um slice com apenas parte dos bytes de um caractere usando
algo como `&hello[0..1]`, Rust entraria em pânico em tempo de execução da mesma
forma que se acessássemos um índice inválido em um vetor:

```console
{{#include ../listings/ch08-common-collections/output-only-01-not-char-boundary/output.txt}}
```

Tenha cuidado ao criar slices de string com intervalos, pois isso pode fazer seu
programa encerrar abruptamente.

<!-- Old headings. Do not remove or links may break. -->

<a id="methods-for-iterating-over-strings"></a>

### Iteração sobre strings

A melhor maneira de operar sobre partes de strings é indicar explicitamente se
você quer caracteres ou bytes. Para obter valores escalares Unicode individuais,
use o método `chars`. Chamar `chars` em “Зд” separa e retorna dois valores do
tipo `char`, e você pode iterar sobre o resultado para acessar cada elemento:

```rust
for c in "Зд".chars() {
    println!("{c}");
}
```

Esse código imprimirá o seguinte:

```text
З
д
```

Como alternativa, o método `bytes` retorna cada byte bruto, o que pode ser
apropriado para seu domínio:

```rust
for b in "Зд".bytes() {
    println!("{b}");
}
```

Esse código imprimirá os 4 bytes que compõem essa string:

```text
208
151
208
180
```

Mas lembre-se de que valores escalares Unicode válidos podem ser compostos de
mais de 1 byte.

Obter agrupamentos de grafemas de strings, como no caso da escrita devanágari, é
complexo, por isso a biblioteca padrão não oferece essa funcionalidade. Há
crates disponíveis no [crates.io](https://crates.io/)<!-- ignore --> se essa for
a funcionalidade de que você precisa.

<!-- Old headings. Do not remove or links may break. -->

<a id="strings-are-not-so-simple"></a>

### Como lidar com as complexidades das strings

Em resumo, strings são complicadas. Diferentes linguagens de programação fazem
escolhas diferentes sobre como apresentar essa complexidade ao programador. Rust
optou por tornar o tratamento correto dos dados de `String` o comportamento
padrão de todos os programas Rust, o que significa que os programadores precisam
pensar com mais cuidado no tratamento dos dados em UTF-8 desde o início. Essa
escolha expõe mais da complexidade das strings do que fica aparente em outras
linguagens de programação, mas evita que você tenha que lidar com erros
envolvendo caracteres fora do conjunto ASCII mais adiante no ciclo de
desenvolvimento.

A boa notícia é que a biblioteca padrão oferece muitos recursos construídos a
partir dos tipos `String` e `&str` para ajudar a lidar corretamente com essas
situações complexas. Não deixe de consultar a documentação de métodos úteis como
`contains`, para pesquisar em uma string, e `replace`, para substituir partes de
uma string por outra string.

Vamos passar a algo um pouco menos complexo, os hash maps!
