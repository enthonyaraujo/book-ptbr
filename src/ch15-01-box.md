## Uso de `Box<T>` para apontar para dados no heap

O ponteiro inteligente mais simples é um box, cujo tipo se escreve `Box<T>`. Os
_boxes_ permitem armazenar dados no heap em vez de na pilha. O que permanece na
pilha é o ponteiro para os dados no heap. Consulte o Capítulo 4 para rever a
diferença entre a pilha e o heap.

Os boxes não têm custo adicional de desempenho além do de armazenar seus dados
no heap em vez de na pilha. Mas também não têm muitos recursos extras. Você os
usará com mais frequência nestas situações:

- Quando tiver um tipo cujo tamanho não possa ser conhecido em tempo de
  compilação e quiser usar um valor desse tipo em um contexto que exija um
  tamanho exato
- Quando tiver uma grande quantidade de dados e quiser transferir o ownership,
  mas garantir que os dados não sejam copiados ao fazer isso
- Quando quiser ser proprietário de um valor e só lhe importar que o tipo desse
  valor implemente determinada trait, em vez de ser um tipo específico

Demonstraremos a primeira situação em [“Como viabilizar tipos recursivos com
boxes”](#enabling-recursive-types-with-boxes)<!-- ignore -->. No segundo caso,
transferir o ownership de uma grande quantidade de dados pode levar muito tempo
porque os dados são copiados de um lugar para outro na pilha. Para melhorar o
desempenho nessa situação, podemos armazenar essa grande quantidade de dados no
heap em um box. Assim, apenas a pequena quantidade de dados do ponteiro é
copiada de um lugar para outro na pilha, enquanto os dados aos quais ele se
refere permanecem em um único lugar no heap. O terceiro caso é conhecido como
_objeto de trait_, e a seção [“Uso de objetos de trait para abstrair o
comportamento compartilhado”][trait-objects]<!-- ignore --> do Capítulo 18 é
dedicada a esse assunto. Portanto, você voltará a aplicar nessa seção o que
aprender aqui!

<!-- Old headings. Do not remove or links may break. -->

<a id="using-boxt-to-store-data-on-the-heap"></a>

### Armazenamento de dados no heap

Antes de discutirmos o caso de uso de `Box<T>` para armazenamento no heap,
veremos a sintaxe e como interagir com valores armazenados dentro de um
`Box<T>`.

A Listagem 15-1 mostra como usar um box para armazenar um valor `i32` no heap.

<Listing number="15-1" file-name="src/main.rs" caption="Armazenamento de um valor `i32` no heap com um box">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-01/src/main.rs}}
```

</Listing>

Definimos a variável `b` com o valor de um `Box` que aponta para o valor `5`,
alocado no heap. Esse programa imprimirá `b = 5`. Nesse caso, podemos acessar os
dados no box de forma semelhante à que usaríamos se esses dados estivessem na
pilha. Como qualquer valor com um proprietário, quando um box sai de escopo,
como acontece com `b` no fim de `main`, ele é desalocado. A desalocação ocorre
tanto para o box (armazenado na pilha) quanto para os dados para os quais ele
aponta (armazenados no heap).

Colocar um único valor no heap não é muito útil, por isso você raramente usará
boxes isoladamente dessa forma. Manter valores como um único `i32` na pilha,
onde são armazenados por padrão, é mais apropriado na maioria das situações.
Vamos examinar um caso em que os boxes nos permitem definir tipos que não
poderíamos definir sem eles.

### Enabling Recursive Types with Boxes

Um valor de um _tipo recursivo_ pode conter outro valor do mesmo tipo como parte
de si mesmo. Os tipos recursivos apresentam um problema porque o Rust precisa
saber em tempo de compilação quanto espaço um tipo ocupa. No entanto, o
aninhamento de valores de tipos recursivos poderia, em teoria, continuar
infinitamente, de modo que o Rust não tem como saber de quanto espaço o valor
precisa. Como os boxes têm tamanho conhecido, podemos viabilizar os tipos
recursivos inserindo um box na definição do tipo recursivo.

Como exemplo de tipo recursivo, vamos explorar a lista cons. Esse é um tipo de
dados comum em linguagens de programação funcional. O tipo de lista cons que
definiremos é simples, com exceção da recursão. Portanto, os conceitos do
exemplo com que trabalharemos serão úteis sempre que você se deparar com
situações mais complexas envolvendo tipos recursivos.

<!-- Old headings. Do not remove or links may break. -->

<a id="more-information-about-the-cons-list"></a>

#### Entendendo a lista cons

Uma _lista cons_ é uma estrutura de dados que vem da linguagem de programação
Lisp e de seus dialetos, é composta de pares aninhados e é a versão do Lisp de
uma lista encadeada. Seu nome vem da função `cons` (abreviação de _construct
function_) do Lisp, que constrói um novo par a partir de seus dois argumentos.
Chamando `cons` com um par composto de um valor e outro par, podemos construir
listas cons formadas por pares recursivos.

Por exemplo, esta é uma representação em pseudocódigo de uma lista cons que
contém a lista `1, 2, 3`, com cada par entre parênteses:

```text
(1, (2, (3, Nil)))
```

Cada item de uma lista cons contém dois elementos, o valor do item atual e o do
próximo item. O último item da lista contém apenas um valor chamado `Nil`, sem
um próximo item. Uma lista cons é produzida chamando recursivamente a função
`cons`. O nome canônico para denotar o caso base da recursão é `Nil`. Observe
que isso não é o mesmo que o conceito de “null” ou “nil” discutido no Capítulo
6, que é um valor inválido ou ausente.

A lista cons não é uma estrutura de dados de uso comum em Rust. Na maioria das
vezes em que você tiver uma lista de itens em Rust, `Vec<T>` será uma escolha
melhor. Outros tipos de dados recursivos mais complexos _são_ úteis em várias
situações, mas, começando pela lista cons neste capítulo, podemos explorar como
os boxes nos permitem definir um tipo de dados recursivo sem muitas distrações.

A Listagem 15-2 contém uma definição de enum para uma lista cons. Observe que
esse código ainda não compilará porque o tipo `List` não tem tamanho conhecido,
como demonstraremos.

<Listing number="15-2" file-name="src/main.rs" caption="A primeira tentativa de definir um enum para representar uma estrutura de dados de lista cons de valores `i32`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-02/src/main.rs:here}}
```

