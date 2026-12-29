## Sintaxe de padrões

Nesta seção, reunimos toda a sintaxe válida em padrões e discutimos por que e
quando você pode querer usar cada uma de suas formas.

### Correspondência com literais

Como vimos no Capítulo 6, você pode verificar a correspondência de padrões
diretamente com literais. O código a seguir apresenta alguns exemplos:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-01-literals/src/main.rs:here}}
```

Esse código imprime `one` porque o valor em `x` é `1`. Essa sintaxe é útil
quando você quer que seu código execute uma ação se receber um determinado valor
concreto.

### Correspondência com variáveis nomeadas

Variáveis nomeadas são padrões irrefutáveis que correspondem a qualquer valor, e
já as usamos muitas vezes neste livro. No entanto, há uma complicação quando
você usa variáveis nomeadas em expressões `match`, `if let` ou `while let`. Como
cada um desses tipos de expressão inicia um novo escopo, as variáveis declaradas
como parte de um padrão dentro dessas expressões sombrearão as de mesmo nome
fora das construções, como acontece com todas as variáveis. Na Listagem 19-11,
declaramos uma variável chamada `x` com o valor `Some(5)` e uma variável `y` com
o valor `10`. Depois, criamos uma expressão `match` sobre o valor `x`. Examine
os padrões nos braços de correspondência e o `println!` no fim e tente descobrir
o que o código imprimirá antes de executá-lo ou continuar a leitura.

<Listing number="19-11" file-name="src/main.rs" caption="Uma expressão `match` com um braço que introduz uma nova variável que sombreia uma variável `y` existente">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-11/src/main.rs:here}}
```

</Listing>

Vamos examinar o que acontece quando a expressão `match` é executada. O padrão
no primeiro braço de correspondência não corresponde ao valor definido para `x`,
portanto o código prossegue.

O padrão no segundo braço de correspondência introduz uma nova variável chamada
`y` que corresponderá a qualquer valor dentro de um valor `Some`. Como estamos
em um novo escopo dentro da expressão `match`, essa é uma nova variável `y`, e
não o `y` que declaramos no início com o valor `10`. Esse novo vínculo de `y`
corresponderá a qualquer valor dentro de um `Some`, que é o que temos em `x`.
Portanto, esse novo `y` se vincula ao valor interno do `Some` em `x`. Esse valor
é `5`, de modo que a expressão desse braço é executada e imprime
`Matched, y = 5`.

Se `x` fosse um valor `None` em vez de `Some(5)`, os padrões nos dois primeiros
braços não teriam correspondido, de modo que o valor teria correspondido ao
sublinhado. Não introduzimos a variável `x` no padrão do braço com o sublinhado,
portanto o `x` na expressão ainda é o `x` externo que não foi sombreado. Nesse
caso hipotético, o `match` imprimiria `Default case,
x = None`.

Quando a expressão `match` termina, seu escopo chega ao fim, assim como o escopo
do `y` interno. O último `println!` produz `at the end: x = Some(5), y = 10`.

