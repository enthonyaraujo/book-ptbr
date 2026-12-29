## Ciclos de referências podem causar vazamentos de memória

As garantias de segurança da memória do Rust tornam difícil, mas não impossível,
alocar acidentalmente memória que nunca é liberada (o que se conhece como
_vazamento de memória_). Impedir por completo os vazamentos de memória não é uma
das garantias do Rust, o que significa que, em Rust, os vazamentos de memória
não violam a segurança da memória. Podemos ver que o Rust permite vazamentos de
memória usando `Rc<T>` e `RefCell<T>`. É possível criar referências em que os
itens se referem uns aos outros formando um ciclo. Isso causa vazamentos de
memória porque a contagem de referências de cada item do ciclo nunca chegará a 0
e os valores nunca serão descartados.

### Criação de um ciclo de referências

Vamos ver como um ciclo de referências pode ocorrer e como evitá-lo, começando
pela definição do enum `List` e de um método `tail` na Listagem 15-25.

<Listing number="15-25" file-name="src/main.rs" caption="Uma definição de lista cons que contém um `RefCell<T>` para que possamos modificar aquilo a que uma variante `Cons` se refere">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-25/src/main.rs:here}}
```

</Listing>

Estamos usando outra variação da definição de `List` da Listagem 15-5. O segundo
elemento da variante `Cons` agora é `RefCell<Rc<List>>`, o que significa que, em
vez de podermos modificar o valor `i32` como fizemos na Listagem 15-24, queremos
modificar o valor de `List` para o qual uma variante `Cons` aponta. Também
estamos adicionando um método `tail` para facilitar o acesso ao segundo item
quando temos uma variante `Cons`.

Na Listagem 15-26, adicionamos uma função `main` que usa as definições da
Listagem 15-25. Esse código cria uma lista em `a` e uma lista em `b` que aponta
para a lista em `a`. Depois, modifica a lista em `a` para que aponte para `b`,
criando um ciclo de referências. Ao longo do código, há instruções `println!`
para mostrar quais são as contagens de referências em vários pontos desse
processo.

<Listing number="15-26" file-name="src/main.rs" caption="Criação de um ciclo de referências com dois valores de `List` que apontam um para o outro">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-26/src/main.rs:here}}
```

</Listing>

Criamos uma instância de `Rc<List>` que contém um valor de `List` na variável
`a`, com uma lista inicial de `5, Nil`. Em seguida, criamos uma instância de
`Rc<List>` que armazena outro valor de `List` na variável `b`, que contém o
valor `10` e aponta para a lista em `a`.

Modificamos `a` para que aponte para `b` em vez de `Nil`, criando um ciclo.
Fazemos isso usando o método `tail` para obter uma referência ao
`RefCell<Rc<List>>` em `a`, que colocamos na variável `link`. Depois, usamos o
método `borrow_mut` no `RefCell<Rc<List>>` para trocar o valor interno de um
`Rc<List>` que contém um valor `Nil` para o `Rc<List>` em `b`.

