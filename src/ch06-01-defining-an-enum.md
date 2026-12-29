## Definição de um enum

Enquanto as structs oferecem uma maneira de agrupar campos e dados relacionados,
como um `Rectangle` com seus campos `width` e `height`, os enums oferecem uma
maneira de dizer que um valor é um dentre um conjunto de valores possíveis. Por
exemplo, talvez queiramos dizer que `Rectangle` é uma das formas possíveis em um
conjunto que também inclui `Circle` e `Triangle`. Para isso, o Rust permite
codificar essas possibilidades como um enum.

Vamos examinar uma situação que talvez queiramos expressar em código e ver por
que os enums são úteis e mais apropriados que as structs nesse caso. Suponha que
precisemos trabalhar com endereços IP. Atualmente, usam-se dois padrões
principais para endereços IP: a versão quatro e a versão seis. Como essas são as
únicas possibilidades de endereço IP com que nosso programa se deparará, podemos
_enumerar_ todas as variantes possíveis, daí o nome enumeração.

Qualquer endereço IP pode ser da versão quatro ou da versão seis, mas não de
ambas ao mesmo tempo. Essa propriedade dos endereços IP torna adequada a
estrutura de dados enum, pois o valor de um enum só pode ser uma de suas
variantes. Tanto os endereços da versão quatro quanto os da versão seis
continuam sendo, fundamentalmente, endereços IP, portanto devem ser tratados
como o mesmo tipo quando o código lida com situações que se aplicam a qualquer
espécie de endereço IP.

Podemos expressar esse conceito em código definindo uma enumeração `IpAddrKind`
e listando as possibilidades para um endereço IP, `V4` e `V6`. Essas são as
variantes do enum:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:def}}
```

Agora `IpAddrKind` é um tipo de dado personalizado que podemos usar em outros
lugares do código.

### Enum Values

Podemos criar instâncias de cada uma das duas variantes de `IpAddrKind` assim:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:instance}}
```

Observe que as variantes do enum ficam no espaço de nomes de seu identificador,
e usamos dois sinais de dois-pontos para separar os dois. Isso é útil porque
agora os valores `IpAddrKind::V4` e `IpAddrKind::V6` são do mesmo tipo:
`IpAddrKind`. Podemos então, por exemplo, definir uma função que receba qualquer
`IpAddrKind`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:fn}}
```

E podemos chamar essa função com qualquer uma das variantes:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:fn_call}}
```

Usar enums tem ainda mais vantagens. Pensando um pouco mais sobre nosso tipo de
endereço IP, no momento não temos uma forma de armazenar os _dados_ do endereço
IP em si. Sabemos apenas de que _espécie_ ele é. Como você acabou de aprender
sobre structs no Capítulo 5, talvez tenha vontade de resolver esse problema com
structs, como mostra a Listagem 6-1.

<Listing number="6-1" caption="Armazenamento dos dados e da variante de `IpAddrKind` de um endereço IP usando uma `struct`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-01/src/main.rs:here}}
```

</Listing>

Aqui, definimos uma struct `IpAddr` com dois campos: um campo `kind` do tipo
`IpAddrKind` (o enum que definimos anteriormente) e um campo `address` do tipo
`String`. Temos duas instâncias dessa struct. A primeira é `home`, que tem o
valor `IpAddrKind::V4` no campo `kind` e os dados de endereço associados
`127.0.0.1`. A segunda instância é `loopback`. Ela tem a outra variante de
`IpAddrKind` como valor de `kind`, `V6`, e tem o endereço `::1` associado a ela.
Usamos uma struct para agrupar os valores de `kind` e `address`, de modo que
agora a variante está associada ao valor.

No entanto, é mais conciso representar o mesmo conceito usando apenas um enum:
em vez de colocar um enum dentro de uma struct, podemos colocar os dados
diretamente em cada variante do enum. Esta nova definição do enum `IpAddr` diz
que ambas as variantes, `V4` e `V6`, terão valores de `String` associados:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-02-enum-with-data/src/main.rs:here}}
```

