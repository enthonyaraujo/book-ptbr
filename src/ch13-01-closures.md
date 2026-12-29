<!-- Old headings. Do not remove or links may break. -->

<a id="closures-anonymous-functions-that-can-capture-their-environment"></a>
<a id="closures-anonymous-functions-that-capture-their-environment"></a>

## Closures

As closures do Rust são funções anônimas que você pode salvar em uma variável ou
passar como argumentos a outras funções. Você pode criar uma closure em um lugar
e depois chamá-la em outro para avaliá-la em um contexto diferente. Ao contrário
das funções, as closures podem capturar valores do escopo em que são definidas.
Demonstraremos como esses recursos das closures permitem reutilizar código e
personalizar comportamentos.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-an-abstraction-of-behavior-with-closures"></a>
<a id="refactoring-using-functions"></a>
<a id="refactoring-with-closures-to-store-code"></a>
<a id="capturing-the-environment-with-closures"></a>

### Captura do ambiente

Primeiro, examinaremos como podemos usar closures para capturar valores do
ambiente em que são definidas para uso posterior. Considere o seguinte cenário:
de tempos em tempos, como promoção, nossa empresa de camisetas dá uma camiseta
exclusiva de edição limitada a alguém da nossa lista de e-mails. Quem está na
lista pode, se quiser, adicionar sua cor favorita ao perfil. Se a pessoa
escolhida para ganhar uma camiseta tiver definido sua cor favorita, receberá uma
camiseta dessa cor. Se não tiver especificado uma cor favorita, receberá uma
camiseta da cor que a empresa tiver em maior quantidade no momento.

Há muitas maneiras de implementar isso. Neste exemplo, usaremos um enum chamado
`ShirtColor` que tem as variantes `Red` e `Blue` (limitando o número de cores
disponíveis para simplificar). Representamos o estoque da empresa com uma struct
`Inventory` que tem um campo chamado `shirts` que contém um `Vec<ShirtColor>`
representando as cores das camisetas atualmente em estoque. O método `giveaway`
definido em `Inventory` recebe a preferência opcional de cor de quem ganhou a
camiseta e retorna a cor da camiseta que a pessoa receberá. A Listagem 13-1
mostra essa configuração.

