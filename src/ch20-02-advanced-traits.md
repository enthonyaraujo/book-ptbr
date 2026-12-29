## Advanced Traits

Abordamos as traits pela primeira vez na seção [“Definição de comportamento
compartilhado com traits”][traits]<!-- ignore --> do Capítulo 10, mas não
discutimos os detalhes mais avançados. Agora que você sabe mais sobre o Rust,
podemos entrar nos pormenores.

<!-- Old headings. Do not remove or links may break. -->

<a id="specifying-placeholder-types-in-trait-definitions-with-associated-types"></a>
<a id="associated-types"></a>

### Definição de traits com tipos associados

Os _tipos associados_ vinculam um marcador de posição de tipo a uma trait de
modo que as definições dos métodos da trait possam usar esses tipos provisórios
em suas assinaturas. Quem implementa uma trait especificará o tipo concreto a
usar no lugar do marcador de posição naquela implementação específica. Dessa
forma, podemos definir uma trait que usa alguns tipos sem precisar saber
exatamente quais são esses tipos até que a trait seja implementada.

Descrevemos a maioria dos recursos avançados deste capítulo como raramente
necessários. Os tipos associados ficam em um meio-termo. São usados com menos
frequência do que os recursos explicados no restante do livro, mas com mais
frequência do que muitos dos outros recursos discutidos neste capítulo.

Um exemplo de trait com um tipo associado é a trait `Iterator` fornecida pela
biblioteca padrão. O tipo associado se chama `Item` e representa o tipo dos
valores sobre os quais o tipo que implementa a trait `Iterator` está iterando. A
definição da trait `Iterator` é a que mostra a Listagem 20-13.

<Listing number="20-13" caption="A definição da trait `Iterator` que tem um tipo associado `Item`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-13/src/lib.rs}}
```

</Listing>

O tipo `Item` é um marcador de posição, e a definição do método `next` mostra
que ele retornará valores do tipo `Option<Self::Item>`. Quem implementar a trait
`Iterator` especificará o tipo concreto de `Item`, e o método `next` retornará
um `Option` contendo um valor desse tipo concreto.

Os tipos associados podem parecer um conceito semelhante ao de genéricos, já que
estes nos permitem definir uma função sem especificar com quais tipos ela pode
lidar. Para examinar a diferença entre os dois conceitos, veremos uma
implementação da trait `Iterator` em um tipo chamado `Counter` que especifica
que o tipo de `Item` é `u32`:

<Listing file-name="src/lib.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-22-iterator-on-counter/src/lib.rs:ch19}}
```

</Listing>

Essa sintaxe parece comparável à dos genéricos. Então, por que não simplesmente
definir a trait `Iterator` com genéricos, como mostra a Listagem 20-14?

<Listing number="20-14" caption="Uma definição hipotética da trait `Iterator` usando genéricos">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-14/src/lib.rs}}
```

</Listing>

A diferença é que, ao usar genéricos, como na Listagem 20-14, precisamos anotar
os tipos em cada implementação. Como também podemos implementar
`Iterator<String> for Counter` ou qualquer outro tipo, poderíamos ter várias
implementações de `Iterator` para `Counter`. Em outras palavras, quando uma
trait tem um parâmetro genérico, ela pode ser implementada para um tipo várias
vezes, mudando os tipos concretos dos parâmetros de tipo genéricos a cada vez.
Ao usar o método `next` em `Counter`, teríamos de fornecer anotações de tipo
para indicar qual implementação de `Iterator` queremos usar.

Com tipos associados, não precisamos anotar os tipos, pois não podemos
implementar uma trait em um tipo várias vezes. Na Listagem 20-13, com a
definição que usa tipos associados, só podemos escolher uma vez qual será o tipo
de `Item`, pois só pode haver um `impl Iterator for Counter`. Não precisamos
especificar que queremos um iterador de valores `u32` em todo lugar em que
chamamos `next` em `Counter`.

Os tipos associados também se tornam parte do contrato da trait. Quem implementa
a trait precisa fornecer um tipo para ocupar o lugar do marcador de posição do
tipo associado. Os tipos associados costumam ter um nome que descreve como o
tipo será usado, e documentar o tipo associado na documentação da API é uma boa
prática.

<!-- Old headings. Do not remove or links may break. -->

<a id="default-generic-type-parameters-and-operator-overloading"></a>

### Uso de parâmetros genéricos padrão e sobrecarga de operadores

Quando usamos parâmetros de tipo genéricos, podemos especificar um tipo concreto
padrão para o tipo genérico. Isso elimina a necessidade de quem implementa a
trait especificar um tipo concreto se o tipo padrão servir. Você especifica um
tipo padrão ao declarar um tipo genérico com a sintaxe
`<PlaceholderType=ConcreteType>`.

Um ótimo exemplo de situação em que essa técnica é útil é a _sobrecarga de
operadores_, na qual você personaliza o comportamento de um operador (como `+`)
em situações específicas.

O Rust não permite que você crie seus próprios operadores nem sobrecarregue
operadores arbitrários. Mas você pode sobrecarregar as operações e as traits
correspondentes listadas em `std::ops` implementando as traits associadas ao
operador. Por exemplo, na Listagem 20-15, sobrecarregamos o operador `+` para
somar duas instâncias de `Point`. Fazemos isso implementando a trait `Add` em
uma struct `Point`.

<Listing number="20-15" file-name="src/main.rs" caption="Implementação da trait `Add` para sobrecarregar o operador `+` para instâncias de `Point`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-15/src/main.rs}}
```

