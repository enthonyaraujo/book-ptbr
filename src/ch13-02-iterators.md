## Processamento de uma série de itens com iteradores

O padrão iterador permite realizar uma tarefa sobre uma sequência de itens, um
de cada vez. Um iterador é responsável pela lógica de percorrer cada item e
determinar quando a sequência terminou. Ao usar iteradores, você não precisa
reimplementar essa lógica por conta própria.

Em Rust, os iteradores são _preguiçosos_, o que significa que não têm efeito até
que você chame métodos que consumam o iterador até esgotá-lo. Por exemplo, o
código da Listagem 13-10 cria um iterador sobre os itens do vetor `v1` chamando
o método `iter` definido em `Vec<T>`. Esse código por si só não faz nada de
útil.

<Listing number="13-10" file-name="src/main.rs" caption="Criação de um iterador">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-10/src/main.rs:here}}
```

</Listing>

O iterador é armazenado na variável `v1_iter`. Depois de criar um iterador,
podemos usá-lo de várias maneiras. Na Listagem 3-5, iteramos sobre um array
usando um laço `for` para executar um trecho de código em cada um de seus itens.
Internamente, isso criou e depois consumiu um iterador de forma implícita, mas
até agora não entramos nos detalhes de como isso funciona.

No exemplo da Listagem 13-11, separamos a criação do iterador de seu uso no laço
`for`. Quando o laço `for` é chamado usando o iterador em `v1_iter`, cada
elemento do iterador é usado em uma iteração do laço, que imprime cada valor.

<Listing number="13-11" file-name="src/main.rs" caption="Uso de um iterador em um laço `for`">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-11/src/main.rs:here}}
```

</Listing>

Em linguagens cujas bibliotecas padrão não fornecem iteradores, você
provavelmente escreveria essa mesma funcionalidade inicializando uma variável
com o índice 0, usando essa variável para indexar o vetor e obter um valor e
incrementando o valor da variável em um laço até atingir o número total de itens
no vetor.

Os iteradores cuidam de toda essa lógica para você, reduzindo a quantidade de
código repetitivo em que você poderia cometer erros. Os iteradores dão mais
flexibilidade para usar a mesma lógica com muitos tipos diferentes de
sequências, não apenas com estruturas de dados que podem ser indexadas, como os
vetores. Vamos examinar como os iteradores fazem isso.

### The `Iterator` Trait and the `next` Method

Todos os iteradores implementam uma trait chamada `Iterator`, definida na
biblioteca padrão. A definição da trait é assim:

```rust
pub trait Iterator {
    type Item;

    fn next(&mut self) -> Option<Self::Item>;

    // methods with default implementations elided
}
```

Observe que essa definição usa alguns elementos novos de sintaxe, `type Item` e
`Self::Item`, que definem um tipo associado a essa trait. Falaremos em
profundidade sobre tipos associados no Capítulo 20. Por enquanto, você só
precisa saber que esse código diz que implementar a trait `Iterator` exige que
você também defina um tipo `Item` e que esse tipo `Item` é usado no tipo de
retorno do método `next`. Em outras palavras, o tipo `Item` será o tipo
retornado pelo iterador.

A trait `Iterator` exige que quem a implementa defina apenas um método, o método
`next`, que retorna um item do iterador de cada vez, envolvido em `Some`, e,
quando a iteração termina, retorna `None`.

Podemos chamar o método `next` diretamente nos iteradores. A Listagem 13-12
demonstra quais valores são retornados por chamadas repetidas a `next` no
iterador criado a partir do vetor.

<Listing number="13-12" file-name="src/lib.rs" caption="Chamada ao método `next` em um iterador">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-12/src/lib.rs:here}}
```

</Listing>

Observe que precisamos tornar `v1_iter` mutável. Chamar o método `next` em um
iterador altera o estado interno que o iterador usa para acompanhar sua posição
na sequência. Em outras palavras, esse código _consome_, ou esgota, o iterador.
Cada chamada a `next` consome um item do iterador. Não precisamos tornar
`v1_iter` mutável quando usamos um laço `for` porque o laço assumiu o ownership
de `v1_iter` e o tornou mutável nos bastidores.

Observe também que os valores que obtemos das chamadas a `next` são referências
imutáveis aos valores do vetor. O método `iter` produz um iterador sobre
referências imutáveis. Se quisermos criar um iterador que assuma o ownership de
`v1` e retorne os valores com seu ownership, podemos chamar `into_iter` em vez
de `iter`. De maneira semelhante, se quisermos iterar sobre referências
mutáveis, podemos chamar `iter_mut` em vez de `iter`.

### Métodos que consomem o iterador

A trait `Iterator` tem vários métodos diferentes com implementações padrão
fornecidas pela biblioteca padrão. Você pode conhecer esses métodos consultando
a documentação da API da biblioteca padrão para a trait `Iterator`. Alguns
desses métodos chamam o método `next` em sua definição, e é por isso que você
precisa implementar o método `next` ao implementar a trait `Iterator`.

Os métodos que chamam `next` são chamados de _adaptadores consumidores_ porque
chamá-los esgota o iterador. Um exemplo é o método `sum`, que assume o ownership
do iterador e percorre os itens chamando `next` repetidamente, consumindo assim
o iterador. À medida que percorre os itens, soma cada um deles a um total
acumulado e retorna o total quando a iteração termina. A Listagem 13-13 contém
um teste que ilustra um uso do método `sum`.

<Listing number="13-13" file-name="src/lib.rs" caption="Chamada ao método `sum` para obter o total de todos os itens do iterador">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-13/src/lib.rs:here}}
```

