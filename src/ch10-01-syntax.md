## Tipos de dados genéricos

Usamos genéricos para criar definições de itens como assinaturas de funções ou
structs, que podemos então usar com muitos tipos de dados concretos diferentes.
Vamos primeiro ver como definir funções, structs, enums e métodos usando
genéricos. Depois, discutiremos como os genéricos afetam o desempenho do código.

### Em definições de funções

Ao definir uma função que usa genéricos, colocamos os genéricos na assinatura da
função onde normalmente especificaríamos os tipos de dados dos parâmetros e do
valor de retorno. Isso torna nosso código mais flexível e oferece mais
funcionalidades a quem chama a função, ao mesmo tempo que evita a duplicação de
código.

Dando continuidade ao trabalho com nossa função `largest`, a Listagem 10-4
mostra duas funções que encontram o maior valor em um slice. Em seguida, vamos
combiná-las em uma única função que usa genéricos.

<Listing number="10-4" file-name="src/main.rs" caption="Duas funções que diferem apenas nos nomes e nos tipos em suas assinaturas">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-04/src/main.rs:here}}
```

</Listing>

A função `largest_i32` é aquela que extraímos na Listagem 10-3 e que encontra o
maior `i32` em um slice. A função `largest_char` encontra o maior `char` em um
slice. Os corpos das funções têm o mesmo código, então vamos eliminar a
duplicação introduzindo um parâmetro de tipo genérico em uma única função.

Para parametrizar os tipos em uma única função nova, precisamos dar um nome ao
parâmetro de tipo, assim como fazemos com os parâmetros de valor de uma função.
Você pode usar qualquer identificador como nome de parâmetro de tipo. Mas
usaremos `T` porque, por convenção, os nomes dos parâmetros de tipo em Rust são
curtos, muitas vezes de uma só letra, e a convenção de nomenclatura de tipos de
Rust é UpperCamelCase. Abreviação de _tipo_, `T` é a escolha padrão da maioria
dos programadores Rust.

Quando usamos um parâmetro no corpo da função, precisamos declarar o nome do
parâmetro na assinatura para que o compilador saiba o que esse nome significa.
Da mesma forma, quando usamos um nome de parâmetro de tipo na assinatura de uma
função, precisamos declarar o nome do parâmetro de tipo antes de usá-lo. Para
definir a função genérica `largest`, colocamos as declarações dos nomes de tipos
entre sinais de menor e maior, `<>`, entre o nome da função e a lista de
parâmetros, assim:

```rust,ignore
fn largest<T>(list: &[T]) -> &T {
```

Lemos essa definição como “A função `largest` é genérica em relação a algum tipo
`T`”. Essa função tem um parâmetro chamado `list`, que é um slice de valores do
tipo `T`. A função `largest` retornará uma referência a um valor do mesmo tipo
`T`.

A Listagem 10-5 mostra a definição da função combinada `largest` usando o tipo
de dados genérico em sua assinatura. A listagem também mostra como podemos
chamar a função tanto com um slice de valores `i32` quanto com um de valores
`char`. Observe que esse código ainda não compila.

<Listing number="10-5" file-name="src/main.rs" caption="A função `largest` usando parâmetros de tipo genéricos. Esse código ainda não compila">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-05/src/main.rs}}
```

</Listing>

Se compilarmos esse código agora, receberemos este erro:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-05/output.txt}}
```

O texto de ajuda menciona `std::cmp::PartialOrd`, que é uma trait, e falaremos
sobre traits na próxima seção. Por enquanto, saiba que esse erro indica que o
corpo de `largest` não funcionará para todos os tipos possíveis que `T` poderia
representar. Como queremos comparar valores do tipo `T` no corpo, só podemos
usar tipos cujos valores possam ser ordenados. Para permitir comparações, a
biblioteca padrão tem a trait `std::cmp::PartialOrd`, que você pode implementar
em tipos (consulte o Apêndice C para saber mais sobre essa trait). Para corrigir
a Listagem 10-5, podemos seguir a sugestão do texto de ajuda e restringir os
tipos válidos para `T` apenas aos que implementam `PartialOrd`. A listagem então
compilará, porque a biblioteca padrão implementa `PartialOrd` tanto em `i32`
quanto em `char`.

### Em definições de structs

Também podemos definir structs que usem um parâmetro de tipo genérico em um ou
mais campos com a sintaxe `<>`. A Listagem 10-6 define uma struct `Point<T>`
para armazenar valores de coordenadas `x` e `y` de qualquer tipo.

<Listing number="10-6" file-name="src/main.rs" caption="Uma struct `Point<T>` que contém valores `x` e `y` do tipo `T`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-06/src/main.rs}}
```

</Listing>

A sintaxe para usar genéricos em definições de structs é semelhante à usada em
definições de funções. Primeiro, declaramos o nome do parâmetro de tipo entre
sinais de menor e maior logo após o nome da struct. Em seguida, usamos o tipo
genérico na definição da struct nos lugares em que, de outra forma,
especificaríamos tipos de dados concretos.