Quando executarmos esse código, mantendo o último `println!` comentado por
enquanto, obteremos esta saída:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-26/output.txt}}
```

A contagem de referências das instâncias de `Rc<List>` tanto em `a` quanto em
`b` é 2 depois que alteramos a lista em `a` para apontar para `b`. No fim de
`main`, o Rust descarta a variável `b`, o que diminui a contagem de referências
da instância de `b`, do tipo `Rc<List>`, de 2 para 1. A memória que esse
`Rc<List>` tem no heap não será liberada nesse ponto porque a contagem de
referências é 1, não 0. Em seguida, o Rust descarta `a`, o que também diminui a
contagem de referências da instância de `a`, do tipo `Rc<List>`, de 2 para 1. A
memória dessa instância também não pode ser liberada, porque a outra instância
de `Rc<List>` ainda faz referência a ela. A memória alocada para a lista nunca
será recuperada. Para visualizar esse ciclo de referências, criamos o diagrama
da Figura 15-4.

<img alt="Um retângulo com o rótulo 'a' que aponta para um retângulo que contém o inteiro 5. Um retângulo com o rótulo 'b' que aponta para um retângulo que contém o inteiro 10. O retângulo que contém 5 aponta para o retângulo que contém 10, e o retângulo que contém 10 aponta de volta para o retângulo que contém 5, criando um ciclo." src="img/trpl15-04.svg" class="center" />

<span class="caption">Figura 15-4: Um ciclo de referências das listas `a` e `b`, que apontam uma para
a outra</span>

Se você descomentar o último `println!` e executar o programa, o Rust tentará
imprimir esse ciclo com `a` apontando para `b`, que aponta para `a`, e assim por
diante, até causar um estouro da pilha.

Em comparação com um programa real, as consequências de criar um ciclo de
referências nesse exemplo não são muito graves. Logo depois que criamos o ciclo
de referências, o programa termina. No entanto, se um programa mais complexo
alocasse muita memória em um ciclo e a mantivesse por muito tempo, ele usaria
mais memória do que o necessário e poderia sobrecarregar o sistema, esgotando a
memória disponível.

Criar ciclos de referências não é fácil, mas também não é impossível. Se você
tiver valores de `RefCell<T>` que contenham valores de `Rc<T>` ou combinações
aninhadas semelhantes de tipos com mutabilidade interior e contagem de
referências, precisará garantir que não crie ciclos. Não pode contar com o Rust
para detectá-los. Criar um ciclo de referências seria um bug de lógica no
programa que você deve procurar minimizar usando testes automatizados, revisões
de código e outras práticas de desenvolvimento de software.

Outra solução para evitar ciclos de referências é reorganizar as estruturas de
dados para que algumas referências expressem ownership e outras não. Assim, você
pode ter ciclos compostos de algumas relações de ownership e outras sem
ownership, e somente as relações de ownership afetam a possibilidade de
descartar um valor. Na Listagem 15-25, queremos que as variantes `Cons` sejam
sempre proprietárias de suas listas, por isso não é possível reorganizar a
estrutura de dados. Vamos examinar um exemplo que usa grafos compostos de nós
pais e nós filhos para ver quando as relações sem ownership são uma forma
apropriada de evitar ciclos de referências.

<!-- Old headings. Do not remove or links may break. -->

<a id="preventing-reference-cycles-turning-an-rct-into-a-weakt"></a>

### Prevenção de ciclos de referências com `Weak<T>`

Até agora, demonstramos que chamar `Rc::clone` aumenta o `strong_count` de uma
instância de `Rc<T>` e que uma instância de `Rc<T>` só é liberada se seu
`strong_count` for 0. Você também pode criar uma referência fraca ao valor
dentro de uma instância de `Rc<T>` chamando `Rc::downgrade` e passando uma
referência ao `Rc<T>`. As *referências fortes* permitem compartilhar o ownership
de uma instância de `Rc<T>`. As *referências fracas* não expressam uma relação
de ownership, e sua contagem não afeta o momento em que uma instância de `Rc<T>`
é liberada. Elas não causarão um ciclo de referências porque qualquer ciclo que
envolva algumas referências fracas será interrompido assim que a contagem de
referências fortes dos valores envolvidos for 0.

Quando você chama `Rc::downgrade`, obtém um ponteiro inteligente do tipo
`Weak<T>`. Em vez de aumentar o `strong_count` da instância de `Rc<T>` em 1,
chamar `Rc::downgrade` aumenta o `weak_count` em 1. O tipo `Rc<T>` usa
`weak_count` para acompanhar quantas referências `Weak<T>` existem, de maneira
semelhante a `strong_count`. A diferença é que `weak_count` não precisa ser 0
para que a instância de `Rc<T>` seja liberada.

Como o valor ao qual `Weak<T>` se refere pode ter sido descartado, para fazer
qualquer coisa com o valor para o qual um `Weak<T>` aponta, você precisa
verificar se o valor ainda existe. Faça isso chamando o método `upgrade` em uma
instância de `Weak<T>`, o que retornará um `Option<Rc<T>>`. Você obterá o
resultado `Some` se o valor de `Rc<T>` ainda não tiver sido descartado e o
resultado `None` se o valor de `Rc<T>` tiver sido descartado. Como `upgrade`
retorna um `Option<Rc<T>>`, o Rust garantirá que tanto o caso `Some` quanto o
caso `None` sejam tratados, e não haverá um ponteiro inválido.

Como exemplo, em vez de usar uma lista cujos itens só conhecem o próximo item,
criaremos uma árvore cujos itens conhecem seus filhos _e_ seus pais.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-a-tree-data-structure-a-node-with-child-nodes"></a>

#### Criação de uma estrutura de dados em árvore

Para começar, construiremos uma árvore com nós que conhecem seus nós filhos.
Criaremos uma struct chamada `Node` que contém seu próprio valor `i32` e também
referências aos valores de `Node` que são seus filhos:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-27/src/main.rs:here}}
```

