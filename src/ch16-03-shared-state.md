## Concorrência com estado compartilhado

A passagem de mensagens é uma boa forma de lidar com a concorrência, mas não é a
única. Outro método seria permitir que várias threads acessassem os mesmos dados
compartilhados. Considere novamente este trecho do lema da documentação da
linguagem Go: “Não se comunique compartilhando memória.”

Como seria a comunicação por compartilhamento de memória? Além disso, por que os
entusiastas da passagem de mensagens recomendariam não usar o compartilhamento
de memória?

De certa forma, os canais em qualquer linguagem de programação se assemelham ao
ownership exclusivo porque, uma vez que você transfere um valor por um canal,
não deve mais usar esse valor. A concorrência com memória compartilhada é como o
ownership múltiplo. Várias threads podem acessar o mesmo local de memória ao
mesmo tempo. Como você viu no Capítulo 15, em que os ponteiros inteligentes
viabilizaram o ownership múltiplo, ter vários proprietários pode aumentar a
complexidade porque é preciso gerenciar esses diferentes proprietários. O
sistema de tipos e as regras de ownership do Rust ajudam muito a fazer esse
gerenciamento corretamente. Como exemplo, vamos examinar os mutexes, uma das
primitivas de concorrência mais comuns para memória compartilhada.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-mutexes-to-allow-access-to-data-from-one-thread-at-a-time"></a>

### Controle de acesso com mutexes

_Mutex_ é uma abreviação de _mutual exclusion_ (exclusão mútua), pois um mutex
permite que apenas uma thread por vez acesse determinados dados. Para acessar os
dados em um mutex, uma thread precisa primeiro sinalizar que deseja acesso
solicitando a aquisição do lock do mutex. O _lock_ é uma estrutura de dados que
faz parte do mutex e registra quem tem acesso exclusivo aos dados no momento.
Por isso, dizemos que o mutex _protege_ os dados que contém por meio do sistema
de locks.

Os mutexes têm fama de ser difíceis de usar porque você precisa se lembrar de
duas regras:

1. Você deve tentar adquirir o lock antes de usar os dados.
2. Quando terminar de usar os dados que o mutex protege, você deve
   desbloqueá-los para que outras threads possam adquirir o lock.

Como metáfora do mundo real para um mutex, imagine um debate em uma conferência
com apenas um microfone. Antes de poder falar, cada participante precisa pedir o
microfone ou sinalizar que quer usá-lo. Quando o recebe, pode falar pelo tempo
que quiser e depois passar o microfone ao próximo participante que pedir a
palavra. Se um participante se esquecer de passar o microfone adiante quando
terminar de usá-lo, ninguém mais conseguirá falar. Se algo der errado no
gerenciamento do microfone compartilhado, o debate não funcionará como
planejado!

Pode ser incrivelmente complicado acertar o gerenciamento de mutexes, e é por
isso que tantas pessoas são entusiastas dos canais. No entanto, graças ao
sistema de tipos e às regras de ownership do Rust, não há como errar ao bloquear
e desbloquear.

#### A API de `Mutex<T>`

Como exemplo de uso de um mutex, vamos começar usando um mutex em um contexto
com uma única thread, como mostra a Listagem 16-12.

