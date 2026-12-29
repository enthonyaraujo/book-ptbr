<!-- Old headings. Do not remove or links may break. -->

<a id="traits-defining-shared-behavior"></a>

## Definição de comportamento compartilhado com traits

Uma _trait_ define a funcionalidade que determinado tipo tem e pode compartilhar
com outros tipos. Podemos usar traits para definir um comportamento
compartilhado de forma abstrata. Podemos usar _limites de traits_ para
especificar que um tipo genérico pode ser qualquer tipo que tenha determinado
comportamento.

> Note: As traits são semelhantes a um recurso muitas vezes chamado de
> _interfaces_ em outras linguagens, embora haja algumas diferenças.

### Definição de uma trait

O comportamento de um tipo consiste nos métodos que podemos chamar nesse tipo.
Tipos diferentes compartilham o mesmo comportamento se pudermos chamar os mesmos
métodos em todos eles. As definições de traits são uma forma de agrupar
assinaturas de métodos para definir um conjunto de comportamentos necessários
para atingir algum objetivo.

Por exemplo, digamos que tenhamos várias structs que armazenam textos de
diferentes tipos e extensões: uma struct `NewsArticle` que contém uma notícia
enviada de determinado local e uma `SocialPost` que pode ter, no máximo, 280
caracteres, além de metadados que indicam se foi uma nova publicação, uma
republicação ou uma resposta a outra publicação.

Queremos criar um crate de biblioteca chamado `aggregator` que funcione como
agregador de mídia e possa exibir resumos dos dados que possam estar armazenados
em uma instância de `NewsArticle` ou `SocialPost`. Para isso, precisamos de um
resumo de cada tipo, e solicitaremos esse resumo chamando um método `summarize`
em uma instância. A Listagem 10-12 mostra a definição de uma trait pública
`Summary` que expressa esse comportamento.

<Listing number="10-12" file-name="src/lib.rs" caption="Uma trait `Summary` que consiste no comportamento fornecido por um método `summarize`">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-12/src/lib.rs}}
```

</Listing>

Aqui, declaramos uma trait usando a palavra-chave `trait` e, em seguida, o nome
da trait, que nesse caso é `Summary`. Também declaramos a trait como `pub` para
que os crates que dependem desse crate também possam usá-la, como veremos em
alguns exemplos. Entre as chaves, declaramos as assinaturas dos métodos que
descrevem os comportamentos dos tipos que implementam essa trait, nesse caso,
`fn summarize(&self) -> String`.

Após a assinatura do método, em vez de fornecer uma implementação entre chaves,
usamos um ponto e vírgula. Cada tipo que implementar essa trait deverá fornecer
seu próprio comportamento personalizado para o corpo do método. O compilador
exigirá que todo tipo que tenha a trait `Summary` tenha o método `summarize`
definido exatamente com essa assinatura.

Uma trait pode ter vários métodos em seu corpo. As assinaturas dos métodos são
listadas uma por linha, e cada linha termina com um ponto e vírgula.

### Implementing a Trait on a Type

Agora que definimos as assinaturas desejadas para os métodos da trait `Summary`,
podemos implementá-la nos tipos do nosso agregador de mídia. A Listagem 10-13
mostra uma implementação da trait `Summary` na struct `NewsArticle` que usa a
manchete, o autor e o local para criar o valor de retorno de `summarize`. Para a
struct `SocialPost`, definimos `summarize` como o nome de usuário seguido pelo
texto completo da publicação, supondo que o conteúdo da publicação já esteja
limitado a 280 caracteres.

<Listing number="10-13" file-name="src/lib.rs" caption="Implementação da trait `Summary` nos tipos `NewsArticle` e `SocialPost`">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-13/src/lib.rs:here}}
```

</Listing>

Implementar uma trait em um tipo é semelhante a implementar métodos comuns. A
diferença é que, depois de `impl`, colocamos o nome da trait que queremos
implementar, depois usamos a palavra-chave `for` e então especificamos o nome do
tipo para o qual queremos implementar a trait. Dentro do bloco `impl`, colocamos
as assinaturas de método especificadas na definição da trait. Em vez de
adicionar um ponto e vírgula após cada assinatura, usamos chaves e preenchemos o
corpo do método com o comportamento específico que queremos que os métodos da
trait tenham para aquele tipo.

