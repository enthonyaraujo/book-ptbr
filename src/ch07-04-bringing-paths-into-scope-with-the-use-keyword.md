## Como trazer caminhos para o escopo com a palavra-chave `use`

Ter de escrever os caminhos por extenso para chamar funções pode ser
inconveniente e repetitivo. Na Listagem 7-7, quer escolhêssemos o caminho
absoluto ou o relativo para a função `add_to_waitlist`, sempre que quiséssemos
chamar `add_to_waitlist` teríamos de especificar também `front_of_house` e
`hosting`. Felizmente, há uma forma de simplificar esse processo: podemos criar
uma única vez um atalho para um caminho com a palavra-chave `use` e depois usar
o nome mais curto em todos os outros lugares do escopo.

Na Listagem 7-11, trazemos o módulo `crate::front_of_house::hosting` para o
escopo da função `eat_at_restaurant` para que só precisemos especificar
`hosting::add_to_waitlist` para chamar a função `add_to_waitlist` em
`eat_at_restaurant`.

<Listing number="7-11" file-name="src/lib.rs" caption="Como trazer um módulo para o escopo com `use`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-11/src/lib.rs}}
```

</Listing>

Adicionar `use` e um caminho em um escopo é semelhante a criar um link simbólico
no sistema de arquivos. Ao adicionarmos `use crate::front_of_house::hosting` na
raiz do crate, `hosting` passa a ser um nome válido nesse escopo, como se o
módulo `hosting` tivesse sido definido na raiz do crate. Os caminhos trazidos
para o escopo com `use` também estão sujeitos à verificação de privacidade, como
quaisquer outros caminhos.

Observe que `use` só cria o atalho para o escopo específico em que ocorre o
`use`. A Listagem 7-12 move a função `eat_at_restaurant` para um novo módulo
filho chamado `customer`, que fica, portanto, em um escopo diferente do da
instrução `use`, de modo que o corpo da função não compilará.

<Listing number="7-12" file-name="src/lib.rs" caption="Uma instrução `use` só se aplica ao escopo em que está.">

```rust,noplayground,test_harness,does_not_compile,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-12/src/lib.rs}}
```

</Listing>

O erro do compilador mostra que o atalho já não se aplica dentro do módulo
`customer`:

```console
{{#include ../listings/ch07-managing-growing-projects/listing-07-12/output.txt}}
```

Observe que há também um aviso de que o `use` já não é usado em seu escopo! Para
corrigir esse problema, mova também o `use` para dentro do módulo `customer` ou
faça referência ao atalho do módulo pai com `super::hosting` dentro do módulo
filho `customer`.

### Creating Idiomatic `use` Paths

Na Listagem 7-11, talvez você tenha se perguntado por que especificamos `use
crate::front_of_house::hosting` e depois chamamos `hosting::add_to_waitlist` em
`eat_at_restaurant` em vez de especificar em `use` o caminho completo até a
função `add_to_waitlist` para obter o mesmo resultado, como na Listagem 7-13.

<Listing number="7-13" file-name="src/lib.rs" caption="Como trazer a função `add_to_waitlist` para o escopo com `use`, uma forma não idiomática">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-13/src/lib.rs}}
```

</Listing>

Embora tanto a Listagem 7-11 quanto a Listagem 7-13 realizem a mesma tarefa, a
Listagem 7-11 apresenta a maneira idiomática de trazer uma função para o escopo
com `use`. Trazer o módulo pai da função para o escopo com `use` significa que
temos de especificar o módulo pai ao chamar a função. Especificar o módulo pai
na chamada deixa claro que a função não foi definida localmente e, ao mesmo
tempo, minimiza a repetição do caminho completo. No código da Listagem 7-13, não
fica claro onde `add_to_waitlist` está definida.

Por outro lado, ao trazer structs, enums e outros itens para o escopo com `use`,
é idiomático especificar o caminho completo. A Listagem 7-14 mostra a forma
idiomática de trazer a struct `HashMap` da biblioteca padrão para o escopo de um
crate binário.

<Listing number="7-14" file-name="src/main.rs" caption="Como trazer `HashMap` para o escopo de forma idiomática">

```rust
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-14/src/main.rs}}
```

</Listing>

Não há uma razão forte por trás dessa prática: é apenas a convenção que surgiu,
e as pessoas se acostumaram a ler e escrever código Rust dessa maneira.

A exceção a essa prática ocorre quando trazemos dois itens com o mesmo nome para
o escopo por meio de instruções `use`, pois o Rust não permite isso. A Listagem
7-15 mostra como trazer para o escopo dois tipos `Result` com o mesmo nome, mas
com módulos pais diferentes, e como fazer referência a eles.

<Listing number="7-15" file-name="src/lib.rs" caption="Para trazer dois tipos com o mesmo nome para o mesmo escopo, é preciso usar seus módulos pais.">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-15/src/lib.rs:here}}
```

</Listing>

Como você pode ver, o uso dos módulos pais distingue os dois tipos `Result`. Se,
em vez disso, especificássemos `use std::fmt::Result` e `use std::io::Result`,
teríamos dois tipos `Result` no mesmo escopo, e o Rust não saberia a qual deles
nos referimos ao usar `Result`.

### Atribuição de novos nomes com a palavra-chave `as`

Há outra solução para o problema de trazer dois tipos com o mesmo nome para o
mesmo escopo com `use`: depois do caminho, podemos especificar `as` e um novo
nome local, ou _alias_, para o tipo. A Listagem 7-16 mostra outra maneira de
escrever o código da Listagem 7-15, renomeando um dos dois tipos `Result` com
`as`.

<Listing number="7-16" file-name="src/lib.rs" caption="Como renomear um tipo ao trazê-lo para o escopo com a palavra-chave `as`">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-16/src/lib.rs:here}}
```