</Listing>

Não podemos usar `v1_iter` após a chamada a `sum`, porque `sum` assume o
ownership do iterador no qual o chamamos.

### Métodos que produzem outros iteradores

_Adaptadores de iteradores_ são métodos definidos na trait `Iterator` que não
consomem o iterador. Em vez disso, produzem iteradores diferentes alterando
algum aspecto do iterador original.

A Listagem 13-14 mostra um exemplo de chamada ao método adaptador de iteradores
`map`, que recebe uma closure para chamar em cada item à medida que os itens são
percorridos. O método `map` retorna um novo iterador que produz os itens
modificados. Aqui, a closure cria um novo iterador em que cada item do vetor
será incrementado em 1.

<Listing number="13-14" file-name="src/main.rs" caption="Chamada ao adaptador de iteradores `map` para criar um novo iterador">

```rust,not_desired_behavior
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-14/src/main.rs:here}}
```

</Listing>

No entanto, esse código produz um aviso:

```console
{{#include ../listings/ch13-functional-features/listing-13-14/output.txt}}
```

O código da Listagem 13-14 não faz nada. A closure que especificamos nunca é
chamada. O aviso nos lembra do motivo: os adaptadores de iteradores são
preguiçosos, e precisamos consumir o iterador aqui.

Para resolver o aviso e consumir o iterador, usaremos o método `collect`, que
usamos com `env::args` na Listagem 12-1. Esse método consome o iterador e reúne
os valores resultantes em um tipo de dados de coleção.

Na Listagem 13-15, reunimos em um vetor os resultados de percorrer o iterador
retornado pela chamada a `map`. Ao final, esse vetor conterá cada item do vetor
original incrementado em 1.

<Listing number="13-15" file-name="src/main.rs" caption="Chamada ao método `map` para criar um novo iterador e, em seguida, ao método `collect` para consumir o novo iterador e criar um vetor">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-15/src/main.rs:here}}
```

</Listing>

Como `map` recebe uma closure, podemos especificar qualquer operação que
queiramos realizar em cada item. Esse é um ótimo exemplo de como as closures
permitem personalizar um comportamento e, ao mesmo tempo, reutilizar o
comportamento de iteração que a trait `Iterator` fornece.

Você pode encadear várias chamadas a adaptadores de iteradores para realizar
ações complexas de forma legível. Mas, como todos os iteradores são preguiçosos,
é preciso chamar um dos métodos adaptadores consumidores para obter resultados
das chamadas aos adaptadores de iteradores.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-closures-that-capture-their-environment"></a>

### Closures que capturam seu ambiente

Muitos adaptadores de iteradores recebem closures como argumentos, e é comum que
as closures que especificamos como argumentos dos adaptadores de iteradores
capturem seu ambiente.

Neste exemplo, usaremos o método `filter`, que recebe uma closure. A closure
recebe um item do iterador e retorna um `bool`. Se a closure retornar `true`, o
valor será incluído no iterador produzido por `filter`. Se a closure retornar
`false`, o valor não será incluído.

Na Listagem 13-16, usamos `filter` com uma closure que captura a variável
`shoe_size` de seu ambiente para iterar sobre uma coleção de instâncias da
struct `Shoe`. O resultado incluirá apenas os sapatos do tamanho especificado.

<Listing number="13-16" file-name="src/lib.rs" caption="Uso do método `filter` com uma closure que captura `shoe_size`">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-16/src/lib.rs}}
```

</Listing>

A função `shoes_in_size` recebe como parâmetros um vetor de sapatos, do qual
assume o ownership, e um tamanho de sapato. Ela retorna um vetor que contém
apenas sapatos do tamanho especificado.

No corpo de `shoes_in_size`, chamamos `into_iter` para criar um iterador que
assume o ownership do vetor. Em seguida, chamamos `filter` para adaptar esse
iterador a um novo iterador que contém apenas os elementos para os quais a
closure retorna `true`.

A closure captura o parâmetro `shoe_size` do ambiente e compara o valor com o
tamanho de cada sapato, mantendo apenas os sapatos do tamanho especificado. Por
fim, chamar `collect` reúne os valores retornados pelo iterador adaptado em um
vetor que é retornado pela função.

O teste mostra que, quando chamamos `shoes_in_size`, recebemos de volta apenas
sapatos que têm o mesmo tamanho que o valor que especificamos.
