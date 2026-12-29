<!-- Old headings. Do not remove or links may break. -->

<a id="defining-modules-to-control-scope-and-privacy"></a>

## Controle de escopo e privacidade com módulos

Nesta seção, falaremos sobre módulos e outras partes do sistema de módulos, a
saber, os _caminhos_, que permitem nomear itens, a palavra-chave `use`, que traz
um caminho para o escopo, e a palavra-chave `pub`, que torna os itens públicos.
Também discutiremos a palavra-chave `as`, os pacotes externos e o operador glob.

### Guia rápido de módulos

Antes de entrar nos detalhes dos módulos e caminhos, apresentamos aqui uma
referência rápida sobre como os módulos, os caminhos, a palavra-chave `use` e a
palavra-chave `pub` funcionam no compilador e como a maioria dos desenvolvedores
organiza o código. Veremos exemplos de cada uma dessas regras ao longo deste
capítulo, mas este é um ótimo lugar para consultar quando quiser relembrar como
os módulos funcionam.

- **Comece pela raiz do crate**: Ao compilar um crate, o compilador procura
  primeiro o código a compilar no arquivo raiz do crate (geralmente _src/lib.rs_
  para um crate de biblioteca e _src/main.rs_ para um crate binário).
- **Declaração de módulos**: No arquivo raiz do crate, você pode declarar novos
  módulos. Suponha que declare um módulo “garden” com `mod garden;`. O
  compilador procurará o código do módulo nestes lugares:
  - Na própria declaração, entre chaves que substituem o ponto e vírgula depois
    de `mod
    garden`
  - No arquivo _src/garden.rs_
  - No arquivo _src/garden/mod.rs_
- **Declaração de submódulos**: Em qualquer arquivo que não seja a raiz do
  crate, você pode declarar submódulos. Por exemplo, você pode declarar
  `mod vegetables;` em _src/garden.rs_. O compilador procurará o código do
  submódulo dentro do diretório que tem o nome do módulo pai, nestes lugares:
  - Na própria declaração, logo depois de `mod vegetables`, entre chaves em vez
    do ponto e vírgula
  - No arquivo _src/garden/vegetables.rs_
  - No arquivo _src/garden/vegetables/mod.rs_
- **Caminhos para código em módulos**: Quando um módulo faz parte do crate, você
  pode fazer referência ao código desse módulo a partir de qualquer outro lugar
  no mesmo crate, desde que as regras de privacidade permitam, usando o caminho
  para o código. Por exemplo, um tipo `Asparagus` no módulo de hortaliças do
  jardim seria encontrado em `crate::garden::vegetables::Asparagus`.
- **Privado e público**: Por padrão, o código dentro de um módulo é privado em
  relação aos módulos que o contêm. Para tornar um módulo público, declare-o com
  `pub mod` em vez de `mod`. Para que os itens dentro de um módulo público
  também sejam públicos, use `pub` antes de suas declarações.
- **A palavra-chave `use`**: Dentro de um escopo, a palavra-chave `use` cria
  atalhos para itens a fim de reduzir a repetição de caminhos longos. Em
  qualquer escopo que possa fazer referência a
  `crate::garden::vegetables::Asparagus`, você pode criar um atalho com `use
  crate::garden::vegetables::Asparagus;` e, a partir de então, basta escrever
  `Asparagus` para usar esse tipo no escopo.

Aqui, criamos um crate binário chamado `backyard` que ilustra essas regras. O
diretório do crate, também chamado _backyard_, contém estes arquivos e
diretórios:

```text
backyard
├── Cargo.lock
├── Cargo.toml
└── src
    ├── garden
    │   └── vegetables.rs
    ├── garden.rs
    └── main.rs
```

Neste caso, o arquivo raiz do crate é _src/main.rs_, e seu conteúdo é:

<Listing file-name="src/main.rs">

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/main.rs}}
```

</Listing>

A linha `pub mod garden;` instrui o compilador a incluir o código que encontrar
em _src/garden.rs_, que é o seguinte:

<Listing file-name="src/garden.rs">

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/garden.rs}}
```

</Listing>

