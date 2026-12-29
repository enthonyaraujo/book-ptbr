## `RefCell<T>` e o padrão de mutabilidade interior

A _mutabilidade interior_ é um padrão de projeto em Rust que permite modificar
dados mesmo quando há referências imutáveis a esses dados. Normalmente, as
regras de empréstimo proíbem essa ação. Para modificar os dados, o padrão usa
código `unsafe` dentro de uma estrutura de dados para flexibilizar as regras
habituais do Rust que regem a mutação e o empréstimo. O código inseguro indica
ao compilador que estamos verificando as regras manualmente em vez de contar com
o compilador para verificá-las por nós. Discutiremos mais sobre código inseguro
no Capítulo 20.

Só podemos usar tipos que seguem o padrão de mutabilidade interior quando
conseguimos assegurar que as regras de empréstimo serão seguidas em tempo de
execução, mesmo que o compilador não possa garantir isso. O código `unsafe`
envolvido é então encapsulado em uma API segura, e o tipo externo continua
imutável.

Vamos explorar esse conceito examinando o tipo `RefCell<T>`, que segue o padrão
de mutabilidade interior.

<!-- Old headings. Do not remove or links may break. -->

<a id="enforcing-borrowing-rules-at-runtime-with-refcellt"></a>

### Aplicação das regras de empréstimo em tempo de execução

Ao contrário de `Rc<T>`, o tipo `RefCell<T>` representa o ownership exclusivo
dos dados que contém. Então, o que diferencia `RefCell<T>` de um tipo como
`Box<T>`? Lembre-se das regras de empréstimo que você aprendeu no Capítulo 4:

- A qualquer momento, você pode ter _ou_ uma referência mutável ou qualquer
  número de referências imutáveis (mas não ambas as coisas).
- As referências devem ser sempre válidas.

Com referências e `Box<T>`, os invariantes das regras de empréstimo são impostos
em tempo de compilação. Com `RefCell<T>`, esses invariantes são impostos _em
tempo de execução_. Com referências, se você violar essas regras, receberá um
erro do compilador. Com `RefCell<T>`, se violar essas regras, seu programa
entrará em pânico e será encerrado.

As vantagens de verificar as regras de empréstimo em tempo de compilação são que
os erros serão detectados mais cedo no processo de desenvolvimento e que não
haverá impacto no desempenho em tempo de execução, porque toda a análise é
concluída de antemão. Por esses motivos, verificar as regras de empréstimo em
tempo de compilação é a melhor escolha na maioria dos casos e, por isso, esse é
o padrão do Rust.

A vantagem de verificar as regras de empréstimo em tempo de execução é que,
assim, são permitidos certos cenários seguros quanto à memória que teriam sido
proibidos pelas verificações em tempo de compilação. A análise estática, como a
que o compilador Rust faz, é inerentemente conservadora. É impossível detectar
algumas propriedades do código analisando o próprio código. O exemplo mais
famoso é o problema da parada, que está fora do escopo deste livro, mas é um
tema interessante para pesquisar.

Como algumas análises são impossíveis, se o compilador Rust não puder ter
certeza de que o código obedece às regras de ownership, poderá rejeitar um
programa correto. É nesse sentido que ele é conservador. Se o Rust aceitasse um
programa incorreto, os usuários não poderiam confiar nas garantias que o Rust
oferece. No entanto, se o Rust rejeitar um programa correto, o programador terá
um inconveniente, mas nada de catastrófico poderá ocorrer. O tipo `RefCell<T>` é
útil quando você tem certeza de que seu código segue as regras de empréstimo,
mas o compilador não consegue entender nem garantir isso.

Assim como `Rc<T>`, `RefCell<T>` só deve ser usado em cenários com uma única
thread e dará um erro em tempo de compilação se você tentar usá-lo em um
contexto com várias threads. Falaremos sobre como obter a funcionalidade de
`RefCell<T>` em um programa com várias threads no Capítulo 16.

Vamos recapitular os motivos para escolher `Box<T>`, `Rc<T>` ou `RefCell<T>`:

