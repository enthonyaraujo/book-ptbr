## Macros

Usamos macros como `println!` ao longo deste livro, mas ainda não exploramos a
fundo o que é uma macro e como ela funciona. O termo _macro_ se refere a uma
família de recursos do Rust, as macros declarativas com `macro_rules!` e três
tipos de macros procedurais:

- Macros `#[derive]` personalizadas que especificam o código adicionado com o
  atributo `derive` usado em structs e enums
- Macros semelhantes a atributos que definem atributos personalizados
  utilizáveis em qualquer item
- Macros semelhantes a funções que se parecem com chamadas de função, mas operam
  sobre os tokens especificados como argumento

Falaremos sobre cada uma delas por vez, mas primeiro vamos ver por que
precisamos de macros se já temos funções.

### A diferença entre macros e funções

Fundamentalmente, as macros são uma maneira de escrever código que escreve outro
código, o que é conhecido como _metaprogramação_. No Apêndice C, discutimos o
atributo `derive`, que gera uma implementação de várias traits para você. Também
usamos as macros `println!` e `vec!` ao longo do livro. Todas essas macros se
_expandem_ para produzir mais código do que você escreveu manualmente.

A metaprogramação é útil para reduzir a quantidade de código que você precisa
escrever e manter, o que também é um dos papéis das funções. No entanto, as
macros têm alguns poderes adicionais que as funções não têm.

A assinatura de uma função deve declarar o número e o tipo dos parâmetros que a
função tem. As macros, por outro lado, podem receber um número variável de
parâmetros. Podemos chamar `println!("hello")` com um argumento ou
`println!("hello {}", name)` com dois argumentos. Além disso, as macros são
expandidas antes que o compilador interprete o significado do código, portanto
uma macro pode, por exemplo, implementar uma trait em um determinado tipo. Uma
função não pode, pois é chamada em tempo de execução e uma trait precisa ser
implementada em tempo de compilação.

A desvantagem de implementar uma macro em vez de uma função é que as definições
de macros são mais complexas do que as definições de funções porque você está
escrevendo código Rust que escreve código Rust. Devido a essa indireção, em
geral as definições de macros são mais difíceis de ler, entender e manter do que
as definições de funções.

Outra diferença importante entre macros e funções é que você precisa definir as
macros ou trazê-las para o escopo _antes_ de chamá-las em um arquivo, ao
contrário das funções, que pode definir em qualquer lugar e chamar em qualquer
lugar.

<!-- Old headings. Do not remove or links may break. -->

<a id="declarative-macros-with-macro_rules-for-general-metaprogramming"></a>

### Macros declarativas para metaprogramação de uso geral

A forma de macro mais usada em Rust é a _macro declarativa_. Às vezes, essas
macros também são chamadas de “macros por exemplo”, “macros `macro_rules!`” ou
simplesmente “macros”. Em essência, as macros declarativas permitem escrever
algo semelhante a uma expressão `match` do Rust. Como discutimos no Capítulo 6,
as expressões `match` são estruturas de controle que recebem uma expressão,
comparam o valor resultante da expressão com padrões e depois executam o código
associado ao padrão correspondente. As macros também comparam um valor com
padrões associados a determinado código. Nessa situação, o valor é o
código-fonte Rust literal passado à macro, os padrões são comparados com a
estrutura desse código-fonte e o código associado a cada padrão, quando há
correspondência, substitui o código passado à macro. Tudo isso acontece durante
a compilação.

Para definir uma macro, você usa a construção `macro_rules!`. Vamos explorar
como usar `macro_rules!` examinando como a macro `vec!` é definida. O Capítulo 8
abordou como podemos usar a macro `vec!` para criar um novo vetor com
determinados valores. Por exemplo, a macro a seguir cria um novo vetor que
contém três inteiros:

```rust
let v: Vec<u32> = vec![1, 2, 3];
```

Também poderíamos usar a macro `vec!` para criar um vetor de dois inteiros ou um
vetor de cinco slices de string. Não conseguiríamos usar uma função para fazer o
mesmo porque não saberíamos de antemão o número ou o tipo dos valores.

A Listagem 20-35 mostra uma definição ligeiramente simplificada da macro `vec!`.

