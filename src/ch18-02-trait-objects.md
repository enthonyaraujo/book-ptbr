<!-- Old headings. Do not remove or links may break. -->

<a id="using-trait-objects-that-allow-for-values-of-different-types"></a>

## Using Trait Objects to Abstract over Shared Behavior

No Capítulo 8, mencionamos que uma limitação dos vetores é que eles só podem
armazenar elementos de um único tipo. Criamos uma maneira de contornar essa
limitação na Listagem 8-9, em que definimos um enum `SpreadsheetCell` com
variantes para armazenar inteiros, números de ponto flutuante e texto. Isso
significava que podíamos armazenar diferentes tipos de dados em cada célula e
ainda ter um vetor que representasse uma linha de células. Essa é uma solução
perfeitamente adequada quando nossos itens intercambiáveis pertencem a um
conjunto fixo de tipos que conhecemos quando nosso código é compilado.

No entanto, às vezes queremos que o usuário de nossa biblioteca possa ampliar o
conjunto de tipos válidos em determinada situação. Para mostrar como poderíamos
conseguir isso, criaremos como exemplo uma ferramenta de interface gráfica do
usuário (GUI) que percorre uma lista de itens, chamando um método `draw` em cada
um deles para desenhá-lo na tela, uma técnica comum em ferramentas de GUI.
Criaremos um crate de biblioteca chamado `gui` que contém a estrutura de uma
biblioteca de GUI. Esse crate poderia incluir alguns tipos para as pessoas
usarem, como `Button` ou `TextField`. Além disso, os usuários de `gui` vão
querer criar seus próprios tipos que possam ser desenhados. Por exemplo, um
programador pode adicionar uma `Image` e outro pode adicionar um `SelectBox`.

No momento em que escrevemos a biblioteca, não temos como conhecer e definir
todos os tipos que outros programadores possam querer criar. Mas sabemos que
`gui` precisa acompanhar muitos valores de tipos diferentes e chamar um método
`draw` em cada um desses valores de tipos distintos. Ela não precisa saber
exatamente o que acontecerá quando chamarmos o método `draw`, apenas que o valor
terá esse método disponível para chamarmos.

Para fazer isso em uma linguagem com herança, poderíamos definir uma classe
chamada `Component` com um método chamado `draw`. As outras classes, como
`Button`, `Image` e `SelectBox`, herdariam de `Component` e, portanto, herdariam
o método `draw`. Cada uma poderia sobrescrever o método `draw` para definir seu
comportamento personalizado, mas o framework poderia tratar todos os tipos como
se fossem instâncias de `Component` e chamar `draw` nelas. No entanto, como o
Rust não tem herança, precisamos de outra maneira de estruturar a biblioteca
`gui` para permitir que os usuários criem novos tipos compatíveis com a
biblioteca.

### Definição de uma trait para um comportamento comum

Para implementar o comportamento que queremos que `gui` tenha, definiremos uma
trait chamada `Draw` que terá um método chamado `draw`. Em seguida, poderemos
definir um vetor que aceita um objeto de trait. Um _objeto de trait_ aponta
tanto para uma instância de um tipo que implementa a trait que especificamos
quanto para uma tabela usada para localizar métodos da trait nesse tipo em tempo
de execução. Criamos um objeto de trait especificando algum tipo de ponteiro,
como uma referência ou um ponteiro inteligente `Box<T>`, depois a palavra-chave
`dyn` e então a trait pertinente. (Falaremos sobre o motivo pelo qual os objetos
de trait precisam usar um ponteiro em [“Tipos de tamanho dinâmico e a trait
`Sized`”][dynamically-sized]<!-- ignore --> no Capítulo 20.) Podemos usar
objetos de trait no lugar de um tipo genérico ou concreto. Onde quer que usemos
um objeto de trait, o sistema de tipos do Rust garantirá em tempo de compilação
que qualquer valor usado nesse contexto implemente a trait do objeto de trait.
Consequentemente, não precisamos conhecer todos os tipos possíveis em tempo de
compilação.

Já mencionamos que, em Rust, evitamos chamar structs e enums de “objetos” para
distingui-los dos objetos de outras linguagens. Em uma struct ou enum, os dados
nos campos da struct e o comportamento nos blocos `impl` são separados, enquanto
em outras linguagens a combinação de dados e comportamento em um único conceito
costuma receber o nome de objeto. Os objetos de trait diferem dos objetos de
outras linguagens porque não podemos adicionar dados a um objeto de trait. Os
objetos de trait não têm uma utilidade tão geral quanto os objetos de outras
linguagens. Seu objetivo específico é permitir a abstração de comportamentos
comuns.