- `Rc<T>` permite vários proprietários dos mesmos dados. `Box<T>` e `RefCell<T>`
  têm um único proprietário cada.
- `Box<T>` permite empréstimos imutáveis ou mutáveis verificados em tempo de
  compilação. `Rc<T>` permite apenas empréstimos imutáveis verificados em tempo
  de compilação. `RefCell<T>` permite empréstimos imutáveis ou mutáveis
  verificados em tempo de execução.
- Como `RefCell<T>` permite empréstimos mutáveis verificados em tempo de
  execução, você pode modificar o valor dentro do `RefCell<T>` mesmo quando o
  `RefCell<T>` é imutável.

Modificar o valor dentro de um valor imutável é o padrão de mutabilidade
interior. Vamos examinar uma situação em que a mutabilidade interior é útil e
ver como ela é possível.

<!-- Old headings. Do not remove or links may break. -->

<a id="interior-mutability-a-mutable-borrow-to-an-immutable-value"></a>

### Uso da mutabilidade interior

Uma consequência das regras de empréstimo é que, quando você tem um valor
imutável, não pode tomá-lo emprestado de forma mutável. Por exemplo, este código
não compilará:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/no-listing-01-cant-borrow-immutable-as-mutable/src/main.rs}}
```

Se tentasse compilar esse código, você receberia o seguinte erro:

```console
{{#include ../listings/ch15-smart-pointers/no-listing-01-cant-borrow-immutable-as-mutable/output.txt}}
```

No entanto, há situações em que seria útil um valor poder modificar a si mesmo
em seus métodos, mas parecer imutável para o restante do código. O código fora
dos métodos do valor não conseguiria modificá-lo. Usar `RefCell<T>` é uma forma
de obter mutabilidade interior, mas `RefCell<T>` não contorna por completo as
regras de empréstimo. O verificador de empréstimos do compilador permite essa
mutabilidade interior, e as regras de empréstimo passam a ser verificadas em
tempo de execução. Se você violar as regras, receberá um `panic!` em vez de um
erro do compilador.

Vamos trabalhar com um exemplo prático em que podemos usar `RefCell<T>` para
modificar um valor imutável e ver por que isso é útil.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-use-case-for-interior-mutability-mock-objects"></a>

#### Testes com objetos simulados

Às vezes, durante os testes, um programador usa um tipo no lugar de outro para
observar determinado comportamento e verificar por meio de asserções se ele está
implementado corretamente. Esse tipo substituto é chamado de _dublê de teste_.
Pense em um dublê de cinema, em que uma pessoa substitui um ator para fazer uma
cena especialmente difícil. Os dublês de teste substituem outros tipos quando
executamos testes. _Objetos mock_ são tipos específicos de dublês de teste que
registram o que acontece durante um teste para que você possa verificar por meio
de asserções se as ações corretas ocorreram.

O Rust não tem objetos no mesmo sentido em que outras linguagens têm, nem tem
uma funcionalidade de objetos mock incorporada à biblioteca padrão como algumas
outras linguagens. No entanto, é perfeitamente possível criar uma struct que
sirva às mesmas finalidades de um objeto mock.

Este é o cenário que testaremos: criaremos uma biblioteca que acompanha um valor
em relação a um valor máximo e envia mensagens com base na proximidade do valor
atual em relação ao máximo. Essa biblioteca poderia ser usada, por exemplo, para
acompanhar a cota de chamadas de API que um usuário tem permissão para fazer.

Nossa biblioteca fornecerá apenas a funcionalidade de acompanhar a proximidade
de um valor em relação ao máximo e determinar quais devem ser as mensagens em
cada momento. Caberá às aplicações que usarem nossa biblioteca fornecer o
mecanismo de envio das mensagens. A aplicação poderá mostrar a mensagem
diretamente ao usuário, enviar um e-mail, enviar uma mensagem de texto ou fazer
outra coisa. A biblioteca não precisa conhecer esse detalhe. Tudo de que ela
precisa é de algo que implemente uma trait que forneceremos, chamada
`Messenger`. A Listagem 15-20 mostra o código da biblioteca.

<Listing number="15-20" file-name="src/lib.rs" caption="Uma biblioteca para acompanhar a proximidade de um valor em relação a um valor máximo e avisar quando o valor atingir determinados níveis">

```rust,noplayground
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-20/src/lib.rs}}
```

</Listing>

Uma parte importante desse código é que a trait `Messenger` tem um método
chamado `send` que recebe uma referência imutável a `self` e o texto da
mensagem. Essa trait é a interface que nosso objeto mock precisa implementar
para que o mock possa ser usado da mesma forma que um objeto real. A outra parte
importante é que queremos testar o comportamento do método `set_value` de
`LimitTracker`. Podemos alterar o que passamos para o parâmetro `value`, mas
`set_value` não retorna nada sobre o que possamos fazer asserções. Queremos
poder afirmar que, se criarmos um `LimitTracker` com algo que implemente a trait
`Messenger` e um valor específico para `max`, o mensageiro receberá a instrução
de enviar as mensagens apropriadas quando passarmos números diferentes para
`value`.

Precisamos de um objeto mock que, em vez de enviar um e-mail ou uma mensagem de
texto quando chamarmos `send`, apenas registre as mensagens que receber a
instrução de enviar. Podemos criar uma nova instância do objeto mock, criar um
`LimitTracker` que use o objeto mock, chamar o método `set_value` em
`LimitTracker` e depois verificar se o objeto mock tem as mensagens que
esperamos. A Listagem 15-21 mostra uma tentativa de implementar um objeto mock
para fazer exatamente isso, mas o verificador de empréstimos não permitirá.

<Listing number="15-21" file-name="src/lib.rs" caption="Uma tentativa de implementar um `MockMessenger` que o verificador de empréstimos não permite">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-21/src/lib.rs:here}}
```