<Listing number="20-35" file-name="src/lib.rs" caption="Uma versão simplificada da definição da macro `vec!`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-35/src/lib.rs}}
```

</Listing>

> Note: A definição real da macro `vec!` na biblioteca padrão inclui código para
> alocar antecipadamente a quantidade correta de memória. Esse código é
> uma otimização que não incluímos aqui para tornar o exemplo mais
> simples.

A anotação `#[macro_export]` indica que essa macro deve ser disponibilizada
sempre que o crate em que a macro é definida for trazido para o escopo. Sem essa
anotação, a macro não pode ser trazida para o escopo.

Em seguida, iniciamos a definição da macro com `macro_rules!` e o nome da macro
que estamos definindo _sem_ o ponto de exclamação. O nome, neste caso `vec`, é
seguido de chaves que delimitam o corpo da definição da macro.

A estrutura no corpo de `vec!` é semelhante à estrutura de uma expressão
`match`. Aqui temos um braço com o padrão `( $( $x:expr ),* )`, seguido de `=>`
e do bloco de código associado a esse padrão. Se o padrão corresponder, o bloco
de código associado será emitido. Como esse é o único padrão nessa macro, há
apenas uma maneira válida de haver correspondência. Qualquer outro padrão
resultará em um erro. Macros mais complexas terão mais de um braço.

A sintaxe de padrões válida em definições de macros é diferente da sintaxe de
padrões abordada no Capítulo 19 porque os padrões de macros são comparados com a
estrutura do código Rust em vez de com valores. Vamos examinar o significado das
partes do padrão na Listagem 20-29. Para conhecer a sintaxe completa dos padrões
de macros, consulte a [Rust Reference][ref].

Primeiro, usamos um par de parênteses para envolver o padrão inteiro. Usamos um
cifrão (`$`) para declarar uma variável no sistema de macros que conterá o
código Rust correspondente ao padrão. O cifrão deixa claro que essa é uma
variável de macro em vez de uma variável Rust normal. Em seguida, vem um par de
parênteses que captura os valores que correspondem ao padrão dentro dos
parênteses para uso no código de substituição. Dentro de `$()` está `$x:expr`,
que corresponde a qualquer expressão Rust e dá à expressão o nome `$x`.

A vírgula depois de `$()` indica que deve aparecer um caractere de vírgula
literal como separador entre as ocorrências do código que corresponde ao código
em `$()`. O `*` especifica que o padrão corresponde a zero ou mais ocorrências
do que quer que preceda o `*`.

Quando chamamos essa macro com `vec![1, 2, 3];`, o padrão `$x` corresponde três
vezes às três expressões `1`, `2` e `3`.

Agora vamos examinar o padrão no corpo do código associado a esse braço. O
trecho `temp_vec.push()` dentro de `$()*` é gerado para cada parte que
corresponde a `$()` no padrão, zero ou mais vezes dependendo de quantas vezes o
padrão corresponder. O `$x` é substituído por cada expressão correspondente.
Quando chamamos essa macro com `vec![1, 2, 3];`, o código gerado que substituirá
essa chamada de macro será o seguinte:

```rust,ignore
{
    let mut temp_vec = Vec::new();
    temp_vec.push(1);
    temp_vec.push(2);
    temp_vec.push(3);
    temp_vec
}
```

Definimos uma macro que pode receber qualquer número de argumentos de qualquer
tipo e pode gerar código para criar um vetor contendo os elementos
especificados.

Para saber mais sobre como escrever macros, consulte a documentação on-line ou
outros recursos, como [“The Little Book of Rust Macros”][tlborm], iniciado por
Daniel Keep e continuado por Lukas Wirth.

### Macros procedurais para gerar código a partir de atributos

A segunda forma de macro é a macro procedural, que se comporta mais como uma
função (e é um tipo de procedimento). As _macros procedurais_ recebem código
como entrada, operam sobre esse código e produzem código como saída em vez de
verificar a correspondência com padrões e substituir o código por outro código
como fazem as macros declarativas. Os três tipos de macros procedurais são as de
`derive` personalizado, as semelhantes a atributos e as semelhantes a funções, e
todas funcionam de maneira semelhante.

Ao criar macros procedurais, as definições devem ficar em um crate próprio com
um tipo especial de crate. Isso se deve a razões técnicas complexas que
esperamos eliminar no futuro. Na Listagem 20-36, mostramos como definir uma
macro procedural, em que `some_attribute` é um marcador de posição para o uso de
uma variedade específica de macro.