Queremos que um `Node` seja proprietário de seus filhos e queremos compartilhar
esse ownership com variáveis para podermos acessar diretamente cada `Node` da
árvore. Para isso, definimos os itens de `Vec<T>` como valores do tipo
`Rc<Node>`. Também queremos modificar quais nós são filhos de outro nó, por isso
temos um `RefCell<T>` em `children` em torno do `Vec<Rc<Node>>`.

Em seguida, usaremos nossa definição de struct e criaremos uma instância de
`Node` chamada `leaf` com o valor `3` e sem filhos e outra instância chamada
`branch` com o valor `5` e `leaf` como um de seus filhos, como mostra a Listagem
15-27.

<Listing number="15-27" file-name="src/main.rs" caption="Criação de um nó `leaf` sem filhos e de um nó `branch` com `leaf` como um de seus filhos">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-27/src/main.rs:there}}
```

</Listing>

Clonamos o `Rc<Node>` em `leaf` e armazenamos o clone em `branch`, o que
significa que o `Node` em `leaf` agora tem dois proprietários, `leaf` e
`branch`. Podemos ir de `branch` até `leaf` por meio de `branch.children`, mas
não há como ir de `leaf` até `branch`. Isso ocorre porque `leaf` não tem nenhuma
referência a `branch` e não sabe que estão relacionados. Queremos que `leaf`
saiba que `branch` é seu pai. Faremos isso a seguir.

#### Adição de uma referência de um nó filho ao nó pai

Para que o nó filho conheça seu pai, precisamos adicionar um campo `parent` à
definição da struct `Node`. A dificuldade está em decidir qual deve ser o tipo
de `parent`. Sabemos que ele não pode conter um `Rc<T>`, porque isso criaria um
ciclo de referências com `leaf.parent` apontando para `branch` e
`branch.children` apontando para `leaf`, o que faria com que os valores de
`strong_count` desses nós nunca fossem 0.

Pensando nas relações de outra maneira, um nó pai deve ser proprietário de seus
filhos. Se um nó pai for descartado, seus nós filhos também deverão ser
descartados. No entanto, um filho não deve ser proprietário de seu pai. Se
descartarmos um nó filho, o pai ainda deverá existir. Esse é um caso para
referências fracas!

Portanto, em vez de `Rc<T>`, faremos com que o tipo de `parent` use `Weak<T>`,
mais especificamente um `RefCell<Weak<Node>>`. Agora a definição da nossa struct
`Node` fica assim:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-28/src/main.rs:here}}
```

Um nó poderá fazer referência ao nó pai, mas não será proprietário dele. Na
Listagem 15-28, atualizamos `main` para usar essa nova definição de modo que o
nó `leaf` tenha uma maneira de fazer referência a seu pai, `branch`.

<Listing number="15-28" file-name="src/main.rs" caption="Um nó `leaf` com uma referência fraca a seu nó pai, `branch`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-28/src/main.rs:there}}
```

</Listing>

A criação do nó `leaf` é semelhante à da Listagem 15-27, com exceção do campo
`parent`. Como `leaf` começa sem pai, criamos uma nova instância vazia de
referência `Weak<Node>`.

Neste ponto, quando tentamos obter uma referência ao pai de `leaf` usando o
método `upgrade`, obtemos um valor `None`. Vemos isso na saída da primeira
instrução `println!`:

```text
leaf parent = None
```

Quando criarmos o nó `branch`, ele também terá uma nova referência `Weak<Node>`
no campo `parent` porque `branch` não tem nó pai. Ainda temos `leaf` como um dos
filhos de `branch`. Assim que tivermos a instância de `Node` em `branch`,
poderemos modificar `leaf` para lhe dar uma referência `Weak<Node>` a seu pai.
Usamos o método `borrow_mut` no `RefCell<Weak<Node>>` no campo `parent` de
`leaf` e depois usamos a função `Rc::downgrade` para criar uma referência
`Weak<Node>` a `branch` a partir do `Rc<Node>` em `branch`.

Quando imprimirmos o pai de `leaf` novamente, desta vez obteremos uma variante
`Some` que contém `branch`. Agora `leaf` pode acessar seu pai! Ao imprimir
`leaf`, também evitamos o ciclo que acabou causando um estouro da pilha como o
que tivemos na Listagem 15-26. As referências `Weak<Node>` são impressas como
`(Weak)`:

```text
leaf parent = Some(Node { value: 5, parent: RefCell { value: (Weak) },
children: RefCell { value: [Node { value: 3, parent: RefCell { value: (Weak) },
children: RefCell { value: [] } }] } })
```

A ausência de uma saída infinita indica que esse código não criou um ciclo de
referências. Também podemos constatar isso examinando os valores que obtemos ao
chamar `Rc::strong_count` e `Rc::weak_count`.

#### Visualização das mudanças em `strong_count` e `weak_count`

Vamos ver como os valores de `strong_count` e `weak_count` das instâncias de
`Rc<Node>` mudam criando um novo escopo interno e movendo a criação de `branch`
para esse escopo. Assim, podemos ver o que acontece quando `branch` é criado e
depois descartado ao sair de escopo. A Listagem 15-29 mostra as modificações.

<Listing number="15-29" file-name="src/main.rs" caption="Criação de `branch` em um escopo interno e análise das contagens de referências fortes e fracas">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-29/src/main.rs:here}}
```