</Listing>

O método `add` soma os valores de `x` de duas instâncias de `Point` e os valores
de `y` de duas instâncias de `Point` para criar um novo `Point`. A trait `Add`
tem um tipo associado chamado `Output` que determina o tipo retornado pelo
método `add`.

O tipo genérico padrão nesse código está dentro da trait `Add`. Veja sua
definição:

```rust
trait Add<Rhs=Self> {
    type Output;

    fn add(self, rhs: Rhs) -> Self::Output;
}
```

De modo geral, esse código deve parecer familiar, uma trait com um método e um
tipo associado. A parte nova é `Rhs=Self`. Essa sintaxe é chamada de _parâmetros
de tipo padrão_. O parâmetro de tipo genérico `Rhs` (abreviação de “right-hand
side”, lado direito) define o tipo do parâmetro `rhs` no método `add`. Se não
especificarmos um tipo concreto para `Rhs` quando implementarmos a trait `Add`,
o tipo de `Rhs` será, por padrão, `Self`, que será o tipo no qual estamos
implementando `Add`.

Quando implementamos `Add` para `Point`, usamos o padrão para `Rhs` porque
queríamos somar duas instâncias de `Point`. Vamos examinar um exemplo de
implementação da trait `Add` em que queremos personalizar o tipo `Rhs` em vez de
usar o padrão.

Temos duas structs, `Millimeters` e `Meters`, que contêm valores em unidades
diferentes. Essa camada fina que envolve um tipo existente em outra struct é
conhecida como _padrão newtype_, que descrevemos em mais detalhes na seção
[“Implementação de traits externas com o padrão
newtype”][newtype]<!-- ignore -->. Queremos somar valores em milímetros a
valores em metros e fazer com que a implementação de `Add` faça a conversão
corretamente. Podemos implementar `Add` para `Millimeters` com `Meters` como
`Rhs`, como mostra a Listagem 20-16.

<Listing number="20-16" file-name="src/lib.rs" caption="Implementação da trait `Add` em `Millimeters` para somar `Millimeters` e `Meters`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-16/src/lib.rs}}
```

</Listing>

Para somar `Millimeters` e `Meters`, especificamos `impl Add<Meters>` para
definir o valor do parâmetro de tipo `Rhs` em vez de usar o padrão `Self`.

Você usará parâmetros de tipo padrão principalmente de duas maneiras:

1. Para estender um tipo sem quebrar o código existente
2. Para permitir personalizações em casos específicos de que a maioria dos
   usuários não precisará

A trait `Add` da biblioteca padrão é um exemplo da segunda finalidade.
Normalmente, você somará dois tipos iguais, mas a trait `Add` oferece a
possibilidade de personalização para além disso. Usar um parâmetro de tipo
padrão na definição da trait `Add` significa que você não precisa especificar o
parâmetro extra na maior parte do tempo. Em outras palavras, dispensa-se um
pouco de código repetitivo na implementação, o que facilita o uso da trait.

A primeira finalidade é semelhante à segunda, mas no sentido inverso. Se quiser
adicionar um parâmetro de tipo a uma trait existente, você pode atribuir a ele
um valor padrão para permitir a extensão da funcionalidade da trait sem quebrar
o código de implementação existente.

<!-- Old headings. Do not remove or links may break. -->

<a id="fully-qualified-syntax-for-disambiguation-calling-methods-with-the-same-name"></a>
<a id="disambiguating-between-methods-with-the-same-name"></a>

### Como distinguir métodos com nomes idênticos

Nada em Rust impede que uma trait tenha um método com o mesmo nome de um método
de outra trait, nem o Rust impede que você implemente ambas as traits em um
único tipo. Também é possível implementar diretamente no tipo um método com o
mesmo nome de métodos de traits.

Ao chamar métodos com o mesmo nome, você precisará dizer ao Rust qual deles quer
usar. Considere o código da Listagem 20-17, em que definimos duas traits,
`Pilot` e `Wizard`, ambas com um método chamado `fly`. Em seguida, implementamos
as duas traits em um tipo `Human` que já tem um método chamado `fly`
implementado nele. Cada método `fly` faz algo diferente.

<Listing number="20-17" file-name="src/main.rs" caption="Duas traits são definidas com um método `fly` e implementadas no tipo `Human`, e um método `fly` é implementado diretamente em `Human`.">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-17/src/main.rs:here}}
```