Associamos os dados diretamente a cada variante do enum, portanto não é preciso
ter uma struct adicional. Aqui também fica mais fácil ver outro detalhe do
funcionamento dos enums: o nome de cada variante de enum que definimos também se
torna uma função que constrói uma instância do enum. Ou seja, `IpAddr::V4()` é
uma chamada de função que recebe um argumento do tipo `String` e retorna uma
instância do tipo `IpAddr`. A definição do enum resulta automaticamente na
definição dessa função construtora.

Há outra vantagem em usar um enum em vez de uma struct: cada variante pode ter
tipos e quantidades diferentes de dados associados. Os endereços IP da versão
quatro sempre terão quatro componentes numéricos com valores entre 0 e 255. Se
quiséssemos armazenar os endereços `V4` como quatro valores `u8`, mas continuar
expressando os endereços `V6` como um único valor `String`, não conseguiríamos
fazer isso com uma struct. Os enums lidam com esse caso com facilidade:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-03-variants-with-different-data/src/main.rs:here}}
```

Mostramos várias formas de definir estruturas de dados para armazenar endereços
IP das versões quatro e seis. No entanto, a necessidade de armazenar endereços
IP e codificar de que espécie são é tão comum que [a biblioteca padrão tem uma
definição que podemos usar!][IpAddr]<!-- ignore --> Vamos ver como a biblioteca
padrão define `IpAddr`. Ela tem exatamente o enum e as variantes que definimos e
usamos, mas incorpora os dados do endereço nas variantes na forma de duas
structs distintas, definidas de maneira diferente para cada variante:

```rust
struct Ipv4Addr {
    // --snip--
}

struct Ipv6Addr {
    // --snip--
}

enum IpAddr {
    V4(Ipv4Addr),
    V6(Ipv6Addr),
}
```

Esse código ilustra que é possível colocar qualquer espécie de dado dentro de
uma variante de enum: strings, tipos numéricos ou structs, por exemplo. Você
pode até incluir outro enum! Além disso, os tipos da biblioteca padrão muitas
vezes não são muito mais complicados do que os que você mesmo poderia elaborar.

Observe que, embora a biblioteca padrão contenha uma definição de `IpAddr`,
ainda podemos criar e usar nossa própria definição sem conflitos porque não
trouxemos a definição da biblioteca padrão para o nosso escopo. Falaremos mais
sobre como trazer tipos para o escopo no Capítulo 7.

Vamos examinar outro exemplo de enum na Listagem 6-2: este tem uma grande
variedade de tipos incorporados às variantes.

<Listing number="6-2" caption="Um enum `Message` cujas variantes armazenam diferentes quantidades e tipos de valores">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-02/src/main.rs:here}}
```

</Listing>

Esse enum tem quatro variantes com tipos diferentes:

- `Quit`: Não tem nenhum dado associado
- `Move`: Tem campos nomeados, como uma struct
- `Write`: Inclui uma única `String`
- `ChangeColor`: Inclui três valores `i32`

Definir um enum com variantes como as da Listagem 6-2 é semelhante a definir
diferentes tipos de structs, com a diferença de que o enum não usa a
palavra-chave `struct` e todas as variantes ficam agrupadas sob o tipo
`Message`. As structs a seguir poderiam armazenar os mesmos dados que as
variantes do enum anterior:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-04-structs-similar-to-message-enum/src/main.rs:here}}
```

Mas, se usássemos as diferentes structs, cada qual com seu próprio tipo, não
conseguiríamos definir uma função que recebesse qualquer um desses tipos de
mensagem com a mesma facilidade que teríamos com o enum `Message` definido na
Listagem 6-2, que é um único tipo.

Há mais uma semelhança entre enums e structs: assim como podemos definir métodos
em structs usando `impl`, também podemos definir métodos em enums. Veja um
método chamado `call` que poderíamos definir no nosso enum `Message`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-05-methods-on-enums/src/main.rs:here}}
```