Aqui, `pub mod vegetables;` significa que o código em _src/garden/vegetables.rs_
também é incluído. Esse código é:

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/garden/vegetables.rs}}
```

Agora vamos examinar essas regras em detalhe e demonstrá-las na prática!

### Agrupamento de código relacionado em módulos

Os _módulos_ permitem organizar o código dentro de um crate para facilitar a
leitura e a reutilização. Os módulos também permitem controlar a _privacidade_
dos itens porque o código dentro de um módulo é privado por padrão. Itens
privados são detalhes internos de implementação que não estão disponíveis para
uso externo. Podemos optar por tornar públicos os módulos e os itens dentro
deles, expondo-os para que código externo possa usá-los e depender deles.

Como exemplo, vamos escrever um crate de biblioteca que oferece as
funcionalidades de um restaurante. Definiremos as assinaturas das funções, mas
deixaremos seus corpos vazios para nos concentrarmos na organização do código em
vez de na implementação de um restaurante.

No setor de restaurantes, algumas partes de um restaurante são chamadas de área
de atendimento e outras de área interna. A _área de atendimento_ é onde ficam os
clientes. Ela abrange os locais onde os recepcionistas acomodam os clientes, os
garçons anotam os pedidos e recebem os pagamentos e os bartenders preparam as
bebidas. A _área interna_ é onde os chefs e os cozinheiros trabalham na cozinha,
os lavadores de pratos fazem a limpeza e os gerentes realizam o trabalho
administrativo.

Para estruturar o crate dessa forma, podemos organizar suas funções em módulos
aninhados. Crie uma biblioteca chamada `restaurant` executando `cargo new
restaurant --lib`. Depois, digite o código da Listagem 7-1 em _src/lib.rs_ para
definir alguns módulos e assinaturas de funções. Esse código corresponde à área
de atendimento.

<Listing number="7-1" file-name="src/lib.rs" caption="Um módulo `front_of_house` que contém outros módulos que, por sua vez, contêm funções">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-01/src/lib.rs}}
```

</Listing>

Definimos um módulo com a palavra-chave `mod` seguida do nome do módulo (neste
caso, `front_of_house`). O corpo do módulo fica então entre chaves. Dentro dos
módulos, podemos colocar outros módulos, como fizemos aqui com os módulos
`hosting` e `serving`. Os módulos também podem conter definições de outros
itens, como structs, enums, constantes, traits e, como na Listagem 7-1, funções.

Usando módulos, podemos agrupar definições relacionadas e dar ao grupo um nome
que indique o motivo dessa relação. Os programadores que usam esse código podem
navegar por ele com base nos grupos em vez de ter de ler todas as definições, o
que facilita encontrar as definições relevantes para eles. Os programadores que
adicionarem funcionalidades ao código saberão onde colocar o novo código para
manter o programa organizado.

Mencionamos anteriormente que _src/main.rs_ e _src/lib.rs_ são chamados de
_raízes de crates_. O motivo desse nome é que o conteúdo de qualquer um desses
dois arquivos forma um módulo chamado `crate` na raiz da estrutura de módulos do
crate, conhecida como _árvore de módulos_.

A Listagem 7-2 mostra a árvore de módulos da estrutura da Listagem 7-1.

<Listing number="7-2" caption="A árvore de módulos do código da Listagem 7-1">

```text
crate
 └── front_of_house
     ├── hosting
     │   ├── add_to_waitlist
     │   └── seat_at_table
     └── serving
         ├── take_order
         ├── serve_order
         └── take_payment
```

</Listing>

Essa árvore mostra como alguns módulos se aninham em outros. Por exemplo,
`hosting` está aninhado em `front_of_house`. A árvore também mostra que alguns
módulos são _irmãos_, ou seja, são definidos no mesmo módulo. Os módulos
`hosting` e `serving` são irmãos definidos dentro de `front_of_house`. Se o
módulo A está contido no módulo B, dizemos que o módulo A é _filho_ do módulo B
e que o módulo B é _pai_ do módulo A. Observe que toda a árvore de módulos tem
como raiz o módulo implícito chamado `crate`.

A árvore de módulos talvez lembre a árvore de diretórios do sistema de arquivos
do seu computador, uma comparação muito apropriada! Assim como os diretórios em
um sistema de arquivos, os módulos servem para organizar o código. E, assim como
no caso dos arquivos em um diretório, precisamos de uma maneira de encontrar
nossos módulos.