Observe que, como usamos um único tipo genérico para definir `Point<T>`, essa
definição diz que a struct `Point<T>` é genérica em relação a algum tipo `T` e
que os campos `x` e `y` são _ambos_ desse mesmo tipo, seja ele qual for. Se
criarmos uma instância de `Point<T>` com valores de tipos diferentes, como na
Listagem 10-7, nosso código não compilará.

<Listing number="10-7" file-name="src/main.rs" caption="Os campos `x` e `y` devem ser do mesmo tipo porque ambos têm o mesmo tipo de dados genérico `T`.">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-07/src/main.rs}}
```

</Listing>

Neste exemplo, quando atribuímos o valor inteiro `5` a `x`, informamos ao
compilador que o tipo genérico `T` será um inteiro para essa instância de
`Point<T>`. Então, quando especificarmos `4.0` para `y`, que definimos como
sendo do mesmo tipo de `x`, receberemos um erro de incompatibilidade de tipos
como este:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-07/output.txt}}
```

Para definir uma struct `Point` em que `x` e `y` sejam ambos genéricos, mas
possam ter tipos diferentes, podemos usar vários parâmetros de tipo genéricos.
Por exemplo, na Listagem 10-8, alteramos a definição de `Point` para que seja
genérica em relação aos tipos `T` e `U`, em que `x` é do tipo `T` e `y` é do
tipo `U`.

<Listing number="10-8" file-name="src/main.rs" caption="Um `Point<T, U>` genérico em relação a dois tipos para que `x` e `y` possam ser valores de tipos diferentes">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-08/src/main.rs}}
```

</Listing>

Agora todas as instâncias de `Point` mostradas são permitidas! Você pode usar
quantos parâmetros de tipo genéricos quiser em uma definição, mas usar mais do
que alguns poucos dificulta a leitura do código. Se perceber que precisa de
muitos tipos genéricos em seu código, isso pode indicar que é preciso
reestruturá-lo em partes menores.

### Em definições de enums

Como fizemos com as structs, podemos definir enums que contenham tipos de dados
genéricos em suas variantes. Vamos examinar novamente o enum `Option<T>` que a
biblioteca padrão oferece e que usamos no Capítulo 6:

```rust
enum Option<T> {
    Some(T),
    None,
}
```

Essa definição agora deve fazer mais sentido para você. Como pode ver, o enum
`Option<T>` é genérico em relação ao tipo `T` e tem duas variantes: `Some`, que
contém um valor do tipo `T`, e uma variante `None`, que não contém nenhum valor.
Usando o enum `Option<T>`, podemos expressar o conceito abstrato de um valor
opcional e, como `Option<T>` é genérico, podemos usar essa abstração seja qual
for o tipo do valor opcional.

Os enums também podem usar vários tipos genéricos. A definição do enum `Result`
que usamos no Capítulo 9 é um exemplo:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

O enum `Result` é genérico em relação a dois tipos, `T` e `E`, e tem duas
variantes: `Ok`, que contém um valor do tipo `T`, e `Err`, que contém um valor
do tipo `E`. Essa definição torna conveniente usar o enum `Result` em qualquer
lugar em que tenhamos uma operação que possa ter sucesso (retornar um valor de
algum tipo `T`) ou falhar (retornar um erro de algum tipo `E`). Na verdade, foi
isso que usamos para abrir um arquivo na Listagem 9-3, em que `T` foi preenchido
com o tipo `std::fs::File` quando o arquivo foi aberto com sucesso e `E` foi
preenchido com o tipo `std::io::Error` quando houve problemas para abrir o
arquivo.

Quando identificar no seu código situações com várias definições de structs ou
enums que diferem apenas nos tipos dos valores que contêm, você pode evitar a
duplicação usando tipos genéricos.

### Em definições de métodos

Podemos implementar métodos em structs e enums (como fizemos no Capítulo 5) e
usar tipos genéricos também nas definições desses métodos. A Listagem 10-9
mostra a struct `Point<T>` que definimos na Listagem 10-6 com um método chamado
`x` implementado nela.

<Listing number="10-9" file-name="src/main.rs" caption="Implementação de um método chamado `x` na struct `Point<T>` que retornará uma referência ao campo `x` do tipo `T`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-09/src/main.rs}}
```

</Listing>

Aqui, definimos um método chamado `x` em `Point<T>` que retorna uma referência
aos dados do campo `x`.

Observe que precisamos declarar `T` logo após `impl` para podermos usar `T` para
especificar que estamos implementando métodos no tipo `Point<T>`. Ao declararmos
`T` como um tipo genérico após `impl`, Rust pode identificar que o tipo entre os
sinais de menor e maior em `Point` é um tipo genérico, e não um tipo concreto.
Poderíamos ter escolhido para esse parâmetro genérico um nome diferente do nome
do parâmetro genérico declarado na definição da struct, mas a convenção é usar o
mesmo nome. Se você escrever um método dentro de um `impl` que declara um tipo
genérico, esse método será definido em qualquer instância do tipo, seja qual for
o tipo concreto que acabe substituindo o tipo genérico.