</Listing>

Depois que `leaf` é criado, seu `Rc<Node>` tem uma contagem de referências
fortes de 1 e uma contagem de referências fracas de 0. No escopo interno,
criamos `branch` e o associamos a `leaf`. Quando imprimirmos as contagens nesse
ponto, o `Rc<Node>` em `branch` terá uma contagem de referências fortes de 1 e
uma contagem de referências fracas de 1 (pelo fato de `leaf.parent` apontar para
`branch` com um `Weak<Node>`). Quando imprimirmos as contagens em `leaf`,
veremos que ele terá uma contagem de referências fortes de 2 porque `branch`
agora tem um clone do `Rc<Node>` de `leaf` armazenado em `branch.children`, mas
ainda terá uma contagem de referências fracas de 0.

Quando o escopo interno termina, `branch` sai de escopo e a contagem de
referências fortes do `Rc<Node>` diminui para 0, por isso seu `Node` é
descartado. A contagem de referências fracas de 1 proveniente de `leaf.parent`
não tem influência sobre o descarte ou não de `Node`, portanto não temos nenhum
vazamento de memória!

Se tentarmos acessar o pai de `leaf` após o fim do escopo, obteremos `None`
novamente. No fim do programa, o `Rc<Node>` em `leaf` tem uma contagem de
referências fortes de 1 e uma contagem de referências fracas de 0 porque a
variável `leaf` voltou a ser a única referência ao `Rc<Node>`.

Toda a lógica que gerencia as contagens e o descarte de valores está incorporada
em `Rc<T>` e `Weak<T>` e em suas implementações da trait `Drop`. Ao especificar
que a relação de um filho com seu pai deve ser uma referência `Weak<T>` na
definição de `Node`, você pode fazer com que nós pais apontem para nós filhos e
vice-versa sem criar um ciclo de referências e vazamentos de memória.

## Resumo

Neste capítulo, vimos como usar ponteiros inteligentes para oferecer garantias e
fazer concessões diferentes das que o Rust faz por padrão com referências
comuns. O tipo `Box<T>` tem um tamanho conhecido e aponta para dados alocados no
heap. O tipo `Rc<T>` acompanha o número de referências a dados no heap para que
os dados possam ter vários proprietários. O tipo `RefCell<T>`, com sua
mutabilidade interior, nos dá um tipo que podemos usar quando precisamos de um
tipo imutável, mas temos que alterar um valor interno desse tipo. Ele também
impõe as regras de empréstimo em tempo de execução em vez de em tempo de
compilação.

Também discutimos as traits `Deref` e `Drop`, que viabilizam grande parte da
funcionalidade dos ponteiros inteligentes. Exploramos os ciclos de referências
que podem causar vazamentos de memória e como evitá-los usando `Weak<T>`.

Se este capítulo despertou seu interesse e você quer implementar seus próprios
ponteiros inteligentes, consulte [“The Rustonomicon”][nomicon] para obter mais
informações úteis.

A seguir, falaremos sobre concorrência em Rust. Você até conhecerá alguns novos
ponteiros inteligentes.

[nomicon]: ../nomicon/index.html