Para criar uma expressão `match` que compare os valores de `x` e `y` externos,
em vez de introduzir uma nova variável que sombreie a variável `y` existente,
precisaríamos usar uma condicional de guarda de correspondência. Falaremos sobre
guardas de correspondência mais adiante, na seção [“Adição de condicionais com
guardas de
correspondência”](#adding-conditionals-with-match-guards)<!-- ignore -->.

<!-- Old headings. Do not remove or links may break. -->
<a id="multiple-patterns"></a>

### Correspondência com vários padrões

Em expressões `match`, você pode verificar a correspondência com vários padrões
usando a sintaxe `|`, que é o operador _ou_ de padrões. Por exemplo, no código a
seguir, comparamos o valor de `x` com os braços de correspondência, dos quais o
primeiro tem uma opção _ou_, o que significa que, se o valor de `x` corresponder
a qualquer um dos valores nesse braço, o código desse braço será executado:


```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-02-multiple-patterns/src/main.rs:here}}
```

Esse código imprime `one or two`.

### Correspondência com intervalos de valores usando `..=`

A sintaxe `..=` nos permite verificar a correspondência com um intervalo
inclusivo de valores. No código a seguir, quando um padrão corresponder a
qualquer um dos valores dentro do intervalo especificado, o braço correspondente
será executado:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-03-ranges/src/main.rs:here}}
```

Se `x` for `1`, `2`, `3`, `4` ou `5`, o primeiro braço corresponderá. Para
verificar a correspondência com vários valores, essa sintaxe é mais conveniente
do que usar o operador `|` para expressar a mesma ideia. Se usássemos `|`,
teríamos de especificar `1 | 2 |
3 | 4 | 5`. Especificar um intervalo é muito mais curto, especialmente se
quisermos verificar a correspondência com, digamos, qualquer número entre 1 e
1.000!

O compilador verifica em tempo de compilação se o intervalo não está vazio e,
como os únicos tipos para os quais o Rust pode determinar se um intervalo está
vazio ou não são `char` e valores numéricos, os intervalos só são permitidos com
valores numéricos ou do tipo `char`.

Veja um exemplo que usa intervalos de valores `char`:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-04-ranges-of-char/src/main.rs:here}}
```

O Rust consegue determinar que `'c'` está dentro do intervalo do primeiro padrão
e imprime `early
ASCII letter`.

### Desestruturação para separar as partes de um valor

Também podemos usar padrões para desestruturar structs, enums e tuplas a fim de
usar diferentes partes desses valores. Vamos examinar cada valor.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-structs"></a>

#### Structs

A Listagem 19-12 mostra uma struct `Point` com dois campos, `x` e `y`, que
podemos separar usando um padrão com uma instrução `let`.

<Listing number="19-12" file-name="src/main.rs" caption="Desestruturação dos campos de uma struct em variáveis separadas">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-12/src/main.rs}}
```

</Listing>

Esse código cria as variáveis `a` e `b` que correspondem aos valores dos campos
`x` e `y` da struct `p`. Esse exemplo mostra que os nomes das variáveis no
padrão não precisam corresponder aos nomes dos campos da struct. No entanto, é
comum fazer os nomes das variáveis corresponderem aos nomes dos campos para
facilitar a lembrança de quais variáveis vieram de quais campos. Devido a esse
uso comum e ao fato de que escrever `let Point { x: x, y: y } = p;` envolve
muita duplicação, o Rust tem uma forma abreviada para padrões que correspondem a
campos de structs. Você só precisa listar os nomes dos campos da struct, e as
variáveis criadas a partir do padrão terão os mesmos nomes. A Listagem 19-13 se
comporta da mesma maneira que o código da Listagem 19-12, mas as variáveis
criadas no padrão de `let` são `x` e `y` em vez de `a` e `b`.

<Listing number="19-13" file-name="src/main.rs" caption="Desestruturação de campos de uma struct usando a forma abreviada para campos de structs">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-13/src/main.rs}}
```

</Listing>

Esse código cria as variáveis `x` e `y` que correspondem aos campos `x` e `y` da
variável `p`. O resultado é que as variáveis `x` e `y` contêm os valores da
struct `p`.

Também podemos desestruturar usando valores literais como parte do padrão da
struct em vez de criar variáveis para todos os campos. Isso nos permite testar
se alguns campos têm determinados valores enquanto criamos variáveis para
desestruturar os demais campos.

Na Listagem 19-14, temos uma expressão `match` que separa os valores de `Point`
em três casos, os pontos que ficam exatamente sobre o eixo `x` (o que é verdade
quando `y = 0`), os que ficam sobre o eixo `y` (`x = 0`) ou os que não ficam
sobre nenhum dos eixos.