</Listing>

Quando chamamos `fly` em uma instância de `Human`, o compilador chama por padrão
o método implementado diretamente no tipo, como mostra a Listagem 20-18.

<Listing number="20-18" file-name="src/main.rs" caption="Chamada de `fly` em uma instância de `Human`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-18/src/main.rs:here}}
```

</Listing>

Executar esse código imprimirá `*waving arms furiously*`, mostrando que o Rust
chamou o método `fly` implementado diretamente em `Human`.

Para chamar os métodos `fly` da trait `Pilot` ou da trait `Wizard`, precisamos
usar uma sintaxe mais explícita para especificar a qual método `fly` nos
referimos. A Listagem 20-19 demonstra essa sintaxe.

<Listing number="20-19" file-name="src/main.rs" caption="Especificação da trait cujo método `fly` queremos chamar">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-19/src/main.rs:here}}
```

</Listing>

Especificar o nome da trait antes do nome do método esclarece para o Rust qual
implementação de `fly` queremos chamar. Também poderíamos escrever
`Human::fly(&person)`, que equivale ao `person.fly()` que usamos na Listagem
20-19, mas isso é um pouco mais longo de escrever se não precisarmos eliminar a
ambiguidade.

Executar esse código imprime o seguinte:

```console
{{#include ../listings/ch20-advanced-features/listing-20-19/output.txt}}
```

Como o método `fly` recebe um parâmetro `self`, se tivéssemos dois _tipos_ que
implementassem uma mesma _trait_, o Rust poderia determinar qual implementação
da trait usar com base no tipo de `self`.

No entanto, funções associadas que não são métodos não têm um parâmetro `self`.
Quando há vários tipos ou traits que definem funções que não são métodos e têm o
mesmo nome, o Rust nem sempre sabe a qual tipo você se refere, a menos que use a
sintaxe totalmente qualificada. Por exemplo, na Listagem 20-20, criamos uma
trait para um abrigo de animais que quer dar o nome Spot a todos os filhotes de
cachorro. Criamos uma trait `Animal` com uma função associada `baby_name` que
não é um método. A trait `Animal` é implementada para a struct `Dog`, na qual
também fornecemos diretamente uma função associada `baby_name` que não é um
método.