<Listing number="16-12" file-name="src/main.rs" caption="Exploração da API de `Mutex<T>` em um contexto com uma única thread para simplificar">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-12/src/main.rs}}
```

</Listing>

Como fazemos com muitos tipos, criamos um `Mutex<T>` usando a função associada
`new`. Para acessar os dados dentro do mutex, usamos o método `lock` para
adquirir o lock. Essa chamada bloqueará a thread atual de modo que ela não possa
realizar nenhum trabalho até chegar nossa vez de ter o lock.

A chamada a `lock` falharia se outra thread que detivesse o lock entrasse em
pânico. Nesse caso, ninguém jamais conseguiria obter o lock, por isso optamos
por chamar `unwrap` e fazer essa thread entrar em pânico se estivermos nessa
situação.

Depois de adquirir o lock, podemos tratar o valor de retorno, chamado de `num`
nesse caso, como uma referência mutável aos dados internos. O sistema de tipos
garante que adquiramos um lock antes de usar o valor em `m`. O tipo de `m` é
`Mutex<i32>`, e não `i32`, portanto _precisamos_ chamar `lock` para poder usar o
valor `i32`. Não podemos nos esquecer disso, pois, caso contrário, o sistema de
tipos não nos deixará acessar o `i32` interno.

A chamada a `lock` retorna um tipo chamado `MutexGuard`, envolvido em um
`LockResult` que tratamos com a chamada a `unwrap`. O tipo `MutexGuard`
implementa `Deref` para apontar para nossos dados internos. O tipo também tem
uma implementação de `Drop` que libera o lock automaticamente quando um
`MutexGuard` sai de escopo, o que acontece no fim do escopo interno. Assim, não
corremos o risco de esquecer de liberar o lock e impedir que outras threads usem
o mutex, porque a liberação do lock acontece automaticamente.

Depois de descartar o lock, podemos imprimir o valor do mutex e ver que
conseguimos alterar o `i32` interno para `6`.

<!-- Old headings. Do not remove or links may break. -->

<a id="sharing-a-mutext-between-multiple-threads"></a>

#### Shared Access to `Mutex<T>`

Agora vamos tentar compartilhar um valor entre várias threads usando `Mutex<T>`.
Criaremos 10 threads e faremos com que cada uma incremente o valor de um
contador em 1, de modo que ele passe de 0 para 10. O exemplo da Listagem 16-13
terá um erro do compilador, e usaremos esse erro para aprender mais sobre o uso
de `Mutex<T>` e como o Rust nos ajuda a usá-lo corretamente.

<Listing number="16-13" file-name="src/main.rs" caption="Dez threads, cada uma incrementando um contador protegido por um `Mutex<T>`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-13/src/main.rs}}
```

</Listing>

Criamos uma variável `counter` para armazenar um `i32` dentro de um `Mutex<T>`,
como fizemos na Listagem 16-12. Em seguida, criamos 10 threads iterando sobre um
intervalo de números. Usamos `thread::spawn` e fornecemos a todas as threads a
mesma closure, que move o contador para a thread, adquire um lock no `Mutex<T>`
chamando o método `lock` e depois soma 1 ao valor no mutex. Quando uma thread
termina de executar sua closure, `num` sai de escopo e libera o lock para que
outra thread possa adquiri-lo.

Na thread principal, reunimos todos os identificadores de junção. Depois, como
fizemos na Listagem 16-2, chamamos `join` em cada identificador para garantir
que todas as threads terminem. Nesse ponto, a thread principal adquirirá o lock
e imprimirá o resultado desse programa.

Já demos a entender que esse exemplo não compilaria. Agora vamos descobrir por
quê!

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-13/output.txt}}
```

A mensagem de erro diz que o valor de `counter` foi movido na iteração anterior
do laço. O Rust está nos dizendo que não podemos mover o ownership do lock
`counter` para várias threads. Vamos corrigir o erro do compilador com o método
de ownership múltiplo que discutimos no Capítulo 15.

#### Vários proprietários com várias threads

No Capítulo 15, demos um valor a vários proprietários usando o ponteiro
inteligente `Rc<T>` para criar um valor com contagem de referências. Vamos fazer
o mesmo aqui e ver o que acontece. Envolveremos o `Mutex<T>` em um `Rc<T>` na
Listagem 16-14 e clonaremos o `Rc<T>` antes de mover o ownership para a thread.

<Listing number="16-14" file-name="src/main.rs" caption="Tentativa de usar `Rc<T>` para permitir que várias threads sejam proprietárias do `Mutex<T>`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-14/src/main.rs}}
```

</Listing>