<Listing number="20-36" file-name="src/lib.rs" caption="Um exemplo de definição de uma macro procedural">

```rust,ignore
use proc_macro::TokenStream;

#[some_attribute]
pub fn some_name(input: TokenStream) -> TokenStream {
}
```

</Listing>

A função que define uma macro procedural recebe um `TokenStream` como entrada e
produz um `TokenStream` como saída. O tipo `TokenStream` é definido pelo crate
`proc_macro`, incluído no Rust, e representa uma sequência de tokens. Esse é o
núcleo da macro. O código-fonte sobre o qual a macro opera compõe o
`TokenStream` de entrada, e o código que a macro produz é o `TokenStream` de
saída. A função também tem um atributo associado que especifica qual tipo de
macro procedural estamos criando. Podemos ter vários tipos de macros procedurais
no mesmo crate.

Vamos examinar os diferentes tipos de macros procedurais. Começaremos com uma
macro `derive` personalizada e depois explicaremos as pequenas diferenças que
distinguem as outras formas.

<!-- Old headings. Do not remove or links may break. -->

<a id="how-to-write-a-custom-derive-macro"></a>

### Custom `derive` Macros

Vamos criar um crate chamado `hello_macro` que define uma trait chamada
`HelloMacro` com uma função associada chamada `hello_macro`. Em vez de fazer
nossos usuários implementarem a trait `HelloMacro` para cada um de seus tipos,
forneceremos uma macro procedural para que os usuários possam anotar seu tipo
com `#[derive(HelloMacro)]` para obter uma implementação padrão da função
`hello_macro`. A implementação padrão imprimirá `Hello, Macro! My name is
TypeName!`, em que `TypeName` é o nome do tipo no qual essa trait foi definida.
Em outras palavras, escreveremos um crate que permita a outro programador
escrever código como o da Listagem 20-37 usando nosso crate.

<Listing number="20-37" file-name="src/main.rs" caption="O código que um usuário de nosso crate poderá escrever ao usar nossa macro procedural">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-37/src/main.rs}}
```

</Listing>

Esse código imprimirá `Hello, Macro! My name is Pancakes!` quando terminarmos. O
primeiro passo é criar um novo crate de biblioteca, assim:

```console
$ cargo new hello_macro --lib
```

Em seguida, na Listagem 20-38, definiremos a trait `HelloMacro` e sua função
associada.

<Listing file-name="src/lib.rs" number="20-38" caption="Uma trait simples que usaremos com a macro `derive`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-38/hello_macro/src/lib.rs}}
```

</Listing>

Temos uma trait e sua função. Neste ponto, o usuário de nosso crate poderia
implementar a trait para obter a funcionalidade desejada, como na Listagem
20-39.