</Listing>

Esse código de teste define uma struct `MockMessenger` que tem um campo
`sent_messages` com um `Vec` de valores de `String` para registrar as mensagens
que ela é instruída a enviar. Também definimos uma função associada `new` para
facilitar a criação de novos valores de `MockMessenger` que comecem com uma
lista de mensagens vazia. Em seguida, implementamos a trait `Messenger` para
`MockMessenger` para podermos fornecer um `MockMessenger` a um `LimitTracker`.
Na definição do método `send`, pegamos a mensagem passada como parâmetro e a
armazenamos na lista que o `MockMessenger` mantém em `sent_messages`.

No teste, verificamos o que acontece quando o `LimitTracker` recebe a instrução
de definir `value` como algo superior a 75 por cento do valor de `max`.
Primeiro, criamos um novo `MockMessenger`, que começará com uma lista de
mensagens vazia. Em seguida, criamos um novo `LimitTracker` e fornecemos a ele
uma referência ao novo `MockMessenger` e um valor de `max` igual a `100`.
Chamamos o método `set_value` no `LimitTracker` com o valor `80`, que é mais de
75 por cento de 100. Depois, afirmamos que a lista de mensagens que o
`MockMessenger` mantém agora deve conter uma mensagem.

No entanto, há um problema com esse teste, como mostramos aqui:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-21/output.txt}}
```

Não podemos modificar o `MockMessenger` para registrar as mensagens porque o
método `send` recebe uma referência imutável a `self`. Também não podemos seguir
a sugestão do texto do erro de usar `&mut self` tanto no método do `impl` quanto
na definição da trait. Não queremos alterar a trait `Messenger` apenas para
fazer testes. Em vez disso, precisamos encontrar uma forma de fazer nosso código
de teste funcionar corretamente com o projeto que já temos.

Essa é uma situação em que a mutabilidade interior pode ajudar! Armazenaremos
`sent_messages` dentro de um `RefCell<T>`, e então o método `send` poderá
modificar `sent_messages` para armazenar as mensagens que vimos. A Listagem
15-22 mostra como fica.

<Listing number="15-22" file-name="src/lib.rs" caption="Uso de `RefCell<T>` para modificar um valor interno enquanto o valor externo é considerado imutável">

```rust,noplayground
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-22/src/lib.rs:here}}
```

</Listing>

O campo `sent_messages` agora é do tipo `RefCell<Vec<String>>` em vez de
`Vec<String>`. Na função `new`, criamos uma nova instância de
`RefCell<Vec<String>>` em torno do vetor vazio.

Na implementação do método `send`, o primeiro parâmetro ainda é um empréstimo
imutável de `self`, o que corresponde à definição da trait. Chamamos
`borrow_mut` no `RefCell<Vec<String>>` em `self.sent_messages` para obter uma
referência mutável ao valor dentro do `RefCell<Vec<String>>`, que é o vetor.
Podemos então chamar `push` na referência mutável ao vetor para registrar as
mensagens enviadas durante o teste.

A última alteração que precisamos fazer é na asserção. Para ver quantos itens há
no vetor interno, chamamos `borrow` no `RefCell<Vec<String>>` para obter uma
referência imutável ao vetor.

Agora que você viu como usar `RefCell<T>`, vamos examinar mais a fundo como ele
funciona!

<!-- Old headings. Do not remove or links may break. -->

<a id="keeping-track-of-borrows-at-runtime-with-refcellt"></a>

#### Acompanhamento de empréstimos em tempo de execução

Ao criar referências imutáveis e mutáveis, usamos as sintaxes `&` e `&mut`,
respectivamente. Com `RefCell<T>`, usamos os métodos `borrow` e `borrow_mut`,
que fazem parte da API segura de `RefCell<T>`. O método `borrow` retorna o tipo
de ponteiro inteligente `Ref<T>`, e `borrow_mut` retorna o tipo de ponteiro
inteligente `RefMut<T>`. Ambos os tipos implementam `Deref`, por isso podemos
tratá-los como referências comuns.

O `RefCell<T>` acompanha quantos ponteiros inteligentes `Ref<T>` e `RefMut<T>`
estão ativos no momento. Sempre que chamamos `borrow`, o `RefCell<T>` aumenta a
contagem de empréstimos imutáveis ativos. Quando um valor de `Ref<T>` sai de
escopo, a contagem de empréstimos imutáveis diminui em 1. Assim como as regras
de empréstimo em tempo de compilação, `RefCell<T>` permite que tenhamos vários
empréstimos imutáveis ou um empréstimo mutável a qualquer momento.

Se tentarmos violar essas regras, em vez de recebermos um erro do compilador
como aconteceria com referências, a implementação de `RefCell<T>` entrará em
pânico em tempo de execução. A Listagem 15-23 mostra uma modificação da
implementação de `send` da Listagem 15-22. Estamos tentando deliberadamente
criar dois empréstimos mutáveis ativos no mesmo escopo para ilustrar que
`RefCell<T>` nos impede de fazer isso em tempo de execução.

<Listing number="15-23" file-name="src/lib.rs" caption="Criação de duas referências mutáveis no mesmo escopo para ver que `RefCell<T>` entrará em pânico">

```rust,ignore,panics
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-23/src/lib.rs:here}}
```

</Listing>

Criamos uma variável `one_borrow` para o ponteiro inteligente `RefMut<T>`
retornado por `borrow_mut`. Em seguida, criamos outro empréstimo mutável da
mesma maneira na variável `two_borrow`. Isso resulta em duas referências
mutáveis no mesmo escopo, o que não é permitido. Quando executarmos os testes da
nossa biblioteca, o código da Listagem 15-23 compilará sem nenhum erro, mas o
teste falhará:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-23/output.txt}}
```