O corpo do método usaria `self` para obter o valor no qual chamamos o método.
Neste exemplo, criamos uma variável `m` com o valor
`Message::Write(String::from("hello"))`, e esse será o valor de `self` no corpo
do método `call` quando `m.call()` for executado.

Vamos examinar outro enum muito comum e útil da biblioteca padrão: `Option`.

<!-- Old headings. Do not remove or links may break. -->

<a id="the-option-enum-and-its-advantages-over-null-values"></a>

### O enum `Option`

Esta seção apresenta um estudo de caso de `Option`, outro enum definido pela
biblioteca padrão. O tipo `Option` codifica o cenário muito comum em que um
valor pode ser algo ou pode ser nada.

Por exemplo, se você solicitar o primeiro item de uma lista não vazia, obterá um
valor. Se solicitar o primeiro item de uma lista vazia, não obterá nada.
Expressar esse conceito em termos do sistema de tipos significa que o compilador
pode verificar se você tratou todos os casos que deveria tratar. Essa
funcionalidade pode evitar erros extremamente comuns em outras linguagens de
programação.

Ao projetar uma linguagem de programação, é comum pensar nos recursos que serão
incluídos, mas os recursos excluídos também são importantes. O Rust não tem o
recurso null presente em muitas outras linguagens. _Null_ é um valor que
significa que não há valor ali. Em linguagens com null, as variáveis sempre
podem estar em um de dois estados: nulo ou não nulo.

Em sua apresentação de 2009 “Null References: The Billion Dollar Mistake”, Tony
Hoare, o inventor do null, disse o seguinte:

> Chamo isso de meu erro de um bilhão de dólares. Na época, eu estava projetando
> o primeiro sistema de tipos abrangente para referências em uma linguagem
> orientada a objetos. Meu objetivo era assegurar que todo uso de referências
> fosse absolutamente seguro, com a verificação realizada automaticamente pelo
> compilador. Mas não resisti à tentação de incluir uma referência nula,
> simplesmente porque era muito fácil de implementar. Isso levou a inúmeros
> erros, vulnerabilidades e falhas de sistemas que provavelmente causaram o
> equivalente a um bilhão de dólares em sofrimento e prejuízos nos últimos
> quarenta anos.

O problema dos valores nulos é que, se você tentar usar um valor nulo como se
não fosse nulo, receberá algum tipo de erro. Como essa propriedade de ser nulo
ou não nulo está por toda parte, é extremamente fácil cometer esse tipo de erro.

No entanto, o conceito que null procura expressar continua sendo útil: um nulo é
um valor que, por algum motivo, está inválido ou ausente no momento.

Na verdade, o problema está na implementação específica, e não no conceito. Por
isso, o Rust não tem valores nulos, mas tem um enum capaz de codificar o
conceito de presença ou ausência de um valor. Esse enum é `Option<T>`, e a
[biblioteca padrão o define][option]<!-- ignore --> da seguinte maneira:

```rust
enum Option<T> {
    None,
    Some(T),
}
```

O enum `Option<T>` é tão útil que está até incluído no prelude. Você não precisa
trazê-lo explicitamente para o escopo. Suas variantes também estão incluídas no
prelude: você pode usar `Some` e `None` diretamente, sem o prefixo `Option::`. O
enum `Option<T>` continua sendo apenas um enum comum, e `Some(T)` e `None`
continuam sendo variantes do tipo `Option<T>`.

