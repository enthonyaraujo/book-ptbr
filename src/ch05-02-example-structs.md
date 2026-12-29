## Um programa de exemplo com structs

Para entender quando pode ser interessante usar structs, vamos escrever um
programa que calcula a área de um retângulo. Começaremos usando variáveis
individuais e depois refatoraremos o programa até passar a usar structs.

Vamos criar com o Cargo um projeto binário chamado _rectangles_ que receberá a
largura e a altura de um retângulo em pixels e calculará a área do retângulo. A
Listagem 5-8 mostra um programa curto com uma maneira de fazer exatamente isso
no arquivo _src/main.rs_ do projeto.

<Listing number="5-8" file-name="src/main.rs" caption="Cálculo da área de um retângulo especificado por variáveis separadas de largura e altura">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/src/main.rs:all}}
```

</Listing>

Agora execute esse programa usando `cargo run`:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/output.txt}}
```

Esse código consegue determinar a área do retângulo chamando a função `area` com
cada uma das dimensões, mas podemos fazer mais para tornar o código claro e
legível.

O problema desse código fica evidente na assinatura de `area`:

```rust,ignore
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/src/main.rs:here}}
```

A função `area` deveria calcular a área de um único retângulo, mas a função que
escrevemos tem dois parâmetros e em nenhum lugar do programa fica claro que eles
estão relacionados. Agrupar a largura e a altura tornaria o código mais legível
e mais fácil de gerenciar. Já discutimos uma forma de fazer isso na seção [“O
tipo tupla”][the-tuple-type]<!-- ignore --> do Capítulo 3: usando tuplas.

### Refatoração com tuplas

A Listagem 5-9 mostra outra versão do nosso programa que usa tuplas.

<Listing number="5-9" file-name="src/main.rs" caption="Especificação da largura e da altura do retângulo com uma tupla">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-09/src/main.rs}}
```

</Listing>

Sob um aspecto, esse programa é melhor. As tuplas permitem acrescentar um pouco
de estrutura, e agora passamos apenas um argumento. Mas, sob outro aspecto, essa
versão é menos clara: as tuplas não dão nomes a seus elementos, por isso
precisamos usar índices para acessar as partes da tupla, tornando o cálculo
menos evidente.

Trocar a largura pela altura não faria diferença para o cálculo da área, mas, se
quiséssemos desenhar o retângulo na tela, faria! Teríamos de lembrar que `width`
corresponde ao índice `0` da tupla e `height` ao índice `1`. Seria ainda mais
difícil para outra pessoa descobrir isso e se lembrar dessa informação ao usar
nosso código. Como não comunicamos o significado dos dados no código, agora é
mais fácil introduzir erros.

<!-- Old headings. Do not remove or links may break. -->

<a id="refactoring-with-structs-adding-more-meaning"></a>

### Refatoração com structs

Usamos structs para dar significado aos dados atribuindo nomes a eles. Podemos
transformar a tupla que estamos usando em uma struct com um nome para o todo e
nomes para as partes, como mostra a Listagem 5-10.

<Listing number="5-10" file-name="src/main.rs" caption="Definição de uma struct `Rectangle`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-10/src/main.rs}}
```

</Listing>

Aqui, definimos uma struct e demos a ela o nome `Rectangle`. Entre as chaves,
definimos os campos `width` e `height`, ambos do tipo `u32`. Depois, em `main`,
criamos uma instância específica de `Rectangle` com largura `30` e altura `50`.

Nossa função `area` agora está definida com um parâmetro a que demos o nome
`rectangle`, cujo tipo é um empréstimo imutável de uma instância da struct
`Rectangle`. Como mencionamos no Capítulo 4, queremos tomar a struct emprestada
em vez de assumir seu ownership. Assim, `main` mantém o ownership e pode
continuar usando `rect1`, motivo pelo qual usamos o `&` na assinatura da função
e no ponto em que a chamamos.

A função `area` acessa os campos `width` e `height` da instância de `Rectangle`
(observe que acessar os campos de uma instância emprestada de struct não move os
valores dos campos, razão pela qual é tão comum ver empréstimos de structs). A
assinatura da função `area` agora expressa exatamente o que queremos dizer:
calcular a área de `Rectangle` usando seus campos `width` e `height`. Isso
comunica que a largura e a altura estão relacionadas e atribui nomes descritivos
aos valores em vez de usar os índices `0` e `1` da tupla. Ganhamos em clareza.

<!-- Old headings. Do not remove or links may break. -->

<a id="adding-useful-functionality-with-derived-traits"></a>

### Adição de funcionalidades com traits derivadas

Seria útil poder imprimir uma instância de `Rectangle` enquanto depuramos o
programa e ver os valores de todos os seus campos. A Listagem 5-11 tenta usar a
[macro `println!`][println]<!-- ignore --> como fizemos nos capítulos
anteriores. No entanto, isso não funcionará.

<Listing number="5-11" file-name="src/main.rs" caption="Tentativa de imprimir uma instância de `Rectangle`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/src/main.rs}}
```

</Listing>

Ao compilarmos esse código, recebemos um erro cuja mensagem principal é:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/output.txt:3}}
```