Também podemos especificar restrições aos tipos genéricos ao definir métodos no
tipo. Poderíamos, por exemplo, implementar métodos apenas em instâncias de
`Point<f32>` em vez de em instâncias de `Point<T>` com qualquer tipo genérico.
Na Listagem 10-10, usamos o tipo concreto `f32`, o que significa que não
declaramos nenhum tipo após `impl`.

<Listing number="10-10" file-name="src/main.rs" caption="Um bloco `impl` que só se aplica a uma struct com um tipo concreto específico para o parâmetro de tipo genérico `T`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-10/src/main.rs:here}}
```

</Listing>

Esse código significa que o tipo `Point<f32>` terá um método
`distance_from_origin`. Outras instâncias de `Point<T>` em que `T` não seja do
tipo `f32` não terão esse método definido. O método mede a distância do nosso
ponto ao ponto de coordenadas (0.0, 0.0) e usa operações matemáticas disponíveis
apenas para tipos de ponto flutuante.

Os parâmetros de tipo genéricos na definição de uma struct nem sempre são os
mesmos que você usa nas assinaturas dos métodos dessa mesma struct. A Listagem
10-11 usa os tipos genéricos `X1` e `Y1` para a struct `Point` e `X2` e `Y2`
para a assinatura do método `mixup` para tornar o exemplo mais claro. O método
cria uma nova instância de `Point` com o valor de `x` de `self`, um `Point`
(valor do tipo `X1`), e o valor de `y` do `Point` passado como argumento (valor
do tipo `Y2`).

<Listing number="10-11" file-name="src/main.rs" caption="Um método que usa tipos genéricos diferentes dos da definição de sua struct">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-11/src/main.rs}}
```

</Listing>

Em `main`, definimos um `Point` que tem um `i32` para `x` (com valor `5`) e um
`f64` para `y` (com valor `10.4`). A variável `p2` é uma struct `Point` que tem
um slice de string para `x` (com valor `"Hello"`) e um `char` para `y` (com
valor `c`). Chamar `mixup` em `p1` com o argumento `p2` nos dá `p3`, que terá um
`i32` para `x` porque `x` veio de `p1`. A variável `p3` terá um `char` para `y`
porque `y` veio de `p2`. A chamada à macro `println!` imprimirá
`p3.x = 5, p3.y = c`.

O objetivo desse exemplo é demonstrar uma situação em que alguns parâmetros
genéricos são declarados com `impl` e outros, com a definição do método. Aqui,
os parâmetros genéricos `X1` e `Y1` são declarados após `impl` porque acompanham
a definição da struct. Os parâmetros genéricos `X2` e `Y2` são declarados após
`fn mixup` porque só são relevantes para o método.

### Performance of Code Using Generics

Talvez você esteja se perguntando se há um custo em tempo de execução ao usar
parâmetros de tipo genéricos. A boa notícia é que usar tipos genéricos não
tornará a execução do seu programa mais lenta do que seria com tipos concretos.

Rust consegue isso realizando, em tempo de compilação, a monomorfização do
código que usa genéricos. _Monomorfização_ é o processo de transformar código
genérico em código específico preenchendo os parâmetros com os tipos concretos
usados na compilação. Nesse processo, o compilador faz o inverso dos passos que
seguimos para criar a função genérica na Listagem 10-5. O compilador examina
todos os lugares em que o código genérico é chamado e gera código para os tipos
concretos com que o código genérico é chamado.

Vamos ver como isso funciona usando o enum genérico `Option<T>` da biblioteca
padrão:

```rust
let integer = Some(5);
let float = Some(5.0);
```

Quando Rust compila esse código, realiza a monomorfização. Durante esse
processo, o compilador lê os valores usados nas instâncias de `Option<T>` e
identifica dois tipos de `Option<T>`, um com `i32` e outro com `f64`. Assim,
expande a definição genérica de `Option<T>` em duas definições especializadas
para `i32` e `f64`, substituindo a definição genérica pelas específicas.

A versão monomorfizada do código se parece com a seguinte (o compilador usa
nomes diferentes dos que usamos aqui para ilustrar o processo):

<Listing file-name="src/main.rs">

```rust
enum Option_i32 {
    Some(i32),
    None,
}

enum Option_f64 {
    Some(f64),
    None,
}

fn main() {
    let integer = Option_i32::Some(5);
    let float = Option_f64::Some(5.0);
}
```

</Listing>

O `Option<T>` genérico é substituído pelas definições específicas criadas pelo
compilador. Como Rust compila código genérico em código que especifica o tipo em
cada instância, não pagamos nenhum custo em tempo de execução pelo uso de
genéricos. Quando o código é executado, seu desempenho é o mesmo que teria se
tivéssemos duplicado cada definição manualmente. O processo de monomorfização
torna os genéricos de Rust extremamente eficientes em tempo de execução.