A sintaxe `<T>` é um recurso do Rust de que ainda não falamos. Trata-se de um
parâmetro de tipo genérico, e abordaremos os genéricos em mais detalhes no
Capítulo 10. Por enquanto, basta saber que `<T>` significa que a variante `Some`
do enum `Option` pode conter um dado de qualquer tipo e que cada tipo concreto
usado no lugar de `T` torna o tipo `Option<T>` como um todo um tipo diferente.
Veja alguns exemplos do uso de valores de `Option` para armazenar tipos
numéricos e tipos de caractere:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-06-option-examples/src/main.rs:here}}
```

O tipo de `some_number` é `Option<i32>`. O tipo de `some_char` é `Option<char>`,
que é um tipo diferente. O Rust consegue inferir esses tipos porque
especificamos um valor dentro da variante `Some`. Para `absent_number`, o Rust
exige que anotemos o tipo completo de `Option`: o compilador não consegue
inferir o tipo que a variante `Some` correspondente conterá olhando apenas para
um valor `None`. Aqui, informamos ao Rust que queremos que `absent_number` seja
do tipo `Option<i32>`.

Quando temos um valor `Some`, sabemos que há um valor presente e que ele está
contido em `Some`. Quando temos um valor `None`, em certo sentido isso significa
o mesmo que null: não temos um valor válido. Então, por que ter `Option<T>` é
melhor do que ter null?

Em resumo, como `Option<T>` e `T` (em que `T` pode ser qualquer tipo) são tipos
diferentes, o compilador não nos permite usar um valor `Option<T>` como se fosse
com certeza um valor válido. Por exemplo, este código não compilará porque tenta
somar um `i8` a um `Option<i8>`:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-07-cant-use-option-directly/src/main.rs:here}}
```

Se executarmos esse código, receberemos uma mensagem de erro como esta:

```console
{{#include ../listings/ch06-enums-and-pattern-matching/no-listing-07-cant-use-option-directly/output.txt}}
```

E que mensagem! Na prática, essa mensagem de erro significa que o Rust não sabe
como somar um `i8` e um `Option<i8>` porque são tipos diferentes. Quando temos
um valor de um tipo como `i8` em Rust, o compilador garante que sempre teremos
um valor válido. Podemos prosseguir com confiança sem precisar verificar se o
valor é nulo antes de usá-lo. Somente quando temos um `Option<i8>` (ou qualquer
que seja o tipo de valor com que estamos trabalhando) precisamos nos preocupar
com a possibilidade de não haver um valor, e o compilador garantirá que tratemos
esse caso antes de usar o valor.

Em outras palavras, você precisa converter um `Option<T>` em um `T` antes de
poder realizar operações de `T` com ele. Em geral, isso ajuda a detectar um dos
problemas mais comuns com null: presumir que algo não é nulo quando, na verdade,
é.

Eliminar o risco de presumir incorretamente que um valor não é nulo ajuda você a
ter mais confiança no código. Para ter um valor que possa ser nulo, você deve
optar explicitamente por essa possibilidade definindo o tipo desse valor como
`Option<T>`. Depois, ao usar esse valor, é obrigatório tratar explicitamente o
caso em que ele é nulo. Em todos os lugares em que um valor tem um tipo que não
é `Option<T>`, você _pode_ presumir com segurança que o valor não é nulo. Essa
foi uma decisão deliberada no projeto do Rust para limitar a presença
generalizada de null e aumentar a segurança do código Rust.

Então, como extrair o valor de tipo `T` de uma variante `Some` quando você tem
um valor do tipo `Option<T>`, para poder usar esse valor? O enum `Option<T>` tem
muitos métodos úteis em diversas situações. Você pode conhecê-los na
[documentação][docs]<!-- ignore -->. Familiarizar-se com os métodos de
`Option<T>` será extremamente útil em sua jornada com o Rust.

Em geral, para usar um valor `Option<T>`, é preciso ter código que trate cada
variante. Queremos que um trecho de código seja executado somente quando
tivermos um valor `Some(T)`, e esse código pode usar o `T` interno. Queremos que
outro trecho de código seja executado somente se tivermos um valor `None`, e
esse código não tem um valor `T` disponível. A expressão `match` é uma
construção de controle de fluxo que faz exatamente isso quando usada com enums:
executa códigos diferentes dependendo da variante do enum que recebe, e esse
código pode usar os dados contidos no valor correspondente.

[IpAddr]: ../std/net/enum.IpAddr.html
[option]: ../std/option/enum.Option.html
[docs]: ../std/option/enum.Option.html