Agora que a biblioteca implementou a trait `Summary` em `NewsArticle` e
`SocialPost`, os usuários do crate podem chamar os métodos da trait em
instâncias de `NewsArticle` e `SocialPost` da mesma forma que chamamos métodos
comuns. A única diferença é que o usuário precisa trazer para o escopo tanto a
trait quanto os tipos. Veja um exemplo de como um crate binário poderia usar
nosso crate de biblioteca `aggregator`:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-01-calling-trait-method/src/main.rs}}
```

Esse código imprime
`1 new post: horse_ebooks: of course, as you probably already
know, people`.

Outros crates que dependem do crate `aggregator` também podem trazer a trait
`Summary` para o escopo para implementar `Summary` em seus próprios tipos. Uma
restrição a observar é que só podemos implementar uma trait em um tipo se a
trait ou o tipo, ou ambos, forem locais ao nosso crate. Por exemplo, podemos
implementar traits da biblioteca padrão como `Display` em um tipo personalizado
como `SocialPost` como parte da funcionalidade do nosso crate `aggregator`
porque o tipo `SocialPost` é local ao nosso crate `aggregator`. Também podemos
implementar `Summary` em `Vec<T>` no nosso crate `aggregator` porque a trait
`Summary` é local ao nosso crate `aggregator`.

Mas não podemos implementar traits externas em tipos externos. Por exemplo, não
podemos implementar a trait `Display` em `Vec<T>` dentro do nosso crate
`aggregator`, porque tanto `Display` quanto `Vec<T>` são definidos na biblioteca
padrão e não são locais ao nosso crate `aggregator`. Essa restrição faz parte de
uma propriedade chamada _coerência_ e, mais especificamente, da _regra do
órfão_, assim chamada porque o tipo pai não está presente. Essa regra garante
que o código de outras pessoas não possa quebrar seu código e vice-versa. Sem a
regra, dois crates poderiam implementar a mesma trait para o mesmo tipo, e Rust
não saberia qual implementação usar.

<!-- Old headings. Do not remove or links may break. -->

<a id="default-implementations"></a>

### Uso de implementações padrão

Às vezes, é útil ter um comportamento padrão para alguns ou todos os métodos de
uma trait em vez de exigir implementações de todos os métodos em cada tipo.
Assim, ao implementar a trait em determinado tipo, podemos manter ou
sobrescrever o comportamento padrão de cada método.

Na Listagem 10-14, especificamos uma string padrão para o método `summarize` da
trait `Summary` em vez de apenas definir a assinatura do método, como fizemos na
Listagem 10-12.

<Listing number="10-14" file-name="src/lib.rs" caption="Definição de uma trait `Summary` com uma implementação padrão do método `summarize`">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-14/src/lib.rs:here}}
```

</Listing>

Para usar uma implementação padrão para resumir instâncias de `NewsArticle`,
especificamos um bloco `impl` vazio com `impl Summary for NewsArticle {}`.

Embora já não estejamos definindo o método `summarize` diretamente em
`NewsArticle`, fornecemos uma implementação padrão e especificamos que
`NewsArticle` implementa a trait `Summary`. Assim, ainda podemos chamar o método
`summarize` em uma instância de `NewsArticle`, desta forma:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-02-calling-default-impl/src/main.rs:here}}
```

Esse código imprime `New article available! (Read more...)`.

Criar uma implementação padrão não exige que alteremos nada na implementação de
`Summary` em `SocialPost` da Listagem 10-13. Isso porque a sintaxe para
sobrescrever uma implementação padrão é a mesma usada para implementar um método
de trait que não tem implementação padrão.

Implementações padrão podem chamar outros métodos da mesma trait, mesmo que
esses outros métodos não tenham uma implementação padrão. Dessa forma, uma trait
pode oferecer muitas funcionalidades úteis e exigir que quem a implementa
especifique apenas uma pequena parte delas. Por exemplo, poderíamos definir a
trait `Summary` de modo que tivesse um método `summarize_author` de
implementação obrigatória e depois definir um método `summarize` com uma
implementação padrão que chamasse o método `summarize_author`:

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/lib.rs:here}}
```

Para usar essa versão de `Summary`, só precisamos definir `summarize_author` ao
implementar a trait em um tipo:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/lib.rs:impl}}
```

Depois de definirmos `summarize_author`, podemos chamar `summarize` em
instâncias da struct `SocialPost`, e a implementação padrão de `summarize`
chamará a definição de `summarize_author` que fornecemos. Como implementamos
`summarize_author`, a trait `Summary` nos deu o comportamento do método
`summarize` sem exigir que escrevêssemos mais código. Veja como fica:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/main.rs:here}}
```

Esse código imprime `1 new post: (Read more from @horse_ebooks...)`.

Observe que não é possível chamar a implementação padrão a partir de uma
implementação que sobrescreva esse mesmo método.

<!-- Old headings. Do not remove or links may break. -->

<a id="traits-as-parameters"></a>