</Listing>

Na segunda instrução `use`, escolhemos o novo nome `IoResult` para o tipo
`std::io::Result`, que não entrará em conflito com o `Result` de `std::fmt` que
também trouxemos para o escopo. Tanto a Listagem 7-15 quanto a Listagem 7-16 são
consideradas idiomáticas, então a escolha é sua!

### Reexportação de nomes com `pub use`

Quando trazemos um nome para o escopo com a palavra-chave `use`, esse nome é
privado ao escopo para o qual o importamos. Para permitir que código externo a
esse escopo faça referência ao nome como se ele tivesse sido definido nesse
escopo, podemos combinar `pub` e `use`. Essa técnica é chamada de _reexportação_
porque estamos trazendo um item para o escopo e também disponibilizando esse
item para que outras pessoas possam trazê-lo para seus próprios escopos.

A Listagem 7-17 mostra o código da Listagem 7-11 com o `use` no módulo raiz
alterado para `pub use`.

<Listing number="7-17" file-name="src/lib.rs" caption="Como disponibilizar um nome para uso por qualquer código a partir de um novo escopo com `pub use`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-17/src/lib.rs}}
```

</Listing>

Antes dessa mudança, o código externo teria de chamar a função `add_to_waitlist`
usando o caminho `restaurant::front_of_house::hosting::add_to_waitlist()`, o que
também exigiria marcar o módulo `front_of_house` como `pub`. Agora que esse `pub
use` reexportou o módulo `hosting` a partir do módulo raiz, o código externo
pode usar o caminho `restaurant::hosting::add_to_waitlist()` em seu lugar.

A reexportação é útil quando a estrutura interna do código difere da maneira
como os programadores que chamam esse código pensariam sobre o domínio. Por
exemplo, na metáfora do restaurante, as pessoas que administram o restaurante
pensam em termos de “área de atendimento” e “área interna”. Mas os clientes que
frequentam um restaurante provavelmente não pensarão nas partes do restaurante
nesses termos. Com `pub
use`, podemos escrever o código com uma estrutura e expor uma estrutura
diferente. Assim, a biblioteca fica bem organizada tanto para os programadores
que trabalham nela quanto para os que a utilizam. Veremos outro exemplo de
`pub use` e como ele afeta a documentação do crate em [“Exportação de uma API
pública conveniente”][ch14-pub-use]<!-- ignore --> no Capítulo 14.

### Uso de pacotes externos

No Capítulo 2, programamos um projeto de jogo de adivinhação que usava um pacote
externo chamado `rand` para obter números aleatórios. Para usar `rand` no
projeto, adicionamos esta linha a _Cargo.toml_:

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:

* ch01-01-installation.md
* ch02-00-guessing-game-tutorial.md
* ch14-03-cargo-workspaces.md
-->

<Listing file-name="Cargo.toml">

```toml
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-02/Cargo.toml:9:}}
```

</Listing>

Adicionar `rand` como dependência em _Cargo.toml_ instrui o Cargo a baixar o
pacote `rand` e suas eventuais dependências do [crates.io](https://crates.io/) e
a disponibilizar `rand` para nosso projeto.

Depois, para trazer as definições de `rand` para o escopo do nosso pacote,
adicionamos uma linha de `use` que começa com o nome do crate, `rand`, e
listamos os itens que queríamos trazer para o escopo. Lembre-se de que, em
[“Geração de um número aleatório”][rand]<!-- ignore --> no Capítulo 2, trouxemos
os itens do módulo `rand::prelude` para o escopo e chamamos a função
`rand::rng`:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-03/src/main.rs:ch07-04}}
```