<Listing number="20-20" file-name="src/main.rs" caption="Uma trait com uma função associada e um tipo com uma função associada de mesmo nome que também implementa a trait">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-20/src/main.rs}}
```

</Listing>

Implementamos o código para dar o nome Spot a todos os filhotes na função
associada `baby_name` definida em `Dog`. O tipo `Dog` também implementa a trait
`Animal`, que descreve características que todos os animais têm. Os filhotes de
cachorro são chamados de puppies em inglês, e isso é expresso na implementação
da trait `Animal` em `Dog` na função `baby_name` associada à trait `Animal`.

Em `main`, chamamos a função `Dog::baby_name`, o que chama a função associada
definida diretamente em `Dog`. Esse código imprime o seguinte:

```console
{{#include ../listings/ch20-advanced-features/listing-20-20/output.txt}}
```

Essa saída não é a que queríamos. Queremos chamar a função `baby_name` que faz
parte da trait `Animal` que implementamos em `Dog` para que o código imprima
`A baby dog is called a puppy`. A técnica de especificar o nome da trait que
usamos na Listagem 20-19 não ajuda aqui. Se alterarmos `main` para o código da
Listagem 20-21, obteremos um erro de compilação.

<Listing number="20-21" file-name="src/main.rs" caption="Tentativa de chamar a função `baby_name` da trait `Animal`, mas o Rust não sabe qual implementação usar">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-21/src/main.rs:here}}
```

</Listing>

Como `Animal::baby_name` não tem um parâmetro `self` e pode haver outros tipos
que implementam a trait `Animal`, o Rust não consegue determinar qual
implementação de `Animal::baby_name` queremos. Obteremos este erro do
compilador:

```console
{{#include ../listings/ch20-advanced-features/listing-20-21/output.txt}}
```

Para eliminar a ambiguidade e dizer ao Rust que queremos usar a implementação de
`Animal` para `Dog` em vez da implementação de `Animal` para algum outro tipo,
precisamos usar a sintaxe totalmente qualificada. A Listagem 20-22 demonstra
como usar a sintaxe totalmente qualificada.

<Listing number="20-22" file-name="src/main.rs" caption="Uso da sintaxe totalmente qualificada para especificar que queremos chamar a função `baby_name` da trait `Animal` conforme implementada em `Dog`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-22/src/main.rs:here}}
```

</Listing>

Fornecemos ao Rust uma anotação de tipo entre sinais de menor e maior, que
indica que queremos chamar o método `baby_name` da trait `Animal` conforme
implementado em `Dog`, ao dizer que queremos tratar o tipo `Dog` como um
`Animal` para essa chamada de função. Agora esse código imprimirá o que
queremos:

```console
{{#include ../listings/ch20-advanced-features/listing-20-22/output.txt}}
```

Em geral, a sintaxe totalmente qualificada é definida da seguinte forma:

```rust,ignore
<Type as Trait>::function(receiver_if_method, next_arg, ...);
```

Para funções associadas que não são métodos, não haveria um `receiver`, apenas a
lista dos outros argumentos. Você poderia usar a sintaxe totalmente qualificada
em todos os lugares em que chama funções ou métodos. No entanto, pode omitir
qualquer parte dessa sintaxe que o Rust consiga deduzir de outras informações no
programa. Você só precisa usar essa sintaxe mais verbosa nos casos em que há
várias implementações que usam o mesmo nome e o Rust precisa de ajuda para
identificar qual implementação você quer chamar.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-supertraits-to-require-one-traits-functionality-within-another-trait"></a>

### Uso de supertraits

Às vezes, você pode escrever a definição de uma trait que depende de outra
trait. Para que um tipo implemente a primeira trait, você quer exigir que esse
tipo implemente também a segunda. Você faria isso para que a definição de sua
trait pudesse usar os itens associados da segunda trait. A trait da qual a
definição de sua trait depende é chamada de _supertrait_ de sua trait.

Por exemplo, digamos que queiramos criar uma trait `OutlinePrint` com um método
`outline_print` que imprima um determinado valor formatado de modo a ficar
emoldurado por asteriscos. Ou seja, dada uma struct `Point` que implementa a
trait `Display` da biblioteca padrão para produzir o resultado `(x, y)`, quando
chamarmos `outline_print` em uma instância de `Point` que tenha `1` para `x` e
`3` para `y`, ela deverá imprimir o seguinte:

```text
**********
*        *
* (1, 3) *
*        *
**********
```

Na implementação do método `outline_print`, queremos usar a funcionalidade da
trait `Display`. Portanto, precisamos especificar que a trait `OutlinePrint`
funcionará apenas para tipos que também implementem `Display` e forneçam a
funcionalidade de que `OutlinePrint` precisa. Podemos fazer isso na definição da
trait especificando `OutlinePrint: Display`. Essa técnica é semelhante a
adicionar um limite de trait à trait. A Listagem 20-23 mostra uma implementação
da trait `OutlinePrint`.

<Listing number="20-23" file-name="src/main.rs" caption="Implementação da trait `OutlinePrint` que exige a funcionalidade de `Display`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-23/src/main.rs:here}}
```

</Listing>

Como especificamos que `OutlinePrint` exige a trait `Display`, podemos usar a
função `to_string` que é implementada automaticamente para qualquer tipo que
implemente `Display`. Se tentássemos usar `to_string` sem adicionar dois-pontos
e especificar a trait `Display` depois do nome da trait, obteríamos um erro
dizendo que não foi encontrado nenhum método chamado `to_string` para o tipo
`&Self` no escopo atual.

Vamos ver o que acontece quando tentamos implementar `OutlinePrint` em um tipo
que não implementa `Display`, como a struct `Point`:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-02-impl-outlineprint-for-point/src/main.rs:here}}
```

</Listing>

Obtemos um erro dizendo que `Display` é exigida, mas não foi implementada:

```console
{{#include ../listings/ch20-advanced-features/no-listing-02-impl-outlineprint-for-point/output.txt}}
```

Para corrigir isso, implementamos `Display` em `Point` e satisfazemos a
restrição exigida por `OutlinePrint`, assim:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-03-impl-display-for-point/src/main.rs:here}}
```

</Listing>

Então, a implementação da trait `OutlinePrint` em `Point` compilará com sucesso
e poderemos chamar `outline_print` em uma instância de `Point` para exibi-la
dentro de uma moldura de asteriscos.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-newtype-pattern-to-implement-external-traits-on-external-types"></a>
<a id="using-the-newtype-pattern-to-implement-external-traits"></a>

### Implementing External Traits with the Newtype Pattern

Na seção [“Implementação de uma trait em um
tipo”][implementing-a-trait-on-a-type]<!--
ignore --> do Capítulo 10, mencionamos a regra do órfão, que estabelece que só
podemos implementar uma trait em um tipo se a trait ou o tipo, ou ambos, forem
locais ao nosso crate. É possível contornar essa restrição usando o padrão
newtype, que envolve criar um novo tipo em uma struct de tupla. (Abordamos as
structs de tupla na seção [“Criação de tipos diferentes com structs de
tupla”][tuple-structs]<!-- ignore --> do Capítulo 5.) A struct de tupla terá um
campo e será um invólucro fino em torno do tipo para o qual queremos implementar
uma trait. Assim, o tipo que serve de invólucro é local ao nosso crate, e
podemos implementar a trait no invólucro. _Newtype_ é um termo originário da
linguagem de programação Haskell. Não há perda de desempenho em tempo de
execução pelo uso desse padrão, e o tipo que serve de invólucro é eliminado em
tempo de compilação.

Como exemplo, digamos que queiramos implementar `Display` em `Vec<T>`, o que a
regra do órfão nos impede de fazer diretamente porque a trait `Display` e o tipo
`Vec<T>` são definidos fora de nosso crate. Podemos criar uma struct `Wrapper`
que contenha uma instância de `Vec<T>` e, então, implementar `Display` em
`Wrapper` e usar o valor `Vec<T>`, como mostra a Listagem 20-24.

<Listing number="20-24" file-name="src/main.rs" caption="Criação de um tipo `Wrapper` em torno de `Vec<String>` para implementar `Display`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-24/src/main.rs}}
```

</Listing>

A implementação de `Display` usa `self.0` para acessar o `Vec<T>` interno porque
`Wrapper` é uma struct de tupla e `Vec<T>` é o item no índice 0 da tupla. Assim,
podemos usar a funcionalidade da trait `Display` em `Wrapper`.

A desvantagem de usar essa técnica é que `Wrapper` é um tipo novo, portanto não
tem os métodos do valor que contém. Teríamos de implementar todos os métodos de
`Vec<T>` diretamente em `Wrapper` de modo que os métodos delegassem a tarefa a
`self.0`, o que nos permitiria tratar `Wrapper` exatamente como um `Vec<T>`. Se
quiséssemos que o novo tipo tivesse todos os métodos do tipo interno, uma
solução seria implementar a trait `Deref` em `Wrapper` para retornar o tipo
interno (discutimos a implementação da trait `Deref` na seção [“Como tratar
ponteiros inteligentes como referências
normais”][smart-pointer-deref]<!-- ignore --> do Capítulo 15). Se não
quiséssemos que o tipo `Wrapper` tivesse todos os métodos do tipo interno, por
exemplo, para restringir o comportamento do tipo `Wrapper`, teríamos de
implementar manualmente apenas os métodos que de fato quiséssemos.

Esse padrão newtype também é útil mesmo quando não há traits envolvidas. Vamos
mudar o foco e examinar algumas maneiras avançadas de interagir com o sistema de
tipos do Rust.

[newtype]: ch20-02-advanced-traits.html#implementing-external-traits-with-the-newtype-pattern
[implementing-a-trait-on-a-type]: ch10-02-traits.html#implementing-a-trait-on-a-type
[traits]: ch10-02-traits.html
[smart-pointer-deref]: ch15-02-deref.html#treating-smart-pointers-like-regular-references
[tuple-structs]: ch05-01-defining-structs.html#creating-different-types-with-tuple-structs