<Listing number="19-14" file-name="src/main.rs" caption="Desestruturação e correspondência com valores literais em um único padrão">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-14/src/main.rs:here}}
```

</Listing>

O primeiro braço corresponderá a qualquer ponto que esteja sobre o eixo `x` ao
especificar que o campo `y` corresponde se seu valor corresponder ao literal
`0`. O padrão ainda cria uma variável `x` que podemos usar no código desse
braço.

Da mesma forma, o segundo braço corresponde a qualquer ponto sobre o eixo `y` ao
especificar que o campo `x` corresponde se seu valor for `0`, e cria uma
variável `y` para o valor do campo `y`. O terceiro braço não especifica nenhum
literal, portanto corresponde a qualquer outro `Point` e cria variáveis tanto
para o campo `x` quanto para o campo `y`.

Neste exemplo, o valor `p` corresponde ao segundo braço pelo fato de `x` conter
um `0`, portanto esse código imprimirá `On the y axis at 7`.

Lembre-se de que uma expressão `match` para de verificar os braços assim que
encontra o primeiro padrão correspondente, portanto, embora
`Point { x: 0, y: 0 }` esteja tanto no eixo `x` quanto no eixo `y`, esse código
só imprimiria `On the x axis at 0`.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-enums"></a>

#### Enums

Já desestruturamos enums neste livro (por exemplo, na Listagem 6-5 do Capítulo
6), mas ainda não discutimos explicitamente que o padrão para desestruturar um
enum corresponde à maneira como os dados armazenados dentro dele são definidos.
Como exemplo, na Listagem 19-15, usamos o enum `Message` da Listagem 6-2 e
escrevemos um `match` com padrões que desestruturarão cada valor interno.

<Listing number="19-15" file-name="src/main.rs" caption="Desestruturação de variantes de enum que contêm diferentes tipos de valores">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-15/src/main.rs}}
```

</Listing>

Esse código imprimirá `Change color to red 0, green 160, and blue 255`.
Experimente mudar o valor de `msg` para ver o código dos outros braços ser
executado.

Para variantes de enum sem dados, como `Message::Quit`, não podemos
desestruturar mais o valor. Só podemos verificar a correspondência com o valor
literal `Message::Quit`, e não há variáveis nesse padrão.

Para variantes de enum semelhantes a structs, como `Message::Move`, podemos usar
um padrão semelhante ao que especificamos para verificar a correspondência com
structs. Após o nome da variante, colocamos chaves e então listamos os campos
com variáveis para separar as partes a serem usadas no código desse braço. Aqui
usamos a forma abreviada, como fizemos na Listagem 19-13.

Para variantes de enum semelhantes a tuplas, como `Message::Write`, que contém
uma tupla com um elemento, e `Message::ChangeColor`, que contém uma tupla com
três elementos, o padrão é semelhante ao que especificamos para verificar a
correspondência com tuplas. O número de variáveis no padrão deve corresponder ao
número de elementos na variante cuja correspondência estamos verificando.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-nested-structs-and-enums"></a>

#### Structs e enums aninhados

Até agora, todos os nossos exemplos verificaram a correspondência de structs ou
enums com apenas um nível de profundidade, mas a correspondência também funciona
com itens aninhados! Por exemplo, podemos refatorar o código da Listagem 19-15
para dar suporte a cores RGB e HSV na mensagem `ChangeColor`, como mostra a
Listagem 19-16.

<Listing number="19-16" caption="Correspondência com enums aninhados">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-16/src/main.rs}}
```

</Listing>

O padrão do primeiro braço na expressão `match` corresponde a uma variante de
enum `Message::ChangeColor` que contém uma variante `Color::Rgb` e, em seguida,
o padrão se vincula aos três valores `i32` internos. O padrão do segundo braço
também corresponde a uma variante de enum `Message::ChangeColor`, mas o enum
interno corresponde a `Color::Hsv` desta vez. Podemos especificar essas
condições complexas em uma única expressão `match`, mesmo com dois enums
envolvidos.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-structs-and-tuples"></a>

#### Structs e tuplas

Podemos combinar e aninhar padrões de desestruturação de maneiras ainda mais
complexas. O exemplo a seguir mostra uma desestruturação complicada em que
aninhamos structs e tuplas dentro de uma tupla e extraímos todos os valores
primitivos por desestruturação:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-05-destructuring-structs-and-tuples/src/main.rs:here}}
```