<Listing number="20-39" file-name="src/main.rs" caption="Como ficaria se os usuários escrevessem uma implementação manual da trait `HelloMacro`">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-39/pancakes/src/main.rs}}
```

</Listing>

No entanto, eles precisariam escrever o bloco de implementação para cada tipo
que quisessem usar com `hello_macro`, e queremos poupá-los desse trabalho.

Além disso, ainda não podemos fornecer a função `hello_macro` com uma
implementação padrão que imprima o nome do tipo no qual a trait é implementada.
O Rust não tem recursos de reflexão, portanto não pode consultar o nome do tipo
em tempo de execução. Precisamos de uma macro para gerar código em tempo de
compilação.

O próximo passo é definir a macro procedural. No momento da redação deste texto,
as macros procedurais precisam estar em um crate próprio. No futuro, essa
restrição talvez seja removida. A convenção para estruturar crates e crates de
macros é a seguinte. Para um crate chamado `foo`, o crate da macro procedural
`derive` personalizada se chama `foo_derive`. Vamos iniciar um novo crate
chamado `hello_macro_derive` dentro de nosso projeto `hello_macro`:

```console
$ cargo new hello_macro_derive --lib
```

Nossos dois crates estão intimamente relacionados, por isso criamos o crate da
macro procedural dentro do diretório do nosso crate `hello_macro`. Se alterarmos
a definição da trait em `hello_macro`, teremos de alterar também a implementação
da macro procedural em `hello_macro_derive`. Os dois crates precisarão ser
publicados separadamente, e os programadores que usarem esses crates precisarão
adicionar ambos como dependências e trazer ambos para o escopo. Como
alternativa, poderíamos fazer o crate `hello_macro` usar `hello_macro_derive`
como dependência e reexportar o código da macro procedural. No entanto, a
maneira como estruturamos o projeto possibilita que os programadores usem
`hello_macro` mesmo que não queiram a funcionalidade de `derive`.

Precisamos declarar o crate `hello_macro_derive` como um crate de macro
procedural. Também precisaremos de funcionalidades dos crates `syn` e `quote`,
como você verá em instantes, portanto precisamos adicioná-los como dependências.
Adicione o seguinte ao arquivo _Cargo.toml_ de `hello_macro_derive`:

<Listing file-name="hello_macro_derive/Cargo.toml">

```toml
{{#include ../listings/ch20-advanced-features/listing-20-40/hello_macro/hello_macro_derive/Cargo.toml:6:12}}
```

</Listing>

Para começar a definir a macro procedural, coloque o código da Listagem 20-40 em
seu arquivo _src/lib.rs_ do crate `hello_macro_derive`. Observe que esse código
não compilará até adicionarmos uma definição para a função `impl_hello_macro`.

<Listing number="20-40" file-name="hello_macro_derive/src/lib.rs" caption="Código de que a maioria dos crates de macros procedurais precisará para processar código Rust">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-40/hello_macro/hello_macro_derive/src/lib.rs}}
```

</Listing>

Observe que dividimos o código entre a função `hello_macro_derive`, responsável
por analisar o `TokenStream`, e a função `impl_hello_macro`, responsável por
transformar a árvore sintática. Isso torna mais conveniente escrever uma macro
procedural. O código na função externa (`hello_macro_derive` neste caso) será o
mesmo em quase todos os crates de macros procedurais que você vir ou criar. O
código que você especificar no corpo da função interna (`impl_hello_macro` neste
caso) será diferente dependendo da finalidade de sua macro procedural.

Introduzimos três novos crates, `proc_macro`, [`syn`][syn]<!-- ignore --> e
[`quote`][quote]<!-- ignore -->. O crate `proc_macro` vem com o Rust, portanto
não precisamos adicioná-lo às dependências em _Cargo.toml_. O crate `proc_macro`
é a API do compilador que nos permite ler e manipular código Rust a partir de
nosso código.

O crate `syn` analisa o código Rust de uma string e o converte em uma estrutura
de dados sobre a qual podemos realizar operações. O crate `quote` transforma
estruturas de dados de `syn` de volta em código Rust. Esses crates tornam muito
mais simples analisar qualquer tipo de código Rust com que queiramos lidar.
Escrever um analisador sintático completo para código Rust não é uma tarefa
simples.

A função `hello_macro_derive` será chamada quando um usuário de nossa biblioteca
especificar `#[derive(HelloMacro)]` em um tipo. Isso é possível porque anotamos
a função `hello_macro_derive` aqui com `proc_macro_derive` e especificamos o
nome `HelloMacro`, que corresponde ao nome de nossa trait. Essa é a convenção
que a maioria das macros procedurais segue.

A função `hello_macro_derive` primeiro converte `input` de um `TokenStream` em
uma estrutura de dados que podemos então interpretar e sobre a qual podemos
realizar operações. É aqui que entra `syn`. A função `parse` de `syn` recebe um
`TokenStream` e retorna uma struct `DeriveInput` que representa o código Rust
analisado. A Listagem 20-41 mostra as partes relevantes da struct `DeriveInput`
que obtemos ao analisar a string `struct Pancakes;`.

<Listing number="20-41" caption="A instância de `DeriveInput` que obtemos ao analisar o código que tem o atributo da macro na Listagem 20-37">

```rust,ignore
DeriveInput {
    // --snip--

    ident: Ident {
        ident: "Pancakes",
        span: #0 bytes(95..103)
    },
    data: Struct(
        DataStruct {
            struct_token: Struct,
            fields: Unit,
            semi_token: Some(
                Semi
            )
        }
    )
}
```

</Listing>

Os campos dessa struct mostram que o código Rust que analisamos é uma struct
unitária com o `ident` (_identificador_, ou seja, o nome) de `Pancakes`. Há mais
campos nessa struct para descrever todo tipo de código Rust. Consulte a
[documentação de `syn` sobre `DeriveInput`][syn-docs] para obter mais
informações.

Em breve definiremos a função `impl_hello_macro`, na qual construiremos o novo
código Rust que queremos incluir. Mas, antes disso, observe que a saída de nossa
macro `derive` também é um `TokenStream`. O `TokenStream` retornado é adicionado
ao código que os usuários de nosso crate escrevem, de modo que, quando
compilarem seu crate, obterão a funcionalidade extra que fornecemos no
`TokenStream` modificado.

Talvez você tenha notado que aqui chamamos `unwrap` para fazer a função
`hello_macro_derive` entrar em pânico se a chamada à função `syn::parse` falhar.
É necessário que nossa macro procedural entre em pânico em caso de erro porque
as funções `proc_macro_derive` precisam retornar `TokenStream` em vez de
`Result` para estar em conformidade com a API de macros procedurais.
Simplificamos este exemplo usando `unwrap`. Em código de produção, você deve
fornecer mensagens de erro mais específicas sobre o que deu errado usando
`panic!` ou `expect`.

Agora que temos o código para transformar o código Rust anotado de um
`TokenStream` em uma instância de `DeriveInput`, vamos gerar o código que
implementa a trait `HelloMacro` no tipo anotado, como mostra a Listagem 20-42.

<Listing number="20-42" file-name="hello_macro_derive/src/lib.rs" caption="Implementação da trait `HelloMacro` usando o código Rust analisado">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-42/hello_macro/hello_macro_derive/src/lib.rs:here}}
```

</Listing>

Obtemos uma instância da struct `Ident` que contém o nome (identificador) do
tipo anotado usando `ast.ident`. A struct na Listagem 20-41 mostra que, quando
executarmos a função `impl_hello_macro` sobre o código da Listagem 20-37, o
`ident` que obtivermos terá o campo `ident` com o valor `"Pancakes"`. Assim, a
variável `name` da Listagem 20-42 conterá uma instância da struct `Ident` que,
quando impressa, será a string `"Pancakes"`, o nome da struct da Listagem 20-37.

A macro `quote!` nos permite definir o código Rust que queremos retornar. O
compilador espera algo diferente do resultado direto da execução da macro
`quote!`, portanto precisamos convertê-lo em um `TokenStream`. Fazemos isso
chamando o método `into`, que consome essa representação intermediária e retorna
um valor do tipo `TokenStream` exigido.

A macro `quote!` também fornece alguns mecanismos de criação de modelos muito
interessantes. Podemos inserir `#name`, e `quote!` o substituirá pelo valor na
variável `name`. Você pode até fazer algumas repetições de maneira semelhante ao
funcionamento das macros normais. Consulte [a documentação do crate
`quote`][quote-docs] para uma introdução completa.

