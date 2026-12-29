## Uso de threads para executar código simultaneamente

Na maioria dos sistemas operacionais atuais, o código de um programa em execução
roda em um _processo_, e o sistema operacional gerencia vários processos ao
mesmo tempo. Dentro de um programa, você também pode ter partes independentes
que são executadas simultaneamente. Os recursos que executam essas partes
independentes são chamados de _threads_. Por exemplo, um servidor web poderia
ter várias threads para poder responder a mais de uma requisição ao mesmo tempo.

Dividir a computação do programa em várias threads para executar várias tarefas
ao mesmo tempo pode melhorar o desempenho, mas também aumenta a complexidade.
Como as threads podem ser executadas simultaneamente, não há nenhuma garantia
inerente quanto à ordem em que os trechos do código em threads diferentes serão
executados. Isso pode levar a problemas como:

- Condições de corrida, em que as threads acessam dados ou recursos em uma ordem
  inconsistente
- Deadlocks, em que duas threads aguardam uma pela outra, impedindo que ambas
  prossigam
- Bugs que só ocorrem em certas situações e são difíceis de reproduzir e
  corrigir de maneira confiável

O Rust tenta atenuar os efeitos negativos do uso de threads, mas programar em um
contexto com várias threads ainda exige reflexão cuidadosa e uma estrutura de
código diferente da usada em programas executados em uma única thread.

As linguagens de programação implementam threads de algumas maneiras diferentes,
e muitos sistemas operacionais fornecem uma API que a linguagem de programação
pode chamar para criar novas threads. A biblioteca padrão do Rust usa um modelo
_1:1_ de implementação de threads, no qual um programa usa uma thread do sistema
operacional para cada thread da linguagem. Há crates que implementam outros
modelos de uso de threads que fazem concessões diferentes das do modelo 1:1. (O
sistema assíncrono do Rust, que veremos no próximo capítulo, também oferece
outra abordagem à concorrência.)

### Creating a New Thread with `spawn`

Para criar uma nova thread, chamamos a função `thread::spawn` e passamos a ela
uma closure (falamos sobre closures no Capítulo 13) que contém o código que
queremos executar na nova thread. O exemplo da Listagem 16-1 imprime um texto a
partir de uma thread principal e outro texto a partir de uma nova thread.

<Listing number="16-1" file-name="src/main.rs" caption="Criação de uma nova thread para imprimir uma coisa enquanto a thread principal imprime outra">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-01/src/main.rs}}
```

</Listing>

Observe que, quando a thread principal de um programa Rust termina, todas as
threads criadas são encerradas, tenham ou não terminado sua execução. A saída
desse programa pode ser um pouco diferente a cada vez, mas será semelhante à
seguinte:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the main thread!
hi number 1 from the spawned thread!
hi number 2 from the main thread!
hi number 2 from the spawned thread!
hi number 3 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the main thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
```

As chamadas a `thread::sleep` forçam uma thread a interromper sua execução por
um curto período, permitindo que outra thread seja executada. As threads
provavelmente se alternarão, mas isso não é garantido. Depende de como o sistema
operacional escalona as threads. Nessa execução, a thread principal imprimiu
primeiro, embora a instrução de impressão da thread criada apareça primeiro no
código. E, embora tenhamos instruído a thread criada a imprimir até que `i`
fosse `9`, ela só chegou a `5` antes de a thread principal ser encerrada.

Se você executar esse código e vir apenas a saída da thread principal ou não vir
nenhuma sobreposição, experimente aumentar os números nos intervalos para criar
mais oportunidades de o sistema operacional alternar entre as threads.

<!-- Old headings. Do not remove or links may break. -->

<a id="waiting-for-all-threads-to-finish-using-join-handles"></a>

### Waiting for All Threads to Finish

Na maioria das vezes, o código da Listagem 16-1 interrompe a thread criada
prematuramente devido ao término da thread principal. Além disso, como não há
garantia quanto à ordem de execução das threads, nem sequer podemos garantir que
a thread criada chegará a ser executada!

Podemos resolver o problema de a thread criada não ser executada ou terminar
prematuramente salvando o valor de retorno de `thread::spawn` em uma variável. O
tipo de retorno de `thread::spawn` é `JoinHandle<T>`. Um `JoinHandle<T>` é um
valor com ownership que, quando chamamos nele o método `join`, espera que sua
thread termine. A Listagem 16-2 mostra como usar o `JoinHandle<T>` da thread que
criamos na Listagem 16-1 e como chamar `join` para garantir que a thread criada
termine antes de `main` ser encerrada.

<Listing number="16-2" file-name="src/main.rs" caption="Armazenamento de um `JoinHandle<T>` retornado por `thread::spawn` para garantir que a thread seja executada até o fim">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-02/src/main.rs}}
```

</Listing>

Chamar `join` no identificador bloqueia a thread em execução até que a thread
representada pelo identificador termine. _Bloquear_ uma thread significa
impedi-la de realizar trabalho ou de encerrar sua execução. Como colocamos a
chamada a `join` depois do laço `for` da thread principal, executar a Listagem
16-2 deve produzir uma saída semelhante a esta:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 1 from the spawned thread!
hi number 3 from the main thread!
hi number 2 from the spawned thread!
hi number 4 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
```

As duas threads continuam se alternando, mas a thread principal espera por causa
da chamada a `handle.join()` e só termina quando a thread criada termina.