Esse código nos permite decompor tipos complexos em suas partes constituintes
para podermos usar separadamente os valores que nos interessam.

A desestruturação com padrões é uma maneira conveniente de usar partes de
valores, como o valor de cada campo de uma struct, separadamente umas das
outras.

### Ignoring Values in a Pattern

Você viu que às vezes é útil ignorar valores em um padrão, como no último braço
de um `match`, para obter um padrão abrangente que, na prática, não faz nada,
mas contempla todos os valores possíveis restantes. Há algumas maneiras de
ignorar valores inteiros ou partes de valores em um padrão, usando o padrão `_`
(que você já viu), usando o padrão `_` dentro de outro padrão, usando um nome
que começa com um sublinhado ou usando `..` para ignorar as partes restantes de
um valor. Vamos explorar como e por que usar cada um desses padrões.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-an-entire-value-with-_"></a>

#### Um valor inteiro com `_`

Usamos o sublinhado como um padrão curinga que corresponde a qualquer valor, mas
não se vincula ao valor. Isso é especialmente útil como último braço em uma
expressão `match`, mas também podemos usá-lo em qualquer padrão, inclusive em
parâmetros de funções, como mostra a Listagem 19-17.

<Listing number="19-17" file-name="src/main.rs" caption="Uso de `_` em uma assinatura de função">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-17/src/main.rs}}
```

</Listing>

Esse código ignorará completamente o valor `3` passado como primeiro argumento e
imprimirá `This code only uses the y parameter: 4`.

Na maioria dos casos, quando você não precisa mais de determinado parâmetro de
função, altera a assinatura para que ela não inclua o parâmetro não utilizado.
Ignorar um parâmetro de função pode ser especialmente útil quando, por exemplo,
você está implementando uma trait e precisa de uma determinada assinatura de
tipo, mas o corpo da função em sua implementação não precisa de um dos
parâmetros. Assim, você evita receber um aviso do compilador sobre parâmetros de
função não utilizados, como receberia se usasse um nome em vez disso.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-parts-of-a-value-with-a-nested-_"></a>

#### Partes de um valor com um `_` aninhado

Também podemos usar `_` dentro de outro padrão para ignorar apenas parte de um
valor, por exemplo, quando queremos testar apenas parte de um valor, mas não
temos uso para as outras partes no código correspondente que queremos executar.
A Listagem 19-18 mostra o código responsável por gerenciar o valor de uma
configuração. Os requisitos de negócio são que o usuário não deve poder
sobrescrever uma personalização existente de uma configuração, mas pode remover
o valor da configuração e atribuir um valor a ela se estiver atualmente sem
valor definido.

<Listing number="19-18" caption="Uso de um sublinhado dentro de padrões que correspondem a variantes `Some` quando não precisamos usar o valor dentro de `Some`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-18/src/main.rs:here}}
```

</Listing>

Esse código imprimirá `Can't overwrite an existing customized value` e depois
`setting is Some(5)`. No primeiro braço de correspondência, não precisamos
verificar a correspondência dos valores dentro de nenhuma das variantes `Some`
nem usá-los, mas precisamos testar o caso em que tanto `setting_value` quanto
`new_setting_value` são a variante `Some`. Nesse caso, imprimimos o motivo para
não alterar `setting_value`, e o valor não é alterado.

Em todos os outros casos (se `setting_value` ou `new_setting_value` for `None`)
expressos pelo padrão `_` no segundo braço, queremos permitir que
`new_setting_value` se torne `setting_value`.

Também podemos usar sublinhados em vários lugares dentro de um mesmo padrão para
ignorar valores específicos. A Listagem 19-19 mostra um exemplo em que ignoramos
o segundo e o quarto valores em uma tupla de cinco itens.