Observe que o código entrou em pânico com a mensagem `already borrowed:
BorrowMutError`. É assim que `RefCell<T>` trata violações das regras de
empréstimo em tempo de execução.

Optar por detectar erros de empréstimo em tempo de execução em vez de em tempo
de compilação, como fizemos aqui, significa que você pode acabar descobrindo
erros no código mais tarde no processo de desenvolvimento, talvez só depois de
colocar o código em produção. Além disso, seu código sofreria uma pequena
penalidade de desempenho em tempo de execução por acompanhar os empréstimos em
tempo de execução em vez de em tempo de compilação. No entanto, usar
`RefCell<T>` permite escrever um objeto mock capaz de modificar a si mesmo para
registrar as mensagens que viu enquanto você o usa em um contexto em que só são
permitidos valores imutáveis. Apesar dessas desvantagens, você pode usar
`RefCell<T>` para obter mais funcionalidades do que as referências comuns
oferecem.

<!-- Old headings. Do not remove or links may break. -->

<a id="having-multiple-owners-of-mutable-data-by-combining-rc-t-and-ref-cell-t"></a>
<a id="allowing-multiple-owners-of-mutable-data-with-rct-and-refcellt"></a>

### Como permitir vários proprietários de dados mutáveis

Uma maneira comum de usar `RefCell<T>` é em combinação com `Rc<T>`. Lembre-se de
que `Rc<T>` permite ter vários proprietários de determinados dados, mas só dá
acesso imutável a esses dados. Se você tiver um `Rc<T>` que contenha um
`RefCell<T>`, poderá obter um valor que pode ter vários proprietários _e_ que
você pode modificar!