### Uso de traits como parâmetros

Agora que você sabe definir e implementar traits, podemos explorar como usar
traits para definir funções que aceitem muitos tipos diferentes. Usaremos a
trait `Summary` que implementamos nos tipos `NewsArticle` e `SocialPost` na
Listagem 10-13 para definir uma função `notify` que chama o método `summarize`
em seu parâmetro `item`, que é de algum tipo que implementa a trait `Summary`.
Para isso, usamos a sintaxe `impl Trait`, assim:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-04-traits-as-parameters/src/lib.rs:here}}
```

Em vez de um tipo concreto para o parâmetro `item`, especificamos a
palavra-chave `impl` e o nome da trait. Esse parâmetro aceita qualquer tipo que
implemente a trait especificada. No corpo de `notify`, podemos chamar em `item`
quaisquer métodos provenientes da trait `Summary`, como `summarize`. Podemos
chamar `notify` e passar qualquer instância de `NewsArticle` ou `SocialPost`. Um
código que chame a função com qualquer outro tipo, como uma `String` ou um
`i32`, não compilará, porque esses tipos não implementam `Summary`.

<!-- Old headings. Do not remove or links may break. -->

<a id="fixing-the-largest-function-with-trait-bounds"></a>

#### Sintaxe de limites de traits

A sintaxe `impl Trait` funciona para casos simples, mas na verdade é açúcar
sintático para uma forma mais longa conhecida como _limite de trait_, que se
escreve assim:

```rust,ignore
pub fn notify<T: Summary>(item: &T) {
    println!("Breaking news! {}", item.summarize());
}
```

Essa forma mais longa é equivalente ao exemplo da seção anterior, mas é mais
verbosa. Colocamos os limites de traits junto à declaração do parâmetro de tipo
genérico, depois de dois-pontos e entre os sinais de menor e maior.

A sintaxe `impl Trait` é conveniente e torna o código mais conciso em casos
simples, enquanto a sintaxe mais completa dos limites de traits permite
expressar maior complexidade em outros casos. Por exemplo, podemos ter dois
parâmetros que implementam `Summary`. Com a sintaxe `impl Trait`, isso fica
assim:

```rust,ignore
pub fn notify(item1: &impl Summary, item2: &impl Summary) {
```

Usar `impl Trait` é apropriado se quisermos que essa função permita que `item1`
e `item2` tenham tipos diferentes (desde que ambos os tipos implementem
`Summary`). No entanto, se quisermos obrigar os dois parâmetros a ter o mesmo
tipo, precisamos usar um limite de trait, assim:

```rust,ignore
pub fn notify<T: Summary>(item1: &T, item2: &T) {
```

O tipo genérico `T` especificado como tipo dos parâmetros `item1` e `item2`
restringe a função de modo que o tipo concreto do valor passado como argumento
para `item1` e `item2` deva ser o mesmo.

<!-- Old headings. Do not remove or links may break. -->

<a id="specifying-multiple-trait-bounds-with-the--syntax"></a>

#### Vários limites de traits com a sintaxe `+`

Também podemos especificar mais de um limite de trait. Digamos que quiséssemos
que `notify` usasse tanto a formatação de exibição quanto `summarize` em `item`.
Especificamos na definição de `notify` que `item` deve implementar tanto
`Display` quanto `Summary`. Podemos fazer isso usando a sintaxe `+`:

```rust,ignore
pub fn notify(item: &(impl Summary + Display)) {
```

A sintaxe `+` também é válida com limites de traits em tipos genéricos:

```rust,ignore
pub fn notify<T: Summary + Display>(item: &T) {
```

Com os dois limites de traits especificados, o corpo de `notify` pode chamar
`summarize` e usar `{}` para formatar `item`.

#### Limites de traits mais claros com cláusulas `where`

Usar limites de traits em excesso tem suas desvantagens. Cada genérico tem seus
próprios limites de traits, de modo que funções com vários parâmetros de tipo
genéricos podem conter muitas informações sobre limites de traits entre o nome
da função e a lista de parâmetros, dificultando a leitura da assinatura da
função. Por isso, Rust tem uma sintaxe alternativa para especificar limites de
traits dentro de uma cláusula `where` após a assinatura da função. Assim, em vez
de escrever isto:

```rust,ignore
fn some_function<T: Display + Clone, U: Clone + Debug>(t: &T, u: &U) -> i32 {
```

podemos usar uma cláusula `where`, assim:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-07-where-clause/src/lib.rs:here}}
```

A assinatura dessa função fica menos carregada. O nome da função, a lista de
parâmetros e o tipo de retorno ficam próximos, como em uma função sem tantos
limites de traits.

### Retorno de tipos que implementam traits

Também podemos usar a sintaxe `impl Trait` na posição de retorno para retornar
um valor de algum tipo que implemente uma trait, como mostramos aqui:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-05-returning-impl-trait/src/lib.rs:here}}
```

Ao usar `impl Summary` como tipo de retorno, especificamos que a função
`returns_summarizable` retorna algum tipo que implementa a trait `Summary` sem
dar o nome do tipo concreto. Nesse caso, `returns_summarizable` retorna um
`SocialPost`, mas o código que chama essa função não precisa saber disso.

A possibilidade de especificar um tipo de retorno apenas pela trait que ele
implementa é especialmente útil no contexto de closures e iteradores, que
veremos no Capítulo 13. Closures e iteradores criam tipos que só o compilador
conhece ou cuja especificação é muito longa. A sintaxe `impl Trait` permite
especificar de forma concisa que uma função retorna algum tipo que implementa a
trait `Iterator` sem precisar escrever um tipo muito longo.

No entanto, você só pode usar `impl Trait` se estiver retornando um único tipo.
Por exemplo, este código que retorna um `NewsArticle` ou um `SocialPost` com o
tipo de retorno especificado como `impl Summary` não funcionaria:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-06-impl-trait-returns-one-type/src/lib.rs:here}}
```

Não é permitido retornar ora um `NewsArticle`, ora um `SocialPost` devido a
restrições na forma como a sintaxe `impl Trait` é implementada no compilador.
Veremos como escrever uma função com esse comportamento na seção [“Uso de
objetos de trait para abstrair o comportamento
compartilhado”][trait-objects]<!-- ignore --> do Capítulo 18.

### Uso de limites de traits para implementar métodos condicionalmente

Ao usar um limite de trait com um bloco `impl` que usa parâmetros de tipo
genéricos, podemos implementar métodos condicionalmente para tipos que
implementam as traits especificadas. Por exemplo, o tipo `Pair<T>` na Listagem
10-15 sempre implementa a função `new` para retornar uma nova instância de
`Pair<T>` (lembre-se de que, como vimos na seção [“Sintaxe de
métodos”][methods]<!-- ignore --> do Capítulo 5, `Self` é um alias de tipo para
o tipo do bloco `impl`, que nesse caso é `Pair<T>`). Mas, no bloco `impl`
seguinte, `Pair<T>` só implementa o método `cmp_display` se seu tipo interno `T`
implementar a trait `PartialOrd`, que permite a comparação, _e_ a trait
`Display`, que permite a impressão.

<Listing number="10-15" file-name="src/lib.rs" caption="Implementação condicional de métodos em um tipo genérico com base em limites de traits">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-15/src/lib.rs}}
```

</Listing>

Também podemos implementar condicionalmente uma trait para qualquer tipo que
implemente outra trait. As implementações de uma trait para qualquer tipo que
satisfaça os limites de traits são chamadas de _implementações abrangentes_ e
são muito usadas na biblioteca padrão de Rust. Por exemplo, a biblioteca padrão
implementa a trait `ToString` em qualquer tipo que implemente a trait `Display`.
O bloco `impl` na biblioteca padrão se parece com este código:

```rust,ignore
impl<T: Display> ToString for T {
    // --snip--
}
```

Como a biblioteca padrão tem essa implementação abrangente, podemos chamar o
método `to_string` definido pela trait `ToString` em qualquer tipo que
implemente a trait `Display`. Por exemplo, podemos transformar inteiros nos
valores de `String` correspondentes da seguinte forma porque os inteiros
implementam `Display`:

```rust
let s = 3.to_string();
```

As implementações abrangentes aparecem na documentação da trait na seção
“Implementors”.

As traits e os limites de traits nos permitem escrever código que usa parâmetros
de tipo genéricos para reduzir a duplicação e também especificar para o
compilador que queremos que o tipo genérico tenha determinado comportamento. O
compilador pode então usar as informações dos limites de traits para verificar
se todos os tipos concretos usados com nosso código fornecem o comportamento
correto. Em linguagens de tipagem dinâmica, receberíamos um erro em tempo de
execução se chamássemos um método em um tipo que não o definisse. Mas Rust
transfere esses erros para o tempo de compilação, de modo que somos obrigados a
corrigir os problemas antes mesmo que nosso código possa ser executado. Além
disso, não precisamos escrever código que verifique o comportamento em tempo de
execução, porque já fizemos a verificação em tempo de compilação. Isso melhora o
desempenho sem que precisemos abrir mão da flexibilidade dos genéricos.

[trait-objects]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[methods]: ch05-03-method-syntax.html#method-syntax