Mais uma vez, compilamos e recebemos... erros diferentes! O compilador está nos
ensinando muita coisa:

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-14/output.txt}}
```

Nossa, como essa mensagem de erro é longa! Esta é a parte importante em que
devemos nos concentrar:
`` `Rc<Mutex<i32>>` cannot be sent between threads safely ``. O compilador
também nos diz o motivo: `` the trait `Send` is not implemented for
`Rc<Mutex<i32>>` ``. Falaremos sobre `Send` na próxima seção. É uma das traits
que garantem que os tipos que usamos com threads sejam destinados ao uso em
situações de concorrência.

Infelizmente, não é seguro compartilhar `Rc<T>` entre threads. Ao gerenciar a
contagem de referências, `Rc<T>` incrementa a contagem a cada chamada a `clone`
e a decrementa quando cada clone é descartado. Mas não usa nenhuma primitiva de
concorrência para garantir que as alterações na contagem não possam ser
interrompidas por outra thread. Isso poderia levar a contagens incorretas, bugs
sutis que, por sua vez, poderiam levar a vazamentos de memória ou ao descarte de
um valor antes de terminarmos de usá-lo. Precisamos de um tipo exatamente igual
a `Rc<T>`, mas que altere a contagem de referências de forma segura para uso com
várias threads.

#### Contagem atômica de referências com `Arc<T>`

Felizmente, `Arc<T>` _é_ um tipo como `Rc<T>` que pode ser usado com segurança
em situações de concorrência. A letra _a_ significa _atômico_, ou seja, trata-se
de um tipo com _contagem atômica de referências_. Os tipos atômicos são outra
espécie de primitiva de concorrência que não abordaremos em detalhes aqui.
Consulte a documentação de [`std::sync::atomic`][atomic]<!-- ignore --> na
biblioteca padrão para obter mais detalhes. Neste ponto, você só precisa saber
que os tipos atômicos funcionam como tipos primitivos, mas podem ser
compartilhados com segurança entre threads.

Você talvez se pergunte então por que nem todos os tipos primitivos são atômicos
e por que os tipos da biblioteca padrão não são implementados para usar `Arc<T>`
por padrão. O motivo é que a segurança no uso de várias threads tem um custo de
desempenho que você só quer pagar quando realmente precisa. Se você está apenas
realizando operações sobre valores dentro de uma única thread, seu código pode
ser executado mais rápido se não tiver que impor as garantias que os tipos
atômicos oferecem.

Vamos voltar ao nosso exemplo. Como `Arc<T>` e `Rc<T>` têm a mesma API,
corrigimos nosso programa alterando a linha de `use`, a chamada a `new` e a
chamada a `clone`. O código da Listagem 16-15 finalmente compilará e será
executado.

<Listing number="16-15" file-name="src/main.rs" caption="Uso de um `Arc<T>` para envolver o `Mutex<T>` e poder compartilhar o ownership entre várias threads">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-15/src/main.rs}}
```

</Listing>

Esse código imprimirá o seguinte:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Result: 10
```

Conseguimos! Contamos de 0 a 10, o que talvez não pareça muito impressionante,
mas nos ensinou bastante sobre `Mutex<T>` e a segurança no uso de várias
threads. Você também poderia usar a estrutura desse programa para realizar
operações mais complicadas do que simplesmente incrementar um contador. Com essa
estratégia, você pode dividir um cálculo em partes independentes, distribuir
essas partes entre threads e depois usar um `Mutex<T>` para que cada thread
atualize o resultado final com sua parte.

Observe que, se você estiver realizando operações numéricas simples, há tipos
mais simples do que os tipos `Mutex<T>` disponíveis no [módulo
`std::sync::atomic` da biblioteca padrão][atomic]<!-- ignore -->. Esses tipos
fornecem acesso seguro, concorrente e atômico a tipos primitivos. Optamos por
usar `Mutex<T>` com um tipo primitivo neste exemplo para podermos nos concentrar
no funcionamento de `Mutex<T>`.

<!-- Old headings. Do not remove or links may break. -->

<a id="similarities-between-refcelltrct-and-mutextarct"></a>

### Comparação de `RefCell<T>`/`Rc<T>` com `Mutex<T>`/`Arc<T>`

Você deve ter notado que `counter` é imutável, mas que conseguimos obter uma
referência mutável ao valor dentro dele. Isso significa que `Mutex<T>` oferece
mutabilidade interior, assim como a família `Cell`. Da mesma forma que usamos
`RefCell<T>` no Capítulo 15 para poder modificar o conteúdo de um `Rc<T>`,
usamos `Mutex<T>` para modificar o conteúdo de um `Arc<T>`.

Outro detalhe a observar é que o Rust não pode proteger você de todos os tipos
de erros de lógica ao usar `Mutex<T>`. Lembre-se de que, no Capítulo 15, o uso
de `Rc<T>` trazia o risco de criar ciclos de referências em que dois valores de
`Rc<T>` se referem um ao outro, causando vazamentos de memória. De maneira
semelhante, `Mutex<T>` traz o risco de criar _deadlocks_. Eles ocorrem quando
uma operação precisa bloquear dois recursos e duas threads já adquiriram um dos
locks cada uma, fazendo com que esperem uma pela outra para sempre. Se você
tiver interesse em deadlocks, tente criar um programa Rust que tenha um
deadlock. Depois, pesquise estratégias de mitigação de deadlocks para mutexes em
qualquer linguagem e experimente implementá-las em Rust. A documentação da API
da biblioteca padrão para `Mutex<T>` e `MutexGuard` oferece informações úteis.

Concluiremos este capítulo falando sobre as traits `Send` e `Sync` e como
podemos usá-las com tipos personalizados.

[atomic]: ../std/sync/atomic/index.html