A macro `println!` permite vários tipos de formatação e, por padrão, as chaves
instruem `println!` a usar a formatação conhecida como `Display`: uma saída
destinada à leitura direta pelo usuário final. Os tipos primitivos que vimos até
agora implementam `Display` por padrão porque há apenas uma maneira pela qual
você gostaria de mostrar um `1` ou qualquer outro tipo primitivo a um usuário.
Mas, com structs, é menos claro como `println!` deve formatar a saída porque há
mais possibilidades de exibição: você quer vírgulas ou não? Quer imprimir as
chaves? Todos os campos devem ser mostrados? Devido a essa ambiguidade, o Rust
não tenta adivinhar o que queremos, e as structs não vêm com uma implementação
de `Display` para usar com `println!` e o marcador de posição `{}`.

Se continuarmos a ler os erros, encontraremos esta nota útil:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/output.txt:9:10}}
```

Vamos experimentar! A chamada à macro `println!` agora ficará assim:
`println!("rect1 is
{rect1:?}");`. Colocar o especificador `:?` entre as chaves indica a `println!`
que queremos usar um formato de saída chamado `Debug`. A trait `Debug` permite
imprimir a struct de uma forma útil para os desenvolvedores, para que possamos
ver seu valor enquanto depuramos o código.

Compile o código com essa alteração. Droga! Ainda recebemos um erro:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-01-debug/output.txt:3}}
```

Mas, mais uma vez, o compilador nos dá uma nota útil:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-01-debug/output.txt:9:10}}
```

O Rust _de fato_ inclui uma funcionalidade para imprimir informações de
depuração, mas precisamos optar explicitamente por disponibilizá-la para nossa
struct. Para isso, adicionamos o atributo externo `#[derive(Debug)]` logo antes
da definição da struct, como mostra a Listagem 5-12.

<Listing number="5-12" file-name="src/main.rs" caption="Adição do atributo para derivar a trait `Debug` e impressão da instância de `Rectangle` com a formatação de depuração">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-12/src/main.rs}}
```

</Listing>

Agora, ao executarmos o programa, não receberemos nenhum erro e veremos a
seguinte saída:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-12/output.txt}}
```

Ótimo! A saída não é das mais bonitas, mas mostra os valores de todos os campos
dessa instância, o que certamente ajudaria durante a depuração. Quando temos
structs maiores, é útil ter uma saída um pouco mais fácil de ler. Nesses casos,
podemos usar `{:#?}` em vez de `{:?}` na string de `println!`. Neste exemplo,
usar o estilo `{:#?}` produzirá a seguinte saída:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-02-pretty-debug/output.txt}}
```

Outra forma de imprimir um valor usando o formato `Debug` é usar a [macro
`dbg!`][dbg]<!-- ignore -->, que assume o ownership de uma expressão (ao
contrário de `println!`, que recebe uma referência), imprime o arquivo e o
número da linha em que ocorre a chamada à macro `dbg!` no código, junto com o
valor resultante dessa expressão, e devolve o ownership do valor.

> Note: Chamar a macro `dbg!` imprime no fluxo de erro padrão do console
> (`stderr`), ao contrário de `println!`, que imprime no fluxo de saída
> padrão do console (`stdout`). Falaremos mais sobre `stderr` e `stdout`
> na [seção “Redirecionamento de erros para a saída de erro padrão” do
> Capítulo 12][err]<!-- ignore -->.

Veja um exemplo em que estamos interessados no valor atribuído ao campo `width`
e também no valor da struct inteira em `rect1`:

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-05-dbg-macro/src/main.rs}}
```

Podemos colocar `dbg!` ao redor da expressão `30 * scale` e, como `dbg!` devolve
o ownership do valor da expressão, o campo `width` receberá o mesmo valor que
receberia se não houvesse ali a chamada a `dbg!`. Não queremos que `dbg!` assuma
o ownership de `rect1`, então usamos uma referência a `rect1` na próxima
chamada. Veja como fica a saída desse exemplo:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/no-listing-05-dbg-macro/output.txt}}
```

Podemos ver que a primeira parte da saída veio de _src/main.rs_, linha 10, onde
estamos depurando a expressão `30 * scale`, e que o valor resultante é `60` (a
formatação `Debug` implementada para inteiros imprime apenas seu valor). A
chamada a `dbg!` na linha 14 de _src/main.rs_ exibe o valor de `&rect1`, que é a
struct `Rectangle`. Essa saída usa a formatação legível de `Debug` do tipo
`Rectangle`. A macro `dbg!` pode ser muito útil quando você está tentando
descobrir o que seu código faz!

Além da trait `Debug`, o Rust oferece várias traits que podemos usar com o
atributo `derive` para adicionar comportamentos úteis aos nossos tipos
personalizados. Essas traits e seus comportamentos estão listados no [Apêndice
C][app-c]<!--
ignore -->. Abordaremos como implementar essas traits com comportamentos
personalizados e como criar suas próprias traits no Capítulo 10. Também há
muitos outros atributos além de `derive`. Para saber mais, consulte [a seção
“Attributes” da Rust Reference][attributes].

Nossa função `area` é muito específica: só calcula a área de retângulos. Seria
útil associar esse comportamento mais estreitamente à nossa struct `Rectangle`,
pois ele não funcionará com nenhum outro tipo. Vamos ver como continuar a
refatorar esse código transformando a função `area` em um método `area` definido
no nosso tipo `Rectangle`.

[the-tuple-type]: ch03-02-data-types.html#the-tuple-type
[app-c]: appendix-03-derivable-traits.md
[println]: ../std/macro.println.html
[dbg]: ../std/macro.dbg.html
[err]: ch12-06-writing-to-stderr-instead-of-stdout.html
[attributes]: ../reference/attributes.html
