## Methods

Os métodos são semelhantes às funções: nós os declaramos com a palavra-chave
`fn` e um nome, eles podem ter parâmetros e um valor de retorno e contêm código
que é executado quando o método é chamado de outro lugar. Ao contrário das
funções, os métodos são definidos no contexto de uma struct (ou de um enum ou de
um objeto de trait, que abordamos no [Capítulo 6][enums]<!-- ignore --> e no
[Capítulo 18][trait-objects]<!-- ignore -->, respectivamente), e seu primeiro
parâmetro é sempre `self`, que representa a instância da struct na qual o método
está sendo chamado.

<!-- Old headings. Do not remove or links may break. -->

<a id="defining-methods"></a>

### Method Syntax

Vamos alterar a função `area`, que tem uma instância de `Rectangle` como
parâmetro, e transformá-la em um método `area` definido na struct `Rectangle`,
como mostra a Listagem 5-13.

<Listing number="5-13" file-name="src/main.rs" caption="Definição de um método `area` na struct `Rectangle`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-13/src/main.rs}}
```

</Listing>

Para definir a função no contexto de `Rectangle`, iniciamos um bloco `impl`
(implementação) para `Rectangle`. Tudo dentro desse bloco `impl` será associado
ao tipo `Rectangle`. Depois, movemos a função `area` para dentro das chaves de
`impl` e mudamos o primeiro parâmetro (neste caso, o único) para `self` na
assinatura e em todo o corpo. Em `main`, onde chamávamos a função `area` e
passávamos `rect1` como argumento, podemos agora usar a _sintaxe de métodos_
para chamar o método `area` na nossa instância de `Rectangle`. A sintaxe de
métodos vem depois de uma instância: adicionamos um ponto seguido do nome do
método, dos parênteses e dos argumentos, se houver.

Na assinatura de `area`, usamos `&self` em vez de `rectangle: &Rectangle`. Na
verdade, `&self` é uma abreviação de `self: &Self`. Dentro de um bloco `impl`, o
tipo `Self` é um nome alternativo para o tipo a que se destina o bloco `impl`.
Os métodos devem ter como primeiro parâmetro um parâmetro chamado `self` do tipo
`Self`, por isso o Rust permite abreviá-lo usando apenas o nome `self` na
posição do primeiro parâmetro. Observe que ainda precisamos usar o `&` antes da
abreviação `self` para indicar que esse método toma emprestada a instância de
`Self`, como fizemos em `rectangle: &Rectangle`. Os métodos podem assumir o
ownership de `self`, tomar `self` emprestado de forma imutável, como fizemos
aqui, ou tomar `self` emprestado de forma mutável, como podem fazer com qualquer
outro parâmetro.

Escolhemos `&self` aqui pelo mesmo motivo que usamos `&Rectangle` na versão com
função: não queremos assumir o ownership, só queremos ler os dados da struct,
sem escrever nela. Se quiséssemos que o método alterasse a instância na qual foi
chamado como parte de sua tarefa, usaríamos `&mut self` como primeiro parâmetro.
É raro ter um método que assuma o ownership da instância usando apenas `self`
como primeiro parâmetro. Essa técnica costuma ser usada quando o método
transforma `self` em outra coisa e você quer impedir que o chamador use a
instância original depois da transformação.

Além de oferecer a sintaxe de métodos e dispensar a repetição do tipo de `self`
na assinatura de cada método, o principal motivo para usar métodos em vez de
funções é a organização. Colocamos tudo o que podemos fazer com uma instância de
um tipo em um único bloco `impl`, em vez de obrigar os futuros usuários do
código a procurar as funcionalidades de `Rectangle` em vários lugares da
biblioteca que oferecemos.

Observe que podemos optar por dar a um método o mesmo nome de um dos campos da
struct. Por exemplo, podemos definir em `Rectangle` um método que também se
chame `width`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-06-method-field-interaction/src/main.rs:here}}
```

</Listing>

Aqui, optamos por fazer o método `width` retornar `true` se o valor do campo
`width` da instância for maior que `0` e `false` se o valor for `0`: podemos
usar um campo dentro de um método de mesmo nome para qualquer finalidade. Em
`main`, quando colocamos parênteses depois de `rect1.width`, o Rust sabe que nos
referimos ao método `width`. Quando não usamos parênteses, o Rust sabe que nos
referimos ao campo `width`.

