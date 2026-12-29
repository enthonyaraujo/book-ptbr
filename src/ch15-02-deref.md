<!-- Old headings. Do not remove or links may break. -->

<a id="treating-smart-pointers-like-regular-references-with-the-deref-trait"></a>
<a id="treating-smart-pointers-like-regular-references-with-deref"></a>

## Treating Smart Pointers Like Regular References

Implementar a trait `Deref` permite personalizar o comportamento do _operador de
desreferenciação_ `*` (não confundir com o operador de multiplicação ou o
operador glob). Ao implementar `Deref` de modo que um ponteiro inteligente possa
ser tratado como uma referência comum, você pode escrever código que opere sobre
referências e usar esse código também com ponteiros inteligentes.

Primeiro, vamos ver como o operador de desreferenciação funciona com referências
comuns. Em seguida, tentaremos definir um tipo personalizado que se comporte
como `Box<T>` e veremos por que o operador de desreferenciação não funciona no
tipo que acabamos de definir como funciona em uma referência. Exploraremos como
a implementação da trait `Deref` permite que os ponteiros inteligentes funcionem
de maneira semelhante às referências. Depois, examinaremos o recurso de coerção
por desreferenciação do Rust e como ele nos permite trabalhar tanto com
referências quanto com ponteiros inteligentes.

<!-- Old headings. Do not remove or links may break. -->

<a id="following-the-pointer-to-the-value-with-the-dereference-operator"></a>
<a id="following-the-pointer-to-the-value"></a>

### Como seguir a referência até o valor

Uma referência comum é um tipo de ponteiro, e uma forma de pensar em um ponteiro
é imaginá-lo como uma seta que aponta para um valor armazenado em outro lugar.
Na Listagem 15-6, criamos uma referência a um valor `i32` e depois usamos o
operador de desreferenciação para seguir a referência até o valor.