Por exemplo, lembre-se da lista cons da Listagem 15-18, em que usamos `Rc<T>`
para permitir que várias listas compartilhassem o ownership de outra lista. Como
`Rc<T>` contém apenas valores imutáveis, não podemos alterar nenhum dos valores
da lista depois de criá-los. Vamos adicionar `RefCell<T>` por sua capacidade de
alterar os valores nas listas. A Listagem 15-24 mostra que, usando um
`RefCell<T>` na definição de `Cons`, podemos modificar o valor armazenado em
todas as listas.

<Listing number="15-24" file-name="src/main.rs" caption="Uso de `Rc<RefCell<i32>>` para criar uma `List` que podemos modificar">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-24/src/main.rs}}
```

</Listing>

Criamos um valor que é uma instância de `Rc<RefCell<i32>>` e o armazenamos em
uma variável chamada `value` para podermos acessá-lo diretamente mais tarde.
Depois, criamos uma `List` em `a` com uma variante `Cons` que contém `value`.
Precisamos clonar `value` para que tanto `a` quanto `value` tenham o ownership
do valor interno `5`, em vez de transferir o ownership de `value` para `a` ou
fazer com que `a` tome emprestado de `value`.

Envolvemos a lista `a` em um `Rc<T>` para que, quando criarmos as listas `b` e
`c`, ambas possam fazer referência a `a`, como fizemos na Listagem 15-18.

Depois de criar as listas em `a`, `b` e `c`, queremos somar 10 ao valor em
`value`. Fazemos isso chamando `borrow_mut` em `value`, o que usa o recurso de
desreferenciação automática que discutimos em [“Onde está o operador
`->`?”][wheres-the---operator]<!-- ignore --> no Capítulo 5 para desreferenciar
o `Rc<T>` e chegar ao valor interno de `RefCell<T>`. O método `borrow_mut`
retorna um ponteiro inteligente `RefMut<T>`, e usamos o operador de
desreferenciação nele e alteramos o valor interno.

Quando imprimimos `a`, `b` e `c`, podemos ver que todas as listas têm o valor
modificado de `15` em vez de `5`:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-24/output.txt}}
```

Essa técnica é muito interessante! Ao usar `RefCell<T>`, temos um valor de
`List` que, visto de fora, é imutável. Mas podemos usar os métodos de
`RefCell<T>` que dão acesso à sua mutabilidade interior para que possamos
modificar nossos dados quando precisarmos. As verificações das regras de
empréstimo em tempo de execução nos protegem de condições de corrida de dados, e
às vezes vale a pena trocar um pouco de velocidade por essa flexibilidade em
nossas estruturas de dados. Observe que `RefCell<T>` não funciona em código com
várias threads! `Mutex<T>` é a versão de `RefCell<T>` segura para uso com várias
threads, e discutiremos `Mutex<T>` no Capítulo 16.

[wheres-the---operator]: ch05-03-method-syntax.html#wheres-the---operator