Mas vamos ver o que acontece se movermos `handle.join()` para antes do laço
`for` em `main`, assim:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/no-listing-01-join-too-early/src/main.rs}}
```

</Listing>

A thread principal esperará que a thread criada termine e só depois executará
seu laço `for`, por isso a saída deixará de ser intercalada, como mostramos
aqui:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the spawned thread!
hi number 2 from the spawned thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 3 from the main thread!
hi number 4 from the main thread!
```

Pequenos detalhes, como o local em que `join` é chamado, podem influenciar se as
threads serão ou não executadas ao mesmo tempo.

### Using `move` Closures with Threads

Usaremos com frequência a palavra-chave `move` com closures passadas a
`thread::spawn` porque, assim, a closure assumirá o ownership dos valores que
usa do ambiente, transferindo o ownership desses valores de uma thread para
outra. Em [“Captura de referências ou transferência de
ownership”][capture]<!-- ignore
--> no Capítulo 13, discutimos `move` no contexto das closures. Agora nos
concentraremos mais na interação entre `move` e `thread::spawn`.

Observe na Listagem 16-1 que a closure que passamos a `thread::spawn` não recebe
argumentos. Não estamos usando nenhum dado da thread principal no código da
thread criada. Para usar dados da thread principal na thread criada, a closure
da thread criada deve capturar os valores de que precisa. A Listagem 16-3 mostra
uma tentativa de criar um vetor na thread principal e usá-lo na thread criada.
No entanto, isso ainda não funcionará, como você verá em breve.

<Listing number="16-3" file-name="src/main.rs" caption="Tentativa de usar em outra thread um vetor criado pela thread principal">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-03/src/main.rs}}
```

</Listing>

A closure usa `v`, por isso capturará `v` e fará com que ele passe a fazer parte
do ambiente da closure. Como `thread::spawn` executa essa closure em uma nova
thread, deveríamos conseguir acessar `v` dentro dessa nova thread. Mas, quando
compilamos esse exemplo, recebemos o seguinte erro:

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-03/output.txt}}
```

O Rust _infere_ como capturar `v` e, como `println!` só precisa de uma
referência a `v`, a closure tenta tomar `v` emprestado. No entanto, há um
problema. O Rust não consegue determinar por quanto tempo a thread criada será
executada, portanto não sabe se a referência a `v` será sempre válida.

A Listagem 16-4 apresenta um cenário em que é mais provável que uma referência a
`v` não seja válida.

<Listing number="16-4" file-name="src/main.rs" caption="Uma thread com uma closure que tenta capturar uma referência a `v` de uma thread principal que descarta `v`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-04/src/main.rs}}
```

</Listing>

Se o Rust nos permitisse executar esse código, haveria a possibilidade de a
thread criada ser colocada imediatamente em segundo plano sem sequer ser
executada. A thread criada contém uma referência a `v`, mas a thread principal
descarta `v` imediatamente usando a função `drop` que discutimos no Capítulo 15.
Então, quando a thread criada começa a ser executada, `v` já não é válido,
portanto uma referência a ele também é inválida. Ah, não!

Para corrigir o erro do compilador na Listagem 16-3, podemos seguir a orientação
da mensagem de erro:

<!-- manual-regeneration
after automatic regeneration, look at listings/ch16-fearless-concurrency/listing-16-03/output.txt and copy the relevant part
-->

```text
help: to force the closure to take ownership of `v` (and any other referenced variables), use the `move` keyword
  |
6 |     let handle = thread::spawn(move || {
  |                                ++++
```

Ao adicionar a palavra-chave `move` antes da closure, forçamos a closure a
assumir o ownership dos valores que usa em vez de permitir que o Rust infira que
ela deve tomar os valores emprestados. A modificação da Listagem 16-3 mostrada
na Listagem 16-5 compilará e será executada como pretendemos.

<Listing number="16-5" file-name="src/main.rs" caption="Uso da palavra-chave `move` para forçar uma closure a assumir o ownership dos valores que usa">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-05/src/main.rs}}
```

</Listing>

Podemos nos sentir tentados a fazer o mesmo para corrigir o código da Listagem
16-4, em que a thread principal chamou `drop`, usando uma closure `move`. No
entanto, essa correção não funcionará porque o que a Listagem 16-4 tenta fazer é
proibido por outro motivo. Se adicionássemos `move` à closure, moveríamos `v`
para o ambiente da closure e já não poderíamos chamar `drop` nele na thread
principal. Em vez disso, receberíamos este erro do compilador:

```console
{{#include ../listings/ch16-fearless-concurrency/output-only-01-move-drop/output.txt}}
```

As regras de ownership do Rust nos salvaram de novo! Recebemos um erro no código
da Listagem 16-3 porque o Rust estava sendo conservador e apenas tomando `v`
emprestado para a thread, o que significava que a thread principal poderia, em
teoria, invalidar a referência da thread criada. Ao instruir o Rust a mover o
ownership de `v` para a thread criada, garantimos ao Rust que a thread principal
não usará mais `v`. Se alterarmos a Listagem 16-4 da mesma maneira, estaremos
violando as regras de ownership ao tentar usar `v` na thread principal. A
palavra-chave `move` se sobrepõe ao comportamento conservador padrão do Rust de
tomar valores emprestados. Ela não nos permite violar as regras de ownership.

Agora que vimos o que são threads e os métodos fornecidos pela API de threads,
vamos examinar algumas situações em que podemos usar threads.

[capture]: ch13-01-closures.html#capturing-references-or-moving-ownership