<Listing number="19-19" caption="Como ignorar várias partes de uma tupla">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-19/src/main.rs:here}}
```

</Listing>

Esse código imprimirá `Some numbers: 2, 8, 32`, e os valores `4` e `16` serão
ignorados.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-an-unused-variable-by-starting-its-name-with-_"></a>

#### Uma variável não utilizada cujo nome começa com `_`

Se você criar uma variável, mas não a usar em lugar algum, o Rust geralmente
emitirá um aviso porque uma variável não utilizada pode ser um bug. No entanto,
às vezes é útil poder criar uma variável que você ainda não usará, como quando
está criando um protótipo ou apenas começando um projeto. Nessa situação, você
pode dizer ao Rust para não avisar sobre a variável não utilizada começando o
nome da variável com um sublinhado. Na Listagem 19-20, criamos duas variáveis
não utilizadas, mas, ao compilar esse código, devemos receber um aviso sobre
apenas uma delas.

<Listing number="19-20" file-name="src/main.rs" caption="Início do nome de uma variável com um sublinhado para evitar avisos de variável não utilizada">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-20/src/main.rs}}
```

</Listing>

Aqui, recebemos um aviso por não usarmos a variável `y`, mas não recebemos um
aviso por não usarmos `_x`.

Observe que há uma diferença sutil entre usar apenas `_` e usar um nome que
começa com um sublinhado. A sintaxe `_x` ainda vincula o valor à variável,
enquanto `_` não cria vínculo algum. Para mostrar um caso em que essa distinção
importa, a Listagem 19-21 nos dará um erro.

<Listing number="19-21" caption="Uma variável não utilizada que começa com um sublinhado ainda vincula o valor, o que pode fazer com que ela assuma o ownership do valor.">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-21/src/main.rs:here}}
```

</Listing>

Receberemos um erro porque o valor de `s` ainda será movido para `_s`, o que nos
impede de usar `s` novamente. No entanto, usar o sublinhado sozinho nunca cria
um vínculo com o valor. A Listagem 19-22 compilará sem erros porque `s` não é
movido para `_`.

<Listing number="19-22" caption="Usar um sublinhado não vincula o valor.">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-22/src/main.rs:here}}
```

</Listing>

Esse código funciona perfeitamente porque nunca vinculamos `s` a nada, portanto
ele não é movido.

<a id="ignoring-remaining-parts-of-a-value-with-"></a>

#### Partes restantes de um valor com `..`

Com valores que têm muitas partes, podemos usar a sintaxe `..` para usar partes
específicas e ignorar o restante, evitando a necessidade de listar sublinhados
para cada valor ignorado. O padrão `..` ignora todas as partes de um valor cuja
correspondência não verificamos explicitamente no restante do padrão. Na
Listagem 19-23, temos uma struct `Point` que contém uma coordenada no espaço
tridimensional. Na expressão `match`, queremos operar apenas sobre a coordenada
`x` e ignorar os valores nos campos `y` e `z`.

<Listing number="19-23" caption="Como ignorar todos os campos de um `Point`, exceto `x`, usando `..`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-23/src/main.rs:here}}
```

</Listing>

Listamos o valor de `x` e depois apenas incluímos o padrão `..`. Isso é mais
rápido do que ter de listar `y: _` e `z: _`, especialmente quando trabalhamos
com structs que têm muitos campos em situações em que só um ou dois campos são
relevantes.

A sintaxe `..` se expandirá para abranger quantos valores forem necessários. A
Listagem 19-24 mostra como usar `..` com uma tupla.

<Listing number="19-24" file-name="src/main.rs" caption="Correspondência apenas com o primeiro e o último valores de uma tupla, ignorando todos os demais">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-24/src/main.rs}}
```

</Listing>

Nesse código, o primeiro e o último valores correspondem a `first` e `last`. O
`..` corresponderá a tudo que estiver no meio e ignorará esses valores.

No entanto, o uso de `..` deve ser inequívoco. Se não estiver claro quais
valores se pretende comparar e quais devem ser ignorados, o Rust nos dará um
erro. A Listagem 19-25 mostra um exemplo de uso ambíguo de `..`, portanto não
compilará.

<Listing number="19-25" file-name="src/main.rs" caption="Uma tentativa de usar `..` de maneira ambígua">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-25/src/main.rs}}
```

</Listing>

Quando compilamos este exemplo, obtemos este erro:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-25/output.txt}}
```