Muitas vezes, mas nem sempre, quando damos a um método o mesmo nome de um campo,
queremos que ele apenas retorne o valor do campo e não faça mais nada. Métodos
assim são chamados de _getters_, e o Rust não os implementa automaticamente para
os campos das structs, como fazem algumas outras linguagens. Os getters são
úteis porque você pode tornar o campo privado e o método público e, assim,
permitir acesso somente para leitura a esse campo como parte da API pública do
tipo. Discutiremos o que significam público e privado e como designar um campo
ou método como público ou privado no [Capítulo 7][public]<!-- ignore -->.

> ### Where’s the `->` Operator?
>
> Em C e C++, usam-se dois operadores diferentes para chamar métodos: você usa
> `.` se estiver chamando um método diretamente no objeto e `->` se estiver
> chamando o método em um ponteiro para o objeto e precisar desreferenciar o
> ponteiro primeiro. Em outras palavras, se `object` for um ponteiro,
> `object->something()` será semelhante a `(*object).something()`.
>
> O Rust não tem um equivalente ao operador `->`. Em vez disso, tem um recurso
> chamado _referenciação e desreferenciação automáticas_. A chamada de métodos é
> um dos poucos lugares em Rust em que ocorre esse comportamento.
>
> Funciona assim: quando você chama um método com `object.something()`, o Rust
> acrescenta automaticamente `&`, `&mut` ou `*` para que `object` corresponda à
> assinatura do método. Em outras palavras, as duas formas a seguir são
> equivalentes:
>
> <!-- CAN'T EXTRACT SEE BUG https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust
> # #[derive(Debug,Copy,Clone)]
> # struct Point {
> #     x: f64,
> #     y: f64,
> # }
> #
> # impl Point {
> #    fn distance(&self, other: &Point) -> f64 {
> #        let x_squared = f64::powi(other.x - self.x, 2);
> #        let y_squared = f64::powi(other.y - self.y, 2);
> #
> #        f64::sqrt(x_squared + y_squared)
> #    }
> # }
> # let p1 = Point { x: 0.0, y: 0.0 };
> # let p2 = Point { x: 5.0, y: 6.5 };
> p1.distance(&p2);
> (&p1).distance(&p2);
> ```
>
> A primeira é bem mais clara. Esse comportamento de referenciação automática
> funciona porque os métodos têm um receptor bem definido: o tipo de `self`.
> Dados o receptor e o nome de um método, o Rust consegue determinar com certeza
> se o método lê (`&self`), modifica (`&mut self`) ou consome (`self`) o
> receptor. O fato de o Rust tornar implícito o empréstimo dos receptores dos
> métodos contribui muito para a ergonomia do ownership na prática.

### Métodos com mais parâmetros

Vamos praticar o uso de métodos implementando um segundo método na struct
`Rectangle`. Desta vez, queremos que uma instância de `Rectangle` receba outra
instância de `Rectangle` e retorne `true` se o segundo `Rectangle` couber
inteiramente dentro de `self` (o primeiro `Rectangle`). Caso contrário, deve
retornar `false`. Ou seja, depois de definir o método `can_hold`, queremos poder
escrever o programa mostrado na Listagem 5-14.

<Listing number="5-14" file-name="src/main.rs" caption="Uso do método `can_hold`, que ainda não escrevemos">

```rust,ignore
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-14/src/main.rs}}
```

</Listing>

A saída esperada seria a seguinte porque ambas as dimensões de `rect2` são
menores que as de `rect1`, mas `rect3` é mais largo que `rect1`:

```text
Can rect1 hold rect2? true
Can rect1 hold rect3? false
```

Sabemos que queremos definir um método, portanto ele ficará dentro do bloco
`impl Rectangle`. O nome do método será `can_hold`, e ele receberá como
parâmetro um empréstimo imutável de outro `Rectangle`. Podemos saber qual será o
tipo do parâmetro observando o código que chama o método:
`rect1.can_hold(&rect2)` passa `&rect2`, um empréstimo imutável de `rect2`, que
é uma instância de `Rectangle`. Isso faz sentido porque só precisamos ler
`rect2` (em vez de escrever nele, o que exigiria um empréstimo mutável) e
queremos que `main` mantenha o ownership de `rect2` para podermos usá-lo
novamente depois de chamar o método `can_hold`. O valor de retorno de `can_hold`
será um booleano, e a implementação verificará se a largura e a altura de `self`
são maiores que a largura e a altura do outro `Rectangle`, respectivamente.
Vamos adicionar o novo método `can_hold` ao bloco `impl` da Listagem 5-13, como
mostra a Listagem 5-15.

<Listing number="5-15" file-name="src/main.rs" caption="Implementação do método `can_hold` em `Rectangle`, que recebe outra instância de `Rectangle` como parâmetro">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-15/src/main.rs:here}}
```