<Listing number="15-6" file-name="src/main.rs" caption="Uso do operador de desreferenciação para seguir uma referência até um valor `i32`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-06/src/main.rs}}
```

</Listing>

A variável `x` contém um valor `i32`, `5`. Definimos `y` como uma referência a
`x`. Podemos afirmar que `x` é igual a `5`. No entanto, se quisermos fazer uma
asserção sobre o valor em `y`, teremos que usar `*y` para seguir a referência
até o valor para o qual ela aponta (daí o termo _desreferenciar_), para que o
compilador possa comparar o valor de fato. Depois de desreferenciar `y`, temos
acesso ao valor inteiro para o qual `y` aponta e que podemos comparar com `5`.

Se tentássemos escrever `assert_eq!(5, y);` em vez disso, receberíamos este erro
de compilação:

```console
{{#include ../listings/ch15-smart-pointers/output-only-01-comparing-to-reference/output.txt}}
```

Não é permitido comparar um número e uma referência a um número porque são de
tipos diferentes. Precisamos usar o operador de desreferenciação para seguir a
referência até o valor para o qual ela aponta.

### Uso de `Box<T>` como referência

Podemos reescrever o código da Listagem 15-6 para usar um `Box<T>` em vez de uma
referência. O operador de desreferenciação usado no `Box<T>` na Listagem 15-7
funciona da mesma maneira que o operador de desreferenciação usado na referência
na Listagem 15-6.

<Listing number="15-7" file-name="src/main.rs" caption="Uso do operador de desreferenciação em um `Box<i32>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-07/src/main.rs}}
```

</Listing>

A principal diferença entre a Listagem 15-7 e a Listagem 15-6 é que aqui
definimos `y` como uma instância de um box que aponta para uma cópia do valor de
`x` em vez de uma referência que aponta para o valor de `x`. Na última asserção,
podemos usar o operador de desreferenciação para seguir o ponteiro do box da
mesma forma que fizemos quando `y` era uma referência. A seguir, exploraremos o
que há de especial em `Box<T>` que nos permite usar o operador de
desreferenciação, definindo nosso próprio tipo de box.

### Definição do nosso próprio ponteiro inteligente

Vamos construir um tipo que encapsula um valor, semelhante ao tipo `Box<T>`
fornecido pela biblioteca padrão, para observar na prática como o comportamento
padrão dos tipos de ponteiros inteligentes difere do das referências. Depois,
veremos como adicionar a capacidade de usar o operador de desreferenciação.

> Note: Há uma grande diferença entre o tipo `MyBox<T>` que estamos prestes a
> construir e o verdadeiro `Box<T>`. Nossa versão não armazenará seus
> dados no heap. Estamos concentrando esse exemplo em `Deref`, por isso o
> lugar em que os dados são efetivamente armazenados é menos importante do
> que o comportamento de ponteiro.

Em última análise, o tipo `Box<T>` é definido como uma struct de tupla com um
elemento, por isso a Listagem 15-8 define um tipo `MyBox<T>` da mesma maneira.
Também definiremos uma função `new` que corresponda à função `new` definida em
`Box<T>`.

<Listing number="15-8" file-name="src/main.rs" caption="Definição de um tipo `MyBox<T>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-08/src/main.rs:here}}
```

</Listing>

Definimos uma struct chamada `MyBox` e declaramos um parâmetro genérico `T`
porque queremos que nosso tipo contenha valores de qualquer tipo. O tipo `MyBox`
é uma struct de tupla com um elemento do tipo `T`. A função `MyBox::new` recebe
um parâmetro do tipo `T` e retorna uma instância de `MyBox` que contém o valor
passado.

Vamos tentar adicionar a função `main` da Listagem 15-7 à Listagem 15-8 e
alterá-la para usar o tipo `MyBox<T>` que definimos em vez de `Box<T>`. O código
da Listagem 15-9 não compilará porque o Rust não sabe como desreferenciar
`MyBox`.

<Listing number="15-9" file-name="src/main.rs" caption="Tentativa de usar `MyBox<T>` da mesma forma que usamos referências e `Box<T>`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-09/src/main.rs:here}}
```

</Listing>