<Listing number="13-1" file-name="src/main.rs" caption="Cenário da promoção da empresa de camisetas">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-01/src/main.rs}}
```

</Listing>

A loja `store` definida em `main` ainda tem duas camisetas azuis e uma vermelha
para distribuir nessa promoção de edição limitada. Chamamos o método `giveaway`
para um usuário com preferência por uma camiseta vermelha e para um usuário sem
nenhuma preferência.

Novamente, esse código poderia ser implementado de muitas maneiras e, aqui, para
nos concentrarmos nas closures, nos limitamos aos conceitos que você já
aprendeu, exceto no corpo do método `giveaway`, que usa uma closure. No método
`giveaway`, recebemos a preferência do usuário como parâmetro do tipo
`Option<ShirtColor>` e chamamos o método `unwrap_or_else` em `user_preference`.
O [método `unwrap_or_else` de `Option<T>`][unwrap-or-else]<!-- ignore --> é
definido pela biblioteca padrão. Ele recebe um argumento, uma closure sem
argumentos que retorna um valor `T` (o mesmo tipo armazenado na variante `Some`
do `Option<T>`, nesse caso `ShirtColor`). Se o `Option<T>` for a variante
`Some`, `unwrap_or_else` retornará o valor de dentro do `Some`. Se o `Option<T>`
for a variante `None`, `unwrap_or_else` chamará a closure e retornará o valor
retornado por ela.

Especificamos a expressão de closure `|| self.most_stocked()` como argumento de
`unwrap_or_else`. Essa closure não recebe parâmetros (se a closure tivesse
parâmetros, eles apareceriam entre as duas barras verticais). O corpo da closure
chama `self.most_stocked()`. Estamos definindo a closure aqui, e a implementação
de `unwrap_or_else` avaliará a closure mais tarde se o resultado for necessário.

A execução desse código imprime o seguinte:

```console
{{#include ../listings/ch13-functional-features/listing-13-01/output.txt}}
```

Um aspecto interessante aqui é que passamos uma closure que chama
`self.most_stocked()` na instância atual de `Inventory`. A biblioteca padrão não
precisou saber nada sobre os tipos `Inventory` ou `ShirtColor` que definimos nem
sobre a lógica que queremos usar nesse cenário. A closure captura uma referência
imutável a `self`, a instância de `Inventory`, e a passa junto com o código que
especificamos ao método `unwrap_or_else`. As funções, por sua vez, não conseguem
capturar seu ambiente dessa maneira.

<!-- Old headings. Do not remove or links may break. -->

<a id="closure-type-inference-and-annotation"></a>

### Inferência e anotação de tipos de closures

Há outras diferenças entre funções e closures. Geralmente, as closures não
exigem que você anote os tipos dos parâmetros ou do valor de retorno como as
funções `fn` exigem. As anotações de tipo são obrigatórias nas funções porque os
tipos fazem parte de uma interface explícita exposta aos usuários. Definir essa
interface de forma rígida é importante para garantir que todos estejam de acordo
quanto aos tipos de valores que uma função usa e retorna. Já as closures não são
usadas em uma interface exposta dessa forma. Elas são armazenadas em variáveis e
usadas sem que lhes demos nomes nem as exponhamos aos usuários da nossa
biblioteca.

As closures costumam ser curtas e relevantes apenas em um contexto restrito, e
não em qualquer cenário arbitrário. Dentro desses contextos limitados, o
compilador pode inferir os tipos dos parâmetros e o tipo de retorno, de modo
semelhante a como consegue inferir os tipos da maioria das variáveis (há casos
raros em que o compilador também precisa de anotações de tipo nas closures).

Assim como com as variáveis, podemos adicionar anotações de tipo se quisermos
tornar o código mais explícito e claro, ao custo de torná-lo mais verboso do que
o estritamente necessário. A anotação dos tipos de uma closure ficaria como na
definição mostrada na Listagem 13-2. Neste exemplo, definimos uma closure e a
armazenamos em uma variável em vez de defini-la no lugar em que a passamos como
argumento, como fizemos na Listagem 13-1.

<Listing number="13-2" file-name="src/main.rs" caption="Adição de anotações opcionais dos tipos do parâmetro e do valor de retorno na closure">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-02/src/main.rs:here}}
```

</Listing>

Com as anotações de tipo, a sintaxe das closures fica mais parecida com a das
funções. Aqui, para fins de comparação, definimos uma função que soma 1 ao seu
parâmetro e uma closure com o mesmo comportamento. Adicionamos alguns espaços
para alinhar as partes relevantes. Isso ilustra como a sintaxe das closures se
assemelha à das funções, exceto pelo uso das barras verticais e pela quantidade
de elementos opcionais na sintaxe:

```rust,ignore
fn  add_one_v1   (x: u32) -> u32 { x + 1 }
let add_one_v2 = |x: u32| -> u32 { x + 1 };
let add_one_v3 = |x|             { x + 1 };
let add_one_v4 = |x|               x + 1  ;
```

A primeira linha mostra a definição de uma função e a segunda mostra a definição
de uma closure com todas as anotações. Na terceira linha, removemos as anotações
de tipo da definição da closure. Na quarta linha, removemos as chaves, que são
opcionais porque o corpo da closure tem apenas uma expressão. Todas essas
definições são válidas e produzirão o mesmo comportamento quando chamadas. Para
que as linhas de `add_one_v3` e `add_one_v4` compilem, é preciso que as closures
sejam avaliadas, porque os tipos serão inferidos a partir de seu uso. Isso é
semelhante ao fato de `let v = Vec::new();` precisar de anotações de tipo ou da
inserção de valores de algum tipo no `Vec` para que o Rust consiga inferir o
tipo.

Para as definições de closures, o compilador inferirá um único tipo concreto
para cada parâmetro e para o valor de retorno. Por exemplo, a Listagem 13-3
mostra a definição de uma closure curta que apenas retorna o valor que recebe
como parâmetro. Essa closure não é muito útil fora do contexto deste exemplo.
Observe que não adicionamos nenhuma anotação de tipo à definição. Como não há
anotações de tipo, podemos chamar a closure com qualquer tipo, o que fizemos
aqui com `String` na primeira vez. Se depois tentarmos chamar `example_closure`
com um inteiro, receberemos um erro.

<Listing number="13-3" file-name="src/main.rs" caption="Tentativa de chamar com dois tipos diferentes uma closure cujos tipos são inferidos">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-03/src/main.rs:here}}
```

</Listing>

O compilador nos apresenta este erro:

```console
{{#include ../listings/ch13-functional-features/listing-13-03/output.txt}}
```

Na primeira vez que chamamos `example_closure` com o valor de `String`, o
compilador infere que o tipo de `x` e o tipo de retorno da closure são `String`.
Esses tipos ficam então fixados na closure em `example_closure`, e recebemos um
erro de tipo quando tentamos em seguida usar um tipo diferente com a mesma
closure.

### Capturing References or Moving Ownership

As closures podem capturar valores de seu ambiente de três maneiras, que
correspondem diretamente às três maneiras como uma função pode receber um
parâmetro: por empréstimo imutável, por empréstimo mutável e assumindo o
ownership. A closure decidirá qual delas usar com base no que o corpo da função
faz com os valores capturados.

Na Listagem 13-4, definimos uma closure que captura uma referência imutável ao
vetor chamado `list` porque só precisa de uma referência imutável para imprimir
o valor.

<Listing number="13-4" file-name="src/main.rs" caption="Definição e chamada de uma closure que captura uma referência imutável">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-04/src/main.rs}}
```

</Listing>

Esse exemplo também ilustra que uma variável pode ser vinculada à definição de
uma closure e que depois podemos chamar a closure usando o nome da variável e
parênteses, como se o nome da variável fosse o nome de uma função.

Como podemos ter várias referências imutáveis a `list` ao mesmo tempo, `list`
continua acessível ao código antes da definição da closure, depois da definição,
mas antes da chamada à closure, e depois da chamada à closure. Esse código
compila, é executado e imprime:

```console
{{#include ../listings/ch13-functional-features/listing-13-04/output.txt}}
```

A seguir, na Listagem 13-5, alteramos o corpo da closure para que adicione um
elemento ao vetor `list`. Agora a closure captura uma referência mutável.

<Listing number="13-5" file-name="src/main.rs" caption="Definição e chamada de uma closure que captura uma referência mutável">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-05/src/main.rs}}
```

</Listing>

Esse código compila, é executado e imprime:

```console
{{#include ../listings/ch13-functional-features/listing-13-05/output.txt}}
```

Observe que já não há um `println!` entre a definição e a chamada da closure
`borrows_mutably`. Quando `borrows_mutably` é definida, captura uma referência
mutável a `list`. Não voltamos a usar a closure depois de chamá-la, por isso o
empréstimo mutável termina. Entre a definição da closure e a chamada à closure,
não é permitido um empréstimo imutável para impressão, pois nenhum outro
empréstimo é permitido quando há um empréstimo mutável. Experimente adicionar um
`println!` ali para ver qual mensagem de erro você recebe!

Se quiser forçar a closure a assumir o ownership dos valores que usa do
ambiente, mesmo que o corpo da closure não precise estritamente do ownership,
você pode usar a palavra-chave `move` antes da lista de parâmetros.

Essa técnica é útil principalmente ao passar uma closure para uma nova thread,
para mover os dados de modo que pertençam à nova thread. Discutiremos as threads
e os motivos para usá-las em detalhes no Capítulo 16, quando falarmos sobre
concorrência, mas, por enquanto, vamos explorar brevemente a criação de uma nova
thread com uma closure que precisa da palavra-chave `move`. A Listagem 13-6
mostra a Listagem 13-4 modificada para imprimir o vetor em uma nova thread em
vez de na thread principal.

<Listing number="13-6" file-name="src/main.rs" caption="Uso de `move` para forçar a closure da thread a assumir o ownership de `list`">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-06/src/main.rs}}
```

</Listing>

Criamos uma nova thread, passando como argumento uma closure para ela executar.
O corpo da closure imprime a lista. Na Listagem 13-4, a closure capturava `list`
apenas por meio de uma referência imutável porque esse é o nível mínimo de
acesso a `list` necessário para imprimi-la. Neste exemplo, embora o corpo da
closure ainda precise apenas de uma referência imutável, precisamos especificar
que `list` deve ser movida para dentro da closure colocando a palavra-chave
`move` no início da definição da closure. Se a thread principal realizasse mais
operações antes de chamar `join` na nova thread, a nova thread poderia terminar
antes que o restante da thread principal terminasse, ou a thread principal
poderia terminar primeiro. Se a thread principal mantivesse o ownership de
`list`, mas terminasse antes da nova thread e descartasse `list`, a referência
imutável na thread seria inválida. Por isso, o compilador exige que `list` seja
movida para a closure fornecida à nova thread para que a referência seja válida.
Experimente remover a palavra-chave `move` ou usar `list` na thread principal
depois da definição da closure para ver quais erros do compilador você recebe!

<!-- Old headings. Do not remove or links may break. -->

<a id="storing-closures-using-generic-parameters-and-the-fn-traits"></a>
<a id="limitations-of-the-cacher-implementation"></a>
<a id="moving-captured-values-out-of-the-closure-and-the-fn-traits"></a>
<a id="moving-captured-values-out-of-closures-and-the-fn-traits"></a>

### Moving Captured Values Out of Closures

Depois que uma closure captura uma referência ou o ownership de um valor do
ambiente em que é definida (afetando assim o que é movido _para dentro_ da
closure, se algo for movido), o código no corpo da closure define o que acontece
com as referências ou os valores quando a closure é avaliada mais tarde
(afetando assim o que é movido _para fora_ da closure, se algo for movido).

O corpo de uma closure pode fazer qualquer uma das seguintes coisas: mover um
valor capturado para fora da closure, modificar o valor capturado, não mover nem
modificar o valor ou, para começar, não capturar nada do ambiente.

A forma como uma closure captura e trata valores do ambiente afeta quais traits
ela implementa, e é por meio de traits que as funções e structs podem
especificar que tipos de closures podem usar. As closures implementarão
automaticamente uma, duas ou todas as três traits `Fn` a seguir, de forma
cumulativa, dependendo de como o corpo da closure tratar os valores:

* `FnOnce` se aplica a closures que podem ser chamadas uma vez. Todas as
  closures implementam pelo menos essa trait porque todas podem ser chamadas.
  Uma closure que move valores capturados para fora de seu corpo implementará
  apenas `FnOnce` e nenhuma das outras traits `Fn` porque só pode ser chamada
  uma vez.
* `FnMut` se aplica a closures que não movem valores capturados para fora de seu
  corpo, mas que podem modificar os valores capturados. Essas closures podem ser
  chamadas mais de uma vez.
* `Fn` se aplica a closures que não movem valores capturados para fora de seu
  corpo nem modificam valores capturados, bem como a closures que não capturam
  nada de seu ambiente. Essas closures podem ser chamadas mais de uma vez sem
  modificar seu ambiente, o que é importante em casos como o de chamar uma
  closure várias vezes de forma concorrente.

Vamos examinar a definição do método `unwrap_or_else` de `Option<T>` que usamos
na Listagem 13-1:

```rust,ignore
impl<T> Option<T> {
    pub fn unwrap_or_else<F>(self, f: F) -> T
    where
        F: FnOnce() -> T
    {
        match self {
            Some(x) => x,
            None => f(),
        }
    }
}
```

Lembre-se de que `T` é o tipo genérico que representa o tipo do valor na
variante `Some` de um `Option`. Esse tipo `T` também é o tipo de retorno da
função `unwrap_or_else`. Um código que chame `unwrap_or_else` em um
`Option<String>`, por exemplo, receberá uma `String`.

Em seguida, observe que a função `unwrap_or_else` tem o parâmetro de tipo
genérico adicional `F`. O tipo `F` é o tipo do parâmetro chamado `f`, que é a
closure que fornecemos ao chamar `unwrap_or_else`.

O limite de trait especificado no tipo genérico `F` é `FnOnce() -> T`, o que
significa que deve ser possível chamar `F` uma vez, sem argumentos, e obter como
retorno um `T`. Usar `FnOnce` no limite de trait expressa a restrição de que
`unwrap_or_else` não chamará `f` mais de uma vez. No corpo de `unwrap_or_else`,
podemos ver que, se o `Option` for `Some`, `f` não será chamada. Se o `Option`
for `None`, `f` será chamada uma vez. Como todas as closures implementam
`FnOnce`, `unwrap_or_else` aceita os três tipos de closure e tem a maior
flexibilidade possível.

> Note: Se o que queremos fazer não exigir a captura de um valor do ambiente,
> podemos usar o nome de uma função em vez de uma closure onde precisarmos
> de algo que implemente uma das traits `Fn`. Por exemplo, em um valor de
> `Option<Vec<T>>`, poderíamos chamar `unwrap_or_else(Vec::new)` para
> obter um novo vetor vazio se o valor fosse `None`. O compilador
> implementa automaticamente as traits `Fn` que se aplicam à definição de
> uma função.

Agora vamos examinar o método `sort_by_key` da biblioteca padrão, definido em
slices, para ver como ele difere de `unwrap_or_else` e por que `sort_by_key` usa
`FnMut` em vez de `FnOnce` como limite de trait. A closure recebe um argumento
na forma de uma referência ao item atual do slice que está sendo considerado e
retorna um valor de tipo `K` que pode ser ordenado. Essa função é útil quando
você quer ordenar um slice por um atributo específico de cada item. Na Listagem
13-7, temos uma lista de instâncias de `Rectangle` e usamos `sort_by_key` para
ordená-las pelo atributo `width`, do menor para o maior.

<Listing number="13-7" file-name="src/main.rs" caption="Uso de `sort_by_key` para ordenar retângulos por largura">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-07/src/main.rs}}
```

</Listing>

Esse código imprime:

```console
{{#include ../listings/ch13-functional-features/listing-13-07/output.txt}}
```

O motivo pelo qual `sort_by_key` é definido para receber uma closure `FnMut` é
que ele chama a closure várias vezes, uma para cada item do slice. A closure
`|r|
r.width` não captura nem modifica nada de seu ambiente, tampouco move algo para
fora dele, portanto satisfaz os requisitos do limite de trait.

Já a Listagem 13-8 mostra um exemplo de uma closure que implementa apenas a
trait `FnOnce` porque move um valor para fora do ambiente. O compilador não nos
deixará usar essa closure com `sort_by_key`.

<Listing number="13-8" file-name="src/main.rs" caption="Tentativa de usar uma closure `FnOnce` com `sort_by_key`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-08/src/main.rs}}
```

</Listing>

Essa é uma maneira artificial e complicada (que não funciona) de tentar contar
quantas vezes `sort_by_key` chama a closure ao ordenar `list`. Esse código tenta
fazer a contagem inserindo `value`, uma `String` do ambiente da closure, no
vetor `sort_operations`. A closure captura `value` e depois move `value` para
fora da closure ao transferir o ownership de `value` para o vetor
`sort_operations`. Essa closure pode ser chamada uma vez. Tentar chamá-la uma
segunda vez não funcionaria, porque `value` já não estaria no ambiente para ser
inserida novamente em `sort_operations`! Por isso, essa closure só implementa
`FnOnce`. Quando tentamos compilar esse código, recebemos este erro que informa
que não é possível mover `value` para fora da closure porque ela deve
implementar `FnMut`:

```console
{{#include ../listings/ch13-functional-features/listing-13-08/output.txt}}
```

O erro aponta para a linha no corpo da closure que move `value` para fora do
ambiente. Para corrigir isso, precisamos alterar o corpo da closure para que não
mova valores para fora do ambiente. Manter um contador no ambiente e incrementar
seu valor no corpo da closure é uma maneira mais direta de contar quantas vezes
a closure é chamada. A closure da Listagem 13-9 funciona com `sort_by_key`
porque captura apenas uma referência mutável ao contador `num_sort_operations`
e, portanto, pode ser chamada mais de uma vez.

<Listing number="13-9" file-name="src/main.rs" caption="É permitido usar uma closure `FnMut` com `sort_by_key`.">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-09/src/main.rs}}
```

</Listing>

As traits `Fn` são importantes ao definir ou usar funções ou tipos que fazem uso
de closures. Na próxima seção, discutiremos os iteradores. Muitos métodos de
iteradores recebem closures como argumentos, portanto tenha em mente esses
detalhes sobre closures à medida que avançarmos!

[unwrap-or-else]: ../std/option/enum.Option.html#method.unwrap_or_else