É impossível para o Rust determinar quantos valores da tupla ignorar antes de
fazer a correspondência de um valor com `second` e depois quantos outros valores
ignorar a partir daí. Esse código poderia significar que queremos ignorar `2`,
vincular `second` a `4` e depois ignorar `8`, `16` e `32`, ou que queremos
ignorar `2` e `4`, vincular `second` a `8` e depois ignorar `16` e `32`, e assim
por diante. O nome de variável `second` não significa nada de especial para o
Rust, portanto obtemos um erro do compilador porque usar `..` em dois lugares
dessa forma é ambíguo.

<!-- Old headings. Do not remove or links may break. -->

<a id="extra-conditionals-with-match-guards"></a>

### Adding Conditionals with Match Guards

Uma _guarda de correspondência_ é uma condição `if` adicional, especificada
depois do padrão em um braço de `match`, que também precisa ser satisfeita para
que esse braço seja escolhido. Guardas de correspondência são úteis para
expressar ideias mais complexas do que um padrão sozinho permite. Observe,
porém, que elas só estão disponíveis em expressões `match`, e não em expressões
`if let` ou `while let`.

A condição pode usar variáveis criadas no padrão. A Listagem 19-26 mostra um
`match` em que o primeiro braço tem o padrão `Some(x)` e também a guarda de
correspondência `if x % 2 == 0` (que será `true` se o número for par).

<Listing number="19-26" caption="Adição de uma guarda de correspondência a um padrão">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-26/src/main.rs:here}}
```

</Listing>

Este exemplo imprimirá `The number 4 is even`. Quando `num` é comparado com o
padrão no primeiro braço, há correspondência porque `Some(4)` corresponde a
`Some(x)`. Em seguida, a guarda de correspondência verifica se o resto da
divisão de `x` por 2 é igual a 0 e, como é, o primeiro braço é selecionado.

Se `num` fosse `Some(5)`, a guarda de correspondência no primeiro braço seria
`false` porque o resto da divisão de 5 por 2 é 1, que não é igual a 0. O Rust
então passaria para o segundo braço, que corresponderia porque o segundo braço
não tem guarda de correspondência e, portanto, corresponde a qualquer variante
`Some`.

Não há como expressar a condição `if x % 2 == 0` dentro de um padrão, portanto a
guarda de correspondência nos dá a capacidade de expressar essa lógica. A
desvantagem dessa expressividade adicional é que o compilador não tenta
verificar a exaustividade quando há expressões de guarda de correspondência
envolvidas.

Ao discutirmos a Listagem 19-11, mencionamos que poderíamos usar guardas de
correspondência para resolver nosso problema de sombreamento em padrões.
Lembre-se de que criamos uma nova variável dentro do padrão na expressão `match`
em vez de usar a variável fora do `match`. Essa nova variável significava que
não podíamos testar a correspondência com o valor da variável externa. A
Listagem 19-27 mostra como podemos usar uma guarda de correspondência para
corrigir esse problema.

<Listing number="19-27" file-name="src/main.rs" caption="Uso de uma guarda de correspondência para testar a igualdade com uma variável externa">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-27/src/main.rs}}
```

</Listing>

Esse código agora imprimirá `Default case, x = Some(5)`. O padrão no segundo
braço de correspondência não introduz uma nova variável `y` que sombrearia o `y`
externo, o que significa que podemos usar o `y` externo na guarda de
correspondência. Em vez de especificarmos o padrão como `Some(y)`, o que teria
sombreado o `y` externo, especificamos `Some(n)`. Isso cria uma nova variável
`n` que não sombreia nada porque não há nenhuma variável `n` fora do `match`.

A guarda de correspondência `if n == y` não é um padrão e, portanto, não
introduz novas variáveis. Esse `y` _é_ o `y` externo em vez de um novo `y` que o
sombreia, e podemos procurar um valor igual ao do `y` externo comparando `n` com
`y`.