Veja o erro de compilação resultante:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-09/output.txt}}
```

Nosso tipo `MyBox<T>` não pode ser desreferenciado porque ainda não
implementamos essa capacidade no tipo. Para permitir a desreferenciação com o
operador `*`, implementamos a trait `Deref`.

<!-- Old headings. Do not remove or links may break. -->

<a id="treating-a-type-like-a-reference-by-implementing-the-deref-trait"></a>

### Implementação da trait `Deref`

Como discutimos em [“Implementação de uma trait em um
tipo”][impl-trait]<!-- ignore --> no Capítulo 10, para implementar uma trait
precisamos fornecer implementações dos métodos obrigatórios da trait. A trait
`Deref`, fornecida pela biblioteca padrão, exige que implementemos um método
chamado `deref` que toma `self` emprestado e retorna uma referência aos dados
internos. A Listagem 15-10 contém uma implementação de `Deref` para adicionar à
definição de `MyBox<T>`.

<Listing number="15-10" file-name="src/main.rs" caption="Implementação de `Deref` em `MyBox<T>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-10/src/main.rs:here}}
```

</Listing>

A sintaxe `type Target = T;` define um tipo associado para uso pela trait
`Deref`. Os tipos associados são uma forma um pouco diferente de declarar um
parâmetro genérico, mas você não precisa se preocupar com eles por enquanto.
Vamos abordá-los em mais detalhes no Capítulo 20.

Preenchemos o corpo do método `deref` com `&self.0` para que `deref` retorne uma
referência ao valor que queremos acessar com o operador `*`. Lembre-se de que,
como vimos em [“Criação de tipos diferentes com structs de
tupla”][tuple-structs]<!--
ignore --> no Capítulo 5, `.0` acessa o primeiro valor de uma struct de tupla. A
função `main` da Listagem 15-9 que chama `*` no valor de `MyBox<T>` agora
compila, e as asserções passam!

Sem a trait `Deref`, o compilador só consegue desreferenciar referências `&`. O
método `deref` dá ao compilador a capacidade de pegar um valor de qualquer tipo
que implemente `Deref` e chamar o método `deref` para obter uma referência que
ele sabe desreferenciar.

Quando escrevemos `*y` na Listagem 15-9, nos bastidores o Rust na verdade
executou este código:

```rust,ignore
*(y.deref())
```

O Rust substitui o operador `*` por uma chamada ao método `deref` seguida de uma
desreferenciação simples para que não precisemos pensar se temos ou não que
chamar o método `deref`. Esse recurso do Rust nos permite escrever código que
funciona de forma idêntica tanto com uma referência comum quanto com um tipo que
implementa `Deref`.

O motivo pelo qual o método `deref` retorna uma referência a um valor e a
desreferenciação simples fora dos parênteses em `*(y.deref())` ainda é
necessária tem a ver com o sistema de ownership. Se o método `deref` retornasse
o valor diretamente em vez de uma referência ao valor, o valor seria movido para
fora de `self`. Não queremos assumir o ownership do valor interno de `MyBox<T>`
nesse caso nem na maioria dos casos em que usamos o operador de
desreferenciação.

Observe que a substituição do operador `*` por uma chamada ao método `deref`
seguida de uma chamada ao operador `*` ocorre uma única vez a cada vez que
usamos um `*` no código. Como a substituição do operador `*` não se repete
recursivamente até o infinito, acabamos com dados do tipo `i32`, que corresponde
ao `5` em `assert_eq!` na Listagem 15-9.

<!-- Old headings. Do not remove or links may break. -->

<a id="implicit-deref-coercions-with-functions-and-methods"></a>
<a id="using-deref-coercions-in-functions-and-methods"></a>

### Uso da coerção por desreferenciação em funções e métodos

A _coerção por desreferenciação_ converte uma referência a um tipo que
implementa a trait `Deref` em uma referência a outro tipo. Por exemplo, a
coerção por desreferenciação pode converter `&String` em `&str` porque `String`
implementa a trait `Deref` de modo que ela retorna `&str`. A coerção por
desreferenciação é uma conveniência que o Rust aplica aos argumentos de funções
e métodos e só funciona em tipos que implementam a trait `Deref`. Ela acontece
automaticamente quando passamos como argumento a uma função ou método uma
referência a um valor de determinado tipo e o argumento não corresponde ao tipo
do parâmetro na definição da função ou do método. Uma sequência de chamadas ao
método `deref` converte o tipo que fornecemos no tipo de que o parâmetro
precisa.

A coerção por desreferenciação foi adicionada ao Rust para que os programadores,
ao escrever chamadas de funções e métodos, não precisem adicionar tantas
referências e desreferenciações explícitas com `&` e `*`. O recurso de coerção
por desreferenciação também nos permite escrever mais código que funcione tanto
com referências quanto com ponteiros inteligentes.

Para ver a coerção por desreferenciação em ação, vamos usar o tipo `MyBox<T>`
que definimos na Listagem 15-8, bem como a implementação de `Deref` que
adicionamos na Listagem 15-10. A Listagem 15-11 mostra a definição de uma função
que tem um slice de string como parâmetro.

<Listing number="15-11" file-name="src/main.rs" caption="Uma função `hello` com o parâmetro `name` do tipo `&str`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-11/src/main.rs:here}}
```

</Listing>

Podemos chamar a função `hello` com um slice de string como argumento, como em
`hello("Rust");`, por exemplo. A coerção por desreferenciação permite chamar
`hello` com uma referência a um valor do tipo `MyBox<String>`, como mostra a
Listagem 15-12.

