## Definição e instanciação de structs

As structs são semelhantes às tuplas, discutidas na seção [“O tipo
tupla”][tuples]<!--
ignore -->, pois ambas armazenam vários valores relacionados. Assim como nas
tuplas, os componentes de uma struct podem ser de tipos diferentes. Ao contrário
das tuplas, em uma struct você dá um nome a cada dado para deixar claro o
significado dos valores. A atribuição desses nomes torna as structs mais
flexíveis que as tuplas: você não precisa depender da ordem dos dados para
especificar ou acessar os valores de uma instância.

Para definir uma struct, escrevemos a palavra-chave `struct` e damos um nome à
struct como um todo. O nome de uma struct deve descrever o significado dos dados
agrupados. Em seguida, entre chaves, definimos os nomes e os tipos desses dados,
que chamamos de _campos_. Por exemplo, a Listagem 5-1 mostra uma struct que
armazena informações sobre uma conta de usuário.

<Listing number="5-1" file-name="src/main.rs" caption="Definição de uma struct `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-01/src/main.rs:here}}
```

</Listing>

Para usar uma struct depois de defini-la, criamos uma _instância_ dessa struct
especificando valores concretos para cada campo. Criamos uma instância
escrevendo o nome da struct e depois acrescentamos chaves que contêm pares
_`key:
value`_, em que as chaves de cada par são os nomes dos campos e os valores são
os dados que queremos armazenar nesses campos. Não precisamos especificar os
campos na mesma ordem em que os declaramos na struct. Em outras palavras, a
definição da struct é como um modelo geral para o tipo, e as instâncias
preenchem esse modelo com dados específicos para criar valores desse tipo. Por
exemplo, podemos declarar um usuário específico como mostra a Listagem 5-2.

<Listing number="5-2" file-name="src/main.rs" caption="Criação de uma instância da struct `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-02/src/main.rs:here}}
```

</Listing>

Para obter um valor específico de uma struct, usamos a notação de ponto. Por
exemplo, para acessar o endereço de e-mail desse usuário, usamos `user1.email`.
Se a instância for mutável, podemos alterar um valor usando a notação de ponto e
fazendo uma atribuição a um campo específico. A Listagem 5-3 mostra como alterar
o valor do campo `email` de uma instância mutável de `User`.

<Listing number="5-3" file-name="src/main.rs" caption="Alteração do valor do campo `email` de uma instância de `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-03/src/main.rs:here}}
```

</Listing>

Observe que a instância inteira precisa ser mutável. O Rust não permite marcar
apenas determinados campos como mutáveis. Como em qualquer expressão, podemos
construir uma nova instância da struct como última expressão do corpo da função
para retornar implicitamente essa nova instância.

A Listagem 5-4 mostra uma função `build_user` que retorna uma instância de
`User` com o e-mail e o nome de usuário fornecidos. O campo `active` recebe o
valor `true`, e o campo `sign_in_count` recebe o valor `1`.

<Listing number="5-4" file-name="src/main.rs" caption="Uma função `build_user` que recebe um e-mail e um nome de usuário e retorna uma instância de `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-04/src/main.rs:here}}
```

</Listing>

Faz sentido dar aos parâmetros da função os mesmos nomes dos campos da struct,
mas é um pouco tedioso ter de repetir os nomes dos campos e das variáveis
`email` e `username`. Se a struct tivesse mais campos, repetir cada nome seria
ainda mais incômodo. Felizmente, há uma forma abreviada conveniente!

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-field-init-shorthand-when-variables-and-fields-have-the-same-name"></a>

### Uso da sintaxe abreviada de inicialização de campos

Como os nomes dos parâmetros e os nomes dos campos da struct são exatamente
iguais na Listagem 5-4, podemos usar a _sintaxe abreviada de inicialização de
campos_ para reescrever `build_user` de modo que se comporte exatamente da mesma
maneira, mas sem a repetição de `username` e `email`, como mostra a Listagem
5-5.

<Listing number="5-5" file-name="src/main.rs" caption="Uma função `build_user` que usa a sintaxe abreviada de inicialização de campos porque os parâmetros `username` e `email` têm os mesmos nomes dos campos da struct">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-05/src/main.rs:here}}
```

</Listing>

Aqui, criamos uma instância da struct `User`, que tem um campo chamado `email`.
Queremos definir o valor do campo `email` como o valor do parâmetro `email` da
função `build_user`. Como o campo `email` e o parâmetro `email` têm o mesmo
nome, basta escrever `email` em vez de `email: email`.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-instances-from-other-instances-with-struct-update-syntax"></a>