Queremos que nossa macro procedural gere uma implementação de nossa trait
`HelloMacro` para o tipo que o usuário anotou, que podemos obter usando `#name`.
A implementação da trait tem uma única função `hello_macro`, cujo corpo contém a
funcionalidade que queremos fornecer, imprimir `Hello, Macro! My name is` e
depois o nome do tipo anotado.

A macro `stringify!` usada aqui é integrada ao Rust. Ela recebe uma expressão
Rust, como `1 + 2`, e em tempo de compilação transforma a expressão em um
literal de string, como `"1 + 2"`. Isso é diferente de `format!` ou `println!`,
que são macros que avaliam a expressão e depois transformam o resultado em uma
`String`. Existe a possibilidade de a entrada `#name` ser uma expressão a ser
impressa literalmente, por isso usamos `stringify!`. Usar `stringify!` também
economiza uma alocação ao converter `#name` em um literal de string em tempo de
compilação.

Neste ponto, `cargo build` deve terminar com sucesso tanto em `hello_macro`
quanto em `hello_macro_derive`. Vamos conectar esses crates ao código da
Listagem 20-37 para ver a macro procedural em ação! Crie um novo projeto binário
em seu diretório _projects_ usando `cargo new pancakes`. Precisamos adicionar
`hello_macro` e `hello_macro_derive` como dependências no arquivo do crate
`pancakes` chamado _Cargo.toml_. Se você publicar suas versões de `hello_macro`
e `hello_macro_derive` no [crates.io](https://crates.io/)<!-- ignore -->, elas
serão dependências normais. Caso contrário, você pode especificá-las como
dependências `path` da seguinte forma:

```toml
{{#include ../listings/ch20-advanced-features/no-listing-21-pancakes/pancakes/Cargo.toml:6:8}}
```

Coloque o código da Listagem 20-37 em _src/main.rs_ e execute `cargo run`. Ele
deverá imprimir `Hello, Macro! My name is Pancakes!`. A implementação da trait
`HelloMacro` proveniente da macro procedural foi incluída sem que o crate
`pancakes` precisasse implementá-la. A anotação `#[derive(HelloMacro)]`
adicionou a implementação da trait.

A seguir, vamos explorar como os outros tipos de macros procedurais diferem das
macros `derive` personalizadas.

### Macros semelhantes a atributos

As macros semelhantes a atributos são parecidas com as macros `derive`
personalizadas, mas, em vez de gerar código para o atributo `derive`, permitem
que você crie novos atributos. Também são mais flexíveis. Enquanto `derive` só
funciona para structs e enums, os atributos também podem ser aplicados a outros
itens, como funções. Veja um exemplo de uso de uma macro semelhante a um
atributo. Digamos que você tenha um atributo chamado `route` que anota funções
ao usar um framework de aplicações web:

```rust,ignore
#[route(GET, "/")]
fn index() {
```

Esse atributo `#[route]` seria definido pelo framework como uma macro
procedural. A assinatura da função de definição da macro seria assim:

```rust,ignore
#[proc_macro_attribute]
pub fn route(attr: TokenStream, item: TokenStream) -> TokenStream {
```

Aqui temos dois parâmetros do tipo `TokenStream`. O primeiro é para o conteúdo
do atributo, a parte `GET, "/"`. O segundo é o corpo do item ao qual o atributo
está associado, neste caso, `fn index() {}` e o restante do corpo da função.

Fora isso, as macros semelhantes a atributos funcionam da mesma forma que as
macros `derive` personalizadas. Você cria um crate com o tipo de crate
`proc-macro` e implementa uma função que gera o código que deseja!

### Macros semelhantes a funções

As macros semelhantes a funções definem macros que se parecem com chamadas de
função. Assim como as macros `macro_rules!`, elas são mais flexíveis que
funções. Por exemplo, podem receber um número desconhecido de argumentos. No
entanto, as macros `macro_rules!` só podem ser definidas usando a sintaxe
semelhante à de match que discutimos anteriormente na seção [“Macros
declarativas para metaprogramação geral”][decl]<!-- ignore -->. As macros
semelhantes a funções recebem um parâmetro `TokenStream`, e sua definição
manipula esse `TokenStream` usando código Rust, como fazem os outros dois tipos
de macros procedurais. Um exemplo de macro semelhante a uma função é uma macro
`sql!` que poderia ser chamada assim:

```rust,ignore
let sql = sql!(SELECT * FROM posts WHERE id=1);
```

Essa macro analisaria a instrução SQL dentro dela e verificaria se está
sintaticamente correta, um processamento muito mais complexo do que uma macro
`macro_rules!` pode realizar. A macro `sql!` seria definida assim:

```rust,ignore
#[proc_macro]
pub fn sql(input: TokenStream) -> TokenStream {
```

Essa definição é semelhante à assinatura da macro `derive` personalizada.
Recebemos os tokens que estão dentro dos parênteses e retornamos o código que
queríamos gerar.

## Resumo

Ufa! Agora você tem em seu conjunto de ferramentas alguns recursos do Rust que
provavelmente não usará com frequência, mas saberá que estão disponíveis em
circunstâncias muito específicas. Apresentamos vários tópicos complexos para
que, ao encontrá-los em sugestões de mensagens de erro ou no código de outras
pessoas, você seja capaz de reconhecer esses conceitos e essa sintaxe. Use este
capítulo como referência para orientar sua busca por soluções.

A seguir, colocaremos em prática tudo que discutimos ao longo do livro e faremos
mais um projeto!

[ref]: ../reference/macros-by-example.html
[tlborm]: https://veykril.github.io/tlborm/
[syn]: https://crates.io/crates/syn
[quote]: https://crates.io/crates/quote
[syn-docs]: https://docs.rs/syn/2.0/syn/struct.DeriveInput.html
[quote-docs]: https://docs.rs/quote
[decl]: #declarative-macros-with-macro_rules-for-general-metaprogramming