Os membros da comunidade Rust disponibilizaram muitos pacotes no
[crates.io](https://crates.io/), e incorporar qualquer um deles ao seu pacote
envolve esses mesmos passos: listá-los no arquivo _Cargo.toml_ do seu pacote e
usar `use` para trazer itens dos crates deles para o escopo.

Observe que a biblioteca padrão `std` também é um crate externo ao nosso pacote.
Como a biblioteca padrão é distribuída com a linguagem Rust, não precisamos
alterar _Cargo.toml_ para incluir `std`. Mas precisamos fazer referência a ela
com `use` para trazer itens de lá para o escopo do nosso pacote. Por exemplo,
com `HashMap`, usaríamos esta linha:

```rust
use std::collections::HashMap;
```

Esse é um caminho absoluto que começa com `std`, o nome do crate da biblioteca
padrão.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-nested-paths-to-clean-up-large-use-lists"></a>

### Uso de caminhos aninhados para simplificar listas de `use`

Se estivermos usando vários itens definidos no mesmo crate ou módulo, listar
cada item em sua própria linha pode ocupar muito espaço vertical nos arquivos.
Por exemplo, estas duas instruções `use` que tínhamos no jogo de adivinhação na
Listagem 2-4 trazem itens de `std` para o escopo:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-01-use-std-unnested/src/main.rs:here}}
```

</Listing>

Em vez disso, podemos usar caminhos aninhados para trazer os mesmos itens para o
escopo em uma única linha. Fazemos isso especificando a parte comum do caminho,
seguida de dois sinais de dois-pontos e, depois, de uma lista entre chaves das
partes dos caminhos que diferem, como mostra a Listagem 7-18.

<Listing number="7-18" file-name="src/main.rs" caption="Especificação de um caminho aninhado para trazer vários itens com o mesmo prefixo para o escopo">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-18/src/main.rs:here}}
```

</Listing>

Em programas maiores, usar caminhos aninhados para trazer muitos itens do mesmo
crate ou módulo para o escopo pode reduzir bastante o número de instruções `use`
separadas necessárias!

Podemos usar um caminho aninhado em qualquer nível de um caminho, o que é útil
ao combinar duas instruções `use` que compartilham um subcaminho. Por exemplo, a
Listagem 7-19 mostra duas instruções `use`: uma que traz `std::io` para o escopo
e outra que traz `std::io::Write` para o escopo.

<Listing number="7-19" file-name="src/lib.rs" caption="Duas instruções `use` em que o caminho de uma é um subcaminho da outra">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-19/src/lib.rs}}
```

</Listing>

A parte comum desses dois caminhos é `std::io`, que é o primeiro caminho
completo. Para reunir esses dois caminhos em uma única instrução `use`, podemos
usar `self` no caminho aninhado, como mostra a Listagem 7-20.

<Listing number="7-20" file-name="src/lib.rs" caption="Combinação dos caminhos da Listagem 7-19 em uma única instrução `use`">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-20/src/lib.rs}}
```

</Listing>

Essa linha traz `std::io` e `std::io::Write` para o escopo.

<!-- Old headings. Do not remove or links may break. -->

<a id="the-glob-operator"></a>

### Importação de itens com o operador glob

Se quisermos trazer para o escopo _todos_ os itens públicos definidos em um
caminho, podemos especificar esse caminho seguido do operador glob `*`:

```rust
use std::collections::*;
```

Essa instrução `use` traz todos os itens públicos definidos em
`std::collections` para o escopo atual. Tenha cuidado ao usar o operador glob!
Ele pode dificultar a identificação de quais nomes estão no escopo e de onde foi
definido um nome usado no programa. Além disso, se a dependência alterar suas
definições, o que você importou também mudará, o que pode levar a erros de
compilação ao atualizar a dependência se ela adicionar, por exemplo, uma
definição com o mesmo nome que uma das suas no mesmo escopo.

O operador glob é usado com frequência em testes para trazer tudo o que está
sendo testado para o módulo `tests`. Falaremos sobre isso em [“Como escrever
testes”][writing-tests]<!-- ignore --> no Capítulo 11. O operador glob também é
usado às vezes como parte do padrão de prelude: consulte [a documentação da
biblioteca padrão](../std/prelude/index.html#other-preludes)<!-- ignore --> para
saber mais sobre esse padrão.

[ch14-pub-use]: ch14-02-publishing-to-crates-io.html#exporting-a-convenient-public-api
[rand]: ch02-00-guessing-game-tutorial.html#generating-a-random-number
[writing-tests]: ch11-01-writing-tests.html#how-to-write-tests