### Criação de instâncias com a sintaxe de atualização de structs

Muitas vezes é útil criar uma instância de uma struct que inclua a maioria dos
valores de outra instância do mesmo tipo, mas altere alguns deles. Você pode
fazer isso usando a sintaxe de atualização de structs.

Primeiro, na Listagem 5-6, mostramos como criar uma nova instância de `User` em
`user2` da maneira habitual, sem a sintaxe de atualização. Definimos um novo
valor para `email`, mas, quanto ao restante, usamos os mesmos valores de
`user1`, que criamos na Listagem 5-2.

<Listing number="5-6" file-name="src/main.rs" caption="Criação de uma instância de `User` com todos os valores de `user1`, exceto um">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-06/src/main.rs:here}}
```

</Listing>

Com a sintaxe de atualização de structs, podemos obter o mesmo efeito com menos
código, como mostra a Listagem 5-7. A sintaxe `..` especifica que os demais
campos que não forem definidos explicitamente devem ter os mesmos valores dos
campos da instância fornecida.

<Listing number="5-7" file-name="src/main.rs" caption="Uso da sintaxe de atualização de structs para definir um novo valor de `email` para uma instância de `User` e usar os demais valores de `user1`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-07/src/main.rs:here}}
```

</Listing>

O código da Listagem 5-7 também cria em `user2` uma instância com um valor
diferente para `email`, mas com os mesmos valores dos campos `username`,
`active` e `sign_in_count` de `user1`. O trecho `..user1` precisa vir por último
para especificar que os campos restantes devem receber os valores dos campos
correspondentes de `user1`, mas podemos escolher especificar valores para
quantos campos quisermos, em qualquer ordem, independentemente da ordem dos
campos na definição da struct.

Observe que a sintaxe de atualização de structs usa `=` como uma atribuição.
Isso ocorre porque ela move os dados, como vimos na seção [“Interação entre
variáveis e dados por movimentação”][move]<!-- ignore -->. Neste exemplo, já não
podemos usar `user1` depois de criar `user2` porque a `String` no campo
`username` de `user1` foi movida para `user2`. Se tivéssemos dado a `user2`
novos valores de `String` tanto para `email` quanto para `username` e, assim,
usado apenas os valores de `active` e `sign_in_count` de `user1`, então `user1`
ainda seria válida depois da criação de `user2`. Tanto `active` quanto
`sign_in_count` são de tipos que implementam a trait `Copy`, portanto se
aplicaria o comportamento discutido na seção [“Dados armazenados apenas na
pilha: Copy”][copy]<!-- ignore -->. Também podemos continuar usando
`user1.email` neste exemplo, pois seu valor não foi movido para fora de `user1`.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-tuple-structs-without-named-fields-to-create-different-types"></a>

### Creating Different Types with Tuple Structs

O Rust também aceita structs que se parecem com tuplas, chamadas de _structs de
tupla_. As structs de tupla têm o significado adicional fornecido pelo nome da
struct, mas seus campos não têm nomes associados, apenas tipos. As structs de
tupla são úteis quando você quer dar um nome à tupla inteira e torná-la um tipo
diferente de outras tuplas e quando nomear cada campo como em uma struct comum
seria prolixo ou redundante.

Para definir uma struct de tupla, comece com a palavra-chave `struct` e o nome
da struct, seguidos dos tipos da tupla. Por exemplo, aqui definimos e usamos
duas structs de tupla chamadas `Color` e `Point`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-01-tuple-structs/src/main.rs}}
```

</Listing>

Observe que os valores `black` e `origin` são de tipos diferentes porque são
instâncias de structs de tupla diferentes. Cada struct que você define é um tipo
próprio, ainda que os campos dentro das structs possam ter os mesmos tipos. Por
exemplo, uma função que recebe um parâmetro do tipo `Color` não pode receber um
`Point` como argumento, embora ambos os tipos sejam compostos de três valores
`i32`. Nos demais aspectos, as instâncias de structs de tupla são semelhantes às
tuplas, pois você pode desestruturá-las em seus componentes individuais e usar
um `.` seguido do índice para acessar um valor individual. Ao contrário das
tuplas, as structs de tupla exigem que você indique o nome do tipo da struct ao
desestruturá-las. Por exemplo, escreveríamos `let Point(x, y, z) = origin;` para
desestruturar os valores do ponto `origin` em variáveis chamadas `x`, `y` e `z`.

<!-- Old headings. Do not remove or links may break. -->

<a id="unit-like-structs-without-any-fields"></a>

### Definição de structs semelhantes ao tipo unitário

Você também pode definir structs sem nenhum campo! Elas são chamadas de _structs
semelhantes ao tipo unitário_ porque se comportam de forma semelhante a `()`, o
tipo unitário que mencionamos na seção [“O tipo tupla”][tuples]<!-- ignore -->.
Essas structs podem ser úteis quando você precisa implementar uma trait em algum
tipo, mas não tem dados que queira armazenar no próprio tipo. Discutiremos as
traits no Capítulo 10. Veja um exemplo de declaração e instanciação de uma
struct unitária chamada `AlwaysEqual`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-04-unit-like-structs/src/main.rs}}
```