A Listagem 18-3 mostra como definir uma trait chamada `Draw` com um método
chamado `draw`.

<Listing number="18-3" file-name="src/lib.rs" caption="Definição da trait `Draw`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-03/src/lib.rs}}
```

</Listing>

Essa sintaxe deve parecer familiar depois de nossas discussões sobre como
definir traits no Capítulo 10. Agora vem um pouco de sintaxe nova. A Listagem
18-4 define uma struct chamada `Screen` que contém um vetor chamado
`components`. Esse vetor é do tipo `Box<dyn Draw>`, que é um objeto de trait e
representa qualquer tipo dentro de um `Box` que implemente a trait `Draw`.

<Listing number="18-4" file-name="src/lib.rs" caption="Definição da struct `Screen` com um campo `components` que contém um vetor de objetos de trait que implementam a trait `Draw`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-04/src/lib.rs:here}}
```

</Listing>

Na struct `Screen`, definiremos um método chamado `run` que chamará o método
`draw` em cada um dos elementos de `components`, como mostra a Listagem 18-5.

<Listing number="18-5" file-name="src/lib.rs" caption="Um método `run` em `Screen` que chama o método `draw` em cada componente">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-05/src/lib.rs:here}}
```

</Listing>

Isso funciona de forma diferente da definição de uma struct que usa um parâmetro
de tipo genérico com limites de traits. Um parâmetro de tipo genérico só pode
ser substituído por um tipo concreto por vez, enquanto os objetos de trait
permitem que vários tipos concretos ocupem o lugar do objeto de trait em tempo
de execução. Por exemplo, poderíamos ter definido a struct `Screen` usando um
tipo genérico e um limite de trait, como na Listagem 18-6.

<Listing number="18-6" file-name="src/lib.rs" caption="Uma implementação alternativa da struct `Screen` e de seu método `run` usando genéricos e limites de traits">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-06/src/lib.rs:here}}
```

</Listing>

Isso nos restringe a uma instância de `Screen` com uma lista de componentes
todos do tipo `Button` ou todos do tipo `TextField`. Se você só for ter coleções
homogêneas, é preferível usar genéricos e limites de traits porque as definições
serão monomorfizadas em tempo de compilação para usar os tipos concretos.

Por outro lado, com o método que usa objetos de trait, uma instância de `Screen`
pode conter um `Vec<T>` que contenha tanto um `Box<Button>` quanto um
`Box<TextField>`. Vamos ver como isso funciona e depois falaremos sobre as
implicações para o desempenho em tempo de execução.

### Implementação da trait

Agora adicionaremos alguns tipos que implementam a trait `Draw`. Forneceremos o
tipo `Button`. Mais uma vez, implementar de fato uma biblioteca de GUI está além
do escopo deste livro, portanto o método `draw` não terá nenhuma implementação
útil em seu corpo. Para imaginar como poderia ser a implementação, uma struct
`Button` poderia ter campos para `width`, `height` e `label`, como mostra a
Listagem 18-7.

<Listing number="18-7" file-name="src/lib.rs" caption="Uma struct `Button` que implementa a trait `Draw`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-07/src/lib.rs:here}}
```

</Listing>

Os campos `width`, `height` e `label` de `Button` serão diferentes dos campos de
outros componentes. Por exemplo, um tipo `TextField` poderia ter esses mesmos
campos mais um campo `placeholder`. Cada um dos tipos que queremos desenhar na
tela implementará a trait `Draw`, mas usará código diferente no método `draw`
para definir como desenhar esse tipo específico, como faz `Button` aqui (sem o
código real da GUI, como mencionamos). O tipo `Button`, por exemplo, poderia ter
um bloco `impl` adicional contendo métodos relacionados ao que acontece quando
um usuário clica no botão. Esses tipos de métodos não se aplicam a tipos como
`TextField`.

Se alguém que usa nossa biblioteca decidir implementar uma struct `SelectBox`
com os campos `width`, `height` e `options`, também implementará a trait `Draw`
no tipo `SelectBox`, como mostra a Listagem 18-8.

<Listing number="18-8" file-name="src/main.rs" caption="Outro crate que usa `gui` e implementa a trait `Draw` em uma struct `SelectBox`">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-08/src/main.rs:here}}
```

</Listing>

Agora o usuário de nossa biblioteca pode escrever sua função `main` para criar
uma instância de `Screen`. À instância de `Screen`, ele pode adicionar um
`SelectBox` e um `Button`, colocando cada um em um `Box<T>` para que se torne um
objeto de trait. Pode então chamar o método `run` na instância de `Screen`, o
que chamará `draw` em cada um dos componentes. A Listagem 18-9 mostra essa
implementação.