<Listing number="15-12" file-name="src/main.rs" caption="Chamada a `hello` com uma referência a um valor de `MyBox<String>`, que funciona graças à coerção por desreferenciação">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-12/src/main.rs:here}}
```

</Listing>

Aqui, chamamos a função `hello` com o argumento `&m`, que é uma referência a um
valor de `MyBox<String>`. Como implementamos a trait `Deref` em `MyBox<T>` na
Listagem 15-10, o Rust pode transformar `&MyBox<String>` em `&String` chamando
`deref`. A biblioteca padrão fornece uma implementação de `Deref` em `String`
que retorna um slice de string, e isso consta na documentação da API de `Deref`.
O Rust chama `deref` novamente para transformar o `&String` em `&str`, que
corresponde à definição da função `hello`.

Se o Rust não implementasse a coerção por desreferenciação, teríamos que
escrever o código da Listagem 15-13 em vez do código da Listagem 15-12 para
chamar `hello` com um valor do tipo `&MyBox<String>`.

<Listing number="15-13" file-name="src/main.rs" caption="O código que teríamos que escrever se o Rust não tivesse coerção por desreferenciação">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-13/src/main.rs:here}}
```

</Listing>

A expressão `(*m)` desreferencia o `MyBox<String>` para obter uma `String`. Em
seguida, `&` e `[..]` obtêm um slice de string da `String` que equivale à string
inteira para corresponder à assinatura de `hello`. Com todos esses símbolos
envolvidos, esse código sem coerções por desreferenciação é mais difícil de ler,
escrever e entender. A coerção por desreferenciação permite que o Rust faça
essas conversões por nós automaticamente.

Quando a trait `Deref` está definida para os tipos envolvidos, o Rust analisa os
tipos e usa `Deref::deref` quantas vezes forem necessárias para obter uma
referência que corresponda ao tipo do parâmetro. O número de vezes que é preciso
inserir `Deref::deref` é determinado em tempo de compilação, portanto não há
penalidade em tempo de execução por tirar proveito da coerção por
desreferenciação!

<!-- Old headings. Do not remove or links may break. -->

<a id="how-deref-coercion-interacts-with-mutability"></a>

### Como lidar com a coerção por desreferenciação em referências mutáveis

Assim como você usa a trait `Deref` para sobrescrever o operador `*` em
referências imutáveis, pode usar a trait `DerefMut` para sobrescrever o operador
`*` em referências mutáveis.

O Rust realiza a coerção por desreferenciação quando encontra tipos e
implementações de traits em três casos:

1. De `&T` para `&U` quando `T: Deref<Target=U>`
2. De `&mut T` para `&mut U` quando `T: DerefMut<Target=U>`
3. De `&mut T` para `&U` quando `T: Deref<Target=U>`

Os dois primeiros casos são iguais, exceto pelo fato de que o segundo implementa
a mutabilidade. O primeiro caso estabelece que, se você tem um `&T` e `T`
implementa `Deref` para algum tipo `U`, pode obter um `&U` de forma
transparente. O segundo caso estabelece que a mesma coerção por desreferenciação
ocorre com referências mutáveis.

O terceiro caso é mais complicado. O Rust também converte por coerção uma
referência mutável em uma imutável. Mas o inverso _não_ é possível. Referências
imutáveis nunca serão convertidas por coerção em referências mutáveis. Pelas
regras de empréstimo, se você tem uma referência mutável, ela deve ser a única
referência àqueles dados (caso contrário, o programa não compilaria). Converter
uma referência mutável em uma referência imutável nunca violará as regras de
empréstimo. Converter uma referência imutável em uma referência mutável exigiria
que a referência imutável inicial fosse a única referência imutável àqueles
dados, mas as regras de empréstimo não garantem isso. Portanto, o Rust não pode
pressupor que seja possível converter uma referência imutável em uma referência
mutável.

[impl-trait]: ch10-02-traits.html#implementing-a-trait-on-a-type
[tuple-structs]: ch05-01-defining-structs.html#creating-different-types-with-tuple-structs