</Listing>

Quando executarmos esse código com a função `main` da Listagem 5-14, obteremos a
saída desejada. Os métodos podem receber vários parâmetros, que acrescentamos à
assinatura depois do parâmetro `self` e que funcionam exatamente como os
parâmetros das funções.

### Funções associadas

Todas as funções definidas em um bloco `impl` são chamadas de _funções
associadas_ porque estão associadas ao tipo cujo nome aparece depois de `impl`.
Podemos definir funções associadas que não tenham `self` como primeiro parâmetro
(e, portanto, não sejam métodos) porque elas não precisam de uma instância do
tipo com a qual trabalhar. Já usamos uma função assim: a função `String::from`,
definida no tipo `String`.

As funções associadas que não são métodos costumam ser usadas como construtores
que retornam uma nova instância da struct. Muitas vezes se chamam `new`, mas
`new` não é um nome especial nem faz parte da linguagem. Por exemplo, poderíamos
optar por oferecer uma função associada chamada `square` que recebesse uma
dimensão como parâmetro e a usasse tanto para a largura quanto para a altura,
facilitando a criação de um `Rectangle` quadrado em vez de precisar especificar
o mesmo valor duas vezes:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-03-associated-functions/src/main.rs:here}}
```

As palavras-chave `Self` no tipo de retorno e no corpo da função são nomes
alternativos para o tipo que aparece depois da palavra-chave `impl`, que neste
caso é `Rectangle`.

Para chamar essa função associada, usamos a sintaxe `::` com o nome da struct.
Um exemplo é `let sq = Rectangle::square(3);`. Essa função está no espaço de
nomes da struct: a sintaxe `::` é usada tanto para funções associadas quanto
para espaços de nomes criados por módulos. Discutiremos os módulos no [Capítulo
7][modules]<!-- ignore -->.

### Vários blocos `impl`

Cada struct pode ter vários blocos `impl`. Por exemplo, a Listagem 5-15 é
equivalente ao código mostrado na Listagem 5-16, em que cada método tem seu
próprio bloco `impl`.

<Listing number="5-16" caption="Reescrita da Listagem 5-15 usando vários blocos `impl`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-16/src/main.rs:here}}
```

</Listing>

Aqui não há motivo para separar esses métodos em vários blocos `impl`, mas essa
sintaxe é válida. Veremos um caso em que vários blocos `impl` são úteis no
Capítulo 10, quando discutirmos tipos genéricos e traits.

## Resumo

As structs permitem criar tipos personalizados que fazem sentido para seu
domínio. Com as structs, você pode manter dados relacionados ligados uns aos
outros e dar um nome a cada um para tornar o código claro. Nos blocos `impl`,
você pode definir funções associadas ao seu tipo, e os métodos são uma espécie
de função associada que permite especificar o comportamento das instâncias das
suas structs.

Mas as structs não são a única maneira de criar tipos personalizados: vamos
conhecer o recurso de enums do Rust para acrescentar mais uma ferramenta à sua
caixa de ferramentas.

[enums]: ch06-00-enums.html
[trait-objects]: ch18-02-trait-objects.md
[public]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#exposing-paths-with-the-pub-keyword
[modules]: ch07-02-defining-modules-to-control-scope-and-privacy.html