<Listing number="18-9" file-name="src/main.rs" caption="Uso de objetos de trait para armazenar valores de tipos diferentes que implementam a mesma trait">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-09/src/main.rs:here}}
```

</Listing>

Quando escrevemos a biblioteca, não sabíamos que alguém poderia adicionar o tipo
`SelectBox`, mas nossa implementação de `Screen` conseguiu operar sobre o novo
tipo e desenhá-lo porque `SelectBox` implementa a trait `Draw`, o que significa
que implementa o método `draw`.

Esse conceito de nos preocuparmos apenas com as mensagens às quais um valor
responde, em vez de com o tipo concreto do valor, é semelhante ao conceito de
_duck typing_ em linguagens de tipagem dinâmica. Se anda como um pato e grasna
como um pato, então deve ser um pato! Na implementação de `run` em `Screen` da
Listagem 18-5, `run` não precisa saber qual é o tipo concreto de cada
componente. Ele não verifica se um componente é uma instância de `Button` ou de
`SelectBox`, apenas chama o método `draw` no componente. Ao especificar
`Box<dyn Draw>` como o tipo dos valores no vetor `components`, definimos que
`Screen` precisa de valores nos quais possamos chamar o método `draw`.

A vantagem de usar objetos de trait e o sistema de tipos do Rust para escrever
código semelhante ao que usa duck typing é que nunca precisamos verificar em
tempo de execução se um valor implementa determinado método nem nos preocupar em
obter erros caso um valor não implemente um método e o chamemos mesmo assim. O
Rust não compilará nosso código se os valores não implementarem as traits de que
os objetos de trait precisam.

Por exemplo, a Listagem 18-10 mostra o que acontece se tentarmos criar uma
`Screen` com uma `String` como componente.

<Listing number="18-10" file-name="src/main.rs" caption="Tentativa de usar um tipo que não implementa a trait do objeto de trait">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-10/src/main.rs}}
```

</Listing>

Obteremos este erro porque `String` não implementa a trait `Draw`:

```console
{{#include ../listings/ch18-oop/listing-18-10/output.txt}}
```

Esse erro nos informa que ou estamos passando a `Screen` algo que não
pretendíamos passar e, portanto, devemos passar um tipo diferente, ou devemos
implementar `Draw` em `String` para que `Screen` possa chamar `draw` nela.

<!-- Old headings. Do not remove or links may break. -->

<a id="trait-objects-perform-dynamic-dispatch"></a>

### Execução do despacho dinâmico

Lembre-se de nossa discussão em [“Desempenho do código que usa
genéricos”][performance-of-code-using-generics]<!-- ignore --> no Capítulo 10
sobre o processo de monomorfização que o compilador realiza nos genéricos. O
compilador gera implementações não genéricas de funções e métodos para cada tipo
concreto que usamos no lugar de um parâmetro de tipo genérico. O código
resultante da monomorfização realiza o _despacho estático_, que ocorre quando o
compilador sabe em tempo de compilação qual método você está chamando. Isso se
opõe ao _despacho dinâmico_, que ocorre quando o compilador não consegue
determinar em tempo de compilação qual método você está chamando. Nos casos de
despacho dinâmico, o compilador emite código que saberá em tempo de execução
qual método chamar.

Quando usamos objetos de trait, o Rust precisa usar o despacho dinâmico. O
compilador não conhece todos os tipos que podem ser usados com o código que usa
objetos de trait, portanto não sabe qual método implementado em qual tipo
chamar. Em vez disso, em tempo de execução, o Rust usa os ponteiros dentro do
objeto de trait para saber qual método chamar. Essa busca tem um custo em tempo
de execução que não ocorre com o despacho estático. O despacho dinâmico também
impede que o compilador opte por inserir o código de um método diretamente no
local da chamada, o que, por sua vez, impede algumas otimizações, e o Rust tem
algumas regras sobre onde você pode ou não usar o despacho dinâmico, chamadas de
_compatibilidade com dyn_. Essas regras estão além do escopo desta discussão,
mas você pode ler mais sobre elas [na
referência][dyn-compatibility]<!-- ignore -->. No entanto, ganhamos
flexibilidade adicional no código que escrevemos na Listagem 18-5 e ao qual
conseguimos dar suporte na Listagem 18-9, portanto é uma escolha cujas vantagens
e desvantagens vale a pena considerar.

[performance-of-code-using-generics]: ch10-01-syntax.html#performance-of-code-using-generics
[dynamically-sized]: ch20-03-advanced-types.html#dynamically-sized-types-and-the-sized-trait
[dyn-compatibility]: https://doc.rust-lang.org/reference/items/traits.html#dyn-compatibility