Você também pode usar o operador _ou_ `|` em uma guarda de correspondência para
especificar vários padrões. A condição da guarda de correspondência se aplicará
a todos os padrões. A Listagem 19-28 mostra a precedência ao combinar um padrão
que usa `|` com uma guarda de correspondência. A parte importante deste exemplo
é que a guarda de correspondência `if y` se aplica a `4`, `5` _e_ `6`, embora
possa parecer que `if y` só se aplica a `6`.

<Listing number="19-28" caption="Combinação de vários padrões com uma guarda de correspondência">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-28/src/main.rs:here}}
```

</Listing>

A condição de correspondência estabelece que o braço só corresponde se o valor
de `x` for igual a `4`, `5` ou `6` _e_ se `y` for `true`. Quando esse código é
executado, o padrão do primeiro braço corresponde porque `x` é `4`, mas a guarda
de correspondência `if y` é `false`, portanto o primeiro braço não é escolhido.
O código passa para o segundo braço, que de fato corresponde, e esse programa
imprime `no`. O motivo é que a condição `if` se aplica a todo o padrão
`4 | 5 | 6`, e não apenas ao último valor `6`. Em outras palavras, a precedência
de uma guarda de correspondência em relação a um padrão se comporta assim:

```text
(4 | 5 | 6) if y => ...
```

em vez de assim:

```text
4 | 5 | (6 if y) => ...
```

Depois de executar o código, o comportamento da precedência fica evidente. Se a
guarda de correspondência fosse aplicada apenas ao último valor da lista de
valores especificados usando o operador `|`, o braço teria correspondido e o
programa teria impresso `yes`.

<!-- Old headings. Do not remove or links may break. -->

<a id="-bindings"></a>

### Uso de vinculações com `@`

O operador _arroba_ `@` nos permite criar uma variável que contém um valor ao
mesmo tempo que testamos a correspondência desse valor com um padrão. Na
Listagem 19-29, queremos testar se, em `Message::Hello`, o campo `id` está
dentro do intervalo `3..=7`. Também queremos vincular o valor à variável `id`
para podermos usá-lo no código associado ao braço.

<Listing number="19-29" caption="Uso de `@` para criar um vínculo com um valor em um padrão e ao mesmo tempo testá-lo">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-29/src/main.rs:here}}
```

</Listing>

Este exemplo imprimirá `Found an id in range: 5`. Ao especificar `id @` antes do
intervalo `3..=7`, capturamos em uma variável chamada `id` qualquer valor que
corresponda ao intervalo ao mesmo tempo que testamos se o valor corresponde ao
padrão de intervalo.

No segundo braço, em que só temos um intervalo especificado no padrão, o código
associado ao braço não tem uma variável que contenha o valor real do campo `id`.
O valor do campo `id` poderia ser 10, 11 ou 12, mas o código que acompanha esse
padrão não sabe qual deles é. O código do padrão não consegue usar o valor do
campo `id` porque não salvamos o valor de `id` em uma variável.

No último braço, em que especificamos uma variável sem um intervalo, temos de
fato o valor disponível para uso no código do braço em uma variável chamada
`id`. O motivo é que usamos a sintaxe abreviada para campos de structs. Mas não
aplicamos nenhum teste ao valor no campo `id` nesse braço, como fizemos nos dois
primeiros braços. Qualquer valor corresponderia a esse padrão.

Usar `@` nos permite testar um valor e salvá-lo em uma variável dentro de um
único padrão.

## Resumo

Os padrões do Rust são muito úteis para distinguir entre diferentes tipos de
dados. Quando usados em expressões `match`, o Rust garante que seus padrões
cubram todos os valores possíveis, ou seu programa não compilará. Os padrões em
instruções `let` e parâmetros de funções tornam essas construções mais úteis,
permitindo desestruturar valores em partes menores e atribuir essas partes a
variáveis. Podemos criar padrões simples ou complexos para atender às nossas
necessidades.

A seguir, no penúltimo capítulo do livro, examinaremos alguns aspectos avançados
de vários recursos do Rust.