</Listing>

> Note: Para fins deste exemplo, estamos implementando uma lista cons que contém
> apenas valores `i32`. Poderíamos tê-la implementado usando genéricos,
> como discutimos no Capítulo 10, para definir um tipo de lista cons que
> pudesse armazenar valores de qualquer tipo.

Usar o tipo `List` para armazenar a lista `1, 2, 3` resultaria em um código como
o da Listagem 15-3.

<Listing number="15-3" file-name="src/main.rs" caption="Uso do enum `List` para armazenar a lista `1, 2, 3`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-03/src/main.rs:here}}
```

</Listing>

O primeiro valor `Cons` contém `1` e outro valor de `List`. Esse valor de `List`
é outro valor `Cons` que contém `2` e outro valor de `List`. Esse valor de
`List` é mais um valor `Cons` que contém `3` e um valor de `List`, que
finalmente é `Nil`, a variante não recursiva que sinaliza o fim da lista.

Se tentarmos compilar o código da Listagem 15-3, receberemos o erro mostrado na
Listagem 15-4.

<Listing number="15-4" caption="O erro que recebemos ao tentar definir um enum recursivo">

```console
{{#include ../listings/ch15-smart-pointers/listing-15-03/output.txt}}
```

</Listing>

O erro mostra que esse tipo “tem tamanho infinito”. Isso ocorre porque definimos
`List` com uma variante recursiva, que contém diretamente outro valor do próprio
tipo. Como resultado, o Rust não consegue determinar de quanto espaço precisa
para armazenar um valor de `List`. Vamos examinar em detalhes por que recebemos
esse erro. Primeiro, veremos como o Rust decide de quanto espaço precisa para
armazenar um valor de um tipo não recursivo.

#### Cálculo do tamanho de um tipo não recursivo

Lembre-se do enum `Message` que definimos na Listagem 6-2 quando discutimos as
definições de enums no Capítulo 6:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-02/src/main.rs:here}}
```

Para determinar quanto espaço alocar para um valor de `Message`, o Rust percorre
cada uma das variantes para ver qual delas precisa de mais espaço. O Rust vê que
`Message::Quit` não precisa de espaço algum, que `Message::Move` precisa de
espaço suficiente para armazenar dois valores `i32` e assim por diante. Como
apenas uma variante será usada, o espaço máximo de que um valor de `Message`
precisará é o espaço necessário para armazenar a maior de suas variantes.

Compare isso com o que acontece quando o Rust tenta determinar de quanto espaço
precisa um tipo recursivo como o enum `List` da Listagem 15-2. O compilador
começa examinando a variante `Cons`, que contém um valor do tipo `i32` e um
valor do tipo `List`. Portanto, `Cons` precisa de uma quantidade de espaço igual
ao tamanho de um `i32` mais o tamanho de uma `List`. Para determinar de quanta
memória o tipo `List` precisa, o compilador examina as variantes, começando pela
variante `Cons`. A variante `Cons` contém um valor do tipo `i32` e um valor do
tipo `List`, e esse processo continua infinitamente, como mostra a Figura 15-1.

<img alt="Uma lista Cons infinita: um retângulo com o rótulo 'Cons' dividido em dois retângulos menores. O primeiro retângulo menor contém o rótulo 'i32', e o segundo contém o rótulo 'Cons' e uma versão menor do retângulo 'Cons' externo. Os retângulos 'Cons' continuam a conter versões cada vez menores de si mesmos até que o menor retângulo de tamanho ainda legível contenha um símbolo de infinito, indicando que essa repetição continua para sempre." src="img/trpl15-01.svg" class="center" style="width: 50%;" />

<span class="caption">Figura 15-1: Uma `List` infinita composta de infinitas variantes `Cons`</span>

<!-- Old headings. Do not remove or links may break. -->

<a id="using-boxt-to-get-a-recursive-type-with-a-known-size"></a>

#### Obtenção de um tipo recursivo de tamanho conhecido

Como o Rust não consegue determinar quanto espaço alocar para tipos definidos
recursivamente, o compilador apresenta um erro com esta sugestão útil:

<!-- manual-regeneration
after doing automatic regeneration, look at listings/ch15-smart-pointers/listing-15-03/output.txt and copy the relevant line
-->

```text
help: insert some indirection (e.g., a `Box`, `Rc`, or `&`) to break the cycle
  |
2 |     Cons(i32, Box<List>),
  |               ++++    +
```

Nessa sugestão, _indireção_ significa que, em vez de armazenar um valor
diretamente, devemos alterar a estrutura de dados para armazenar o valor
indiretamente, guardando um ponteiro para o valor em seu lugar.

Como um `Box<T>` é um ponteiro, o Rust sempre sabe de quanto espaço um `Box<T>`
precisa. O tamanho de um ponteiro não muda em função da quantidade de dados para
os quais aponta. Isso significa que podemos colocar um `Box<T>` dentro da
variante `Cons` em vez de colocar diretamente outro valor de `List`. O `Box<T>`
apontará para o próximo valor de `List`, que estará no heap em vez de dentro da
variante `Cons`. Conceitualmente, ainda temos uma lista criada com listas que
contêm outras listas, mas essa implementação agora se assemelha mais a colocar
os itens lado a lado do que um dentro do outro.

Podemos trocar a definição do enum `List` na Listagem 15-2 e o uso de `List` na
Listagem 15-3 pelo código da Listagem 15-5, que compilará.

<Listing number="15-5" file-name="src/main.rs" caption="A definição de `List` que usa `Box<T>` para ter um tamanho conhecido">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-05/src/main.rs}}
```

</Listing>

A variante `Cons` precisa do tamanho de um `i32` mais o espaço para armazenar os
dados do ponteiro do box. A variante `Nil` não armazena valores, portanto
precisa de menos espaço na pilha do que a variante `Cons`. Agora sabemos que
qualquer valor de `List` ocupará o tamanho de um `i32` mais o tamanho dos dados
do ponteiro de um box. Ao usar um box, interrompemos a cadeia recursiva
infinita, de modo que o compilador consegue determinar o tamanho necessário para
armazenar um valor de `List`. A Figura 15-2 mostra como ficou a variante `Cons`.

<img alt="Um retângulo com o rótulo 'Cons' dividido em dois retângulos menores. O primeiro retângulo menor contém o rótulo 'i32', e o segundo contém o rótulo 'Box' com um retângulo interno que contém o rótulo 'usize', representando o tamanho finito do ponteiro do box." src="img/trpl15-02.svg" class="center" />

<span class="caption">Figura 15-2: Uma `List` que não tem tamanho infinito porque `Cons` contém um
`Box`</span>

Os boxes fornecem apenas indireção e alocação no heap. Não têm outros recursos
especiais, como os que veremos nos demais tipos de ponteiros inteligentes.
Tampouco têm o custo adicional de desempenho que esses recursos especiais
acarretam, por isso podem ser úteis em casos como o da lista cons, em que a
indireção é o único recurso de que precisamos. Veremos mais casos de uso de
boxes no Capítulo 18.

O tipo `Box<T>` é um ponteiro inteligente porque implementa a trait `Deref`, que
permite tratar valores de `Box<T>` como referências. Quando um valor de `Box<T>`
sai de escopo, os dados no heap para os quais o box aponta também são liberados
graças à implementação da trait `Drop`. Essas duas traits serão ainda mais
importantes para a funcionalidade oferecida pelos outros tipos de ponteiros
inteligentes que discutiremos no restante deste capítulo. Vamos explorar essas
duas traits em mais detalhes.

[trait-objects]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