</Listing>

Para definir `AlwaysEqual`, usamos a palavra-chave `struct`, o nome desejado e,
em seguida, um ponto e vírgula. Não precisamos de chaves nem de parênteses!
Depois, podemos obter uma instância de `AlwaysEqual` na variável `subject` de
maneira semelhante: usando o nome que definimos, sem chaves nem parênteses.
Imagine que, mais tarde, implementaremos um comportamento para esse tipo de modo
que toda instância de `AlwaysEqual` seja sempre igual a qualquer instância de
qualquer outro tipo, talvez para obter um resultado conhecido para fins de
teste. Não precisaríamos de nenhum dado para implementar esse comportamento! No
Capítulo 10, você verá como definir traits e implementá-las em qualquer tipo,
inclusive em structs semelhantes ao tipo unitário.

> ### Ownership dos dados de uma struct
>
> Na definição da struct `User` da Listagem 5-1, usamos o tipo `String`, que tem
> o ownership dos dados, em vez do tipo de slice de string `&str`. Essa escolha
> é deliberada porque queremos que cada instância dessa struct seja proprietária
> de todos os seus dados e que esses dados sejam válidos enquanto a struct
> inteira for válida.
>
> Também é possível que as structs armazenem referências a dados que pertencem a
> outra entidade, mas isso exige o uso de _lifetimes_, um recurso do Rust que
> discutiremos no Capítulo 10. Os lifetimes garantem que os dados referenciados
> por uma struct sejam válidos enquanto a struct for válida. Suponha que você
> tente armazenar uma referência em uma struct sem especificar lifetimes, como
> no código a seguir em *src/main.rs*. Isso não funcionará:
>
> <Listing file-name="src/main.rs">
>
> <!-- CAN'T EXTRACT SEE https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust,ignore,does_not_compile
> struct User {
>     active: bool,
>     username: &str,
>     email: &str,
>     sign_in_count: u64,
> }
>
> fn main() {
>     let user1 = User {
>         active: true,
>         username: "someusername123",
>         email: "someone@example.com",
>         sign_in_count: 1,
>     };
> }
> ```
>
> </Listing>
>
> O compilador reclamará que precisa de especificadores de lifetime:
>
> ```console
> $ cargo run
>    Compiling structs v0.1.0 (file:///projects/structs)
> error[E0106]: missing lifetime specifier
>  --> src/main.rs:3:15
>   |
> 3 |     username: &str,
>   |               ^ expected named lifetime parameter
>   |
> help: consider introducing a named lifetime parameter
>   |
> 1 ~ struct User<'a> {
> 2 |     active: bool,
> 3 ~     username: &'a str,
>   |
>
> error[E0106]: missing lifetime specifier
>  --> src/main.rs:4:12
>   |
> 4 |     email: &str,
>   |            ^ expected named lifetime parameter
>   |
> help: consider introducing a named lifetime parameter
>   |
> 1 ~ struct User<'a> {
> 2 |     active: bool,
> 3 |     username: &str,
> 4 ~     email: &'a str,
>   |
>
> For more information about this error, try `rustc --explain E0106`.
> error: could not compile `structs` (bin "structs") due to 2 previous errors
> ```
>
> No Capítulo 10, discutiremos como corrigir esses erros para que você possa
> armazenar referências em structs, mas, por enquanto, corrigiremos erros como
> esses usando tipos que têm o ownership dos dados, como `String`, em vez de
> referências como `&str`.

<!-- manual-regeneration
for the error above
after running update-rustc.sh:
pbcopy < listings/ch05-using-structs-to-structure-related-data/no-listing-02-reference-in-struct/output.txt
paste above
add `> ` before every line -->

[tuples]: ch03-02-data-types.html#the-tuple-type
[move]: ch04-01-what-is-ownership.html#variables-and-data-interacting-with-move
[copy]: ch04-01-what-is-ownership.html#stack-only-data-copy
