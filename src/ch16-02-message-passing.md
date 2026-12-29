<!-- Old headings. Do not remove or links may break. -->

<a id="using-message-passing-to-transfer-data-between-threads"></a>

## Transferência de dados entre threads por passagem de mensagens

Uma abordagem cada vez mais popular para garantir a concorrência segura é a
passagem de mensagens, em que threads ou atores se comunicam enviando uns aos
outros mensagens que contêm dados. Veja a ideia resumida em um lema da
[documentação da linguagem
Go](https://golang.org/doc/effective_go.html#concurrency): “Não se comunique
compartilhando memória. Em vez disso, compartilhe memória comunicando-se.”

Para permitir a concorrência por envio de mensagens, a biblioteca padrão do Rust
fornece uma implementação de canais. Um _canal_ é um conceito geral de
programação pelo qual dados são enviados de uma thread a outra.

Você pode imaginar um canal em programação como um curso de água com uma direção
definida, como um riacho ou um rio. Se colocar algo como um pato de borracha em
um rio, ele seguirá a correnteza até o fim do curso de água.

Um canal tem duas metades, um transmissor e um receptor. A metade transmissora é
o local rio acima onde você coloca o pato de borracha na água, e a metade
receptora é o local rio abaixo onde o pato de borracha vai parar. Uma parte do
seu código chama métodos no transmissor com os dados que você quer enviar, e
outra parte verifica na extremidade receptora se chegaram mensagens. Dizemos que
um canal está _fechado_ se a metade transmissora ou a receptora for descartada.

Aqui, vamos construir aos poucos um programa que terá uma thread para gerar
valores e enviá-los por um canal e outra thread que receberá os valores e os
imprimirá. Enviaremos valores simples entre threads usando um canal para
ilustrar esse recurso. Depois de se familiarizar com a técnica, você poderá usar
canais para quaisquer threads que precisem se comunicar entre si, como em um
sistema de bate-papo ou em um sistema em que várias threads realizam partes de
um cálculo e enviam essas partes a uma thread que agrega os resultados.

Primeiro, na Listagem 16-6, criaremos um canal, mas não faremos nada com ele.
Observe que isso ainda não compilará porque o Rust não consegue determinar que
tipo de valor queremos enviar pelo canal.

<Listing number="16-6" file-name="src/main.rs" caption="Criação de um canal e atribuição das duas metades a `tx` e `rx`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-06/src/main.rs}}
```

</Listing>

Criamos um novo canal usando a função `mpsc::channel`. A sigla `mpsc` significa
_multiple producer, single consumer_ (múltiplos produtores, um único
consumidor). Em resumo, a maneira como a biblioteca padrão do Rust implementa
canais significa que um canal pode ter várias extremidades de _envio_ que
produzem valores, mas apenas uma extremidade de _recebimento_ que consome esses
valores. Imagine vários riachos que se juntam para formar um grande rio. Tudo o
que for enviado pela correnteza de qualquer um dos riachos acabará no mesmo rio.
Por enquanto, começaremos com um único produtor, mas adicionaremos vários
produtores quando conseguirmos fazer esse exemplo funcionar.

A função `mpsc::channel` retorna uma tupla cujo primeiro elemento é a
extremidade de envio, o transmissor, e o segundo é a extremidade de recebimento,
o receptor. As abreviações `tx` e `rx` são tradicionalmente usadas em muitas
áreas para _transmissor_ e _receptor_, respectivamente, por isso damos esses
nomes às variáveis para indicar cada extremidade. Estamos usando uma instrução
`let` com um padrão que desestrutura as tuplas. Discutiremos o uso de padrões em
instruções `let` e a desestruturação no Capítulo 19. Por enquanto, saiba que
usar uma instrução `let` dessa forma é uma maneira conveniente de extrair as
partes da tupla retornada por `mpsc::channel`.

Vamos mover a extremidade transmissora para uma thread recém-criada e fazê-la
enviar uma string para que a thread criada se comunique com a thread principal,
como mostra a Listagem 16-7. Isso é como colocar um pato de borracha no rio em
um ponto rio acima ou enviar uma mensagem de bate-papo de uma thread para outra.

<Listing number="16-7" file-name="src/main.rs" caption='Transferência de `tx` para uma thread recém-criada e envio de `"hi"`'>

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-07/src/main.rs}}
```

</Listing>

Novamente, usamos `thread::spawn` para criar uma nova thread e depois usamos
`move` para mover `tx` para dentro da closure, de modo que a thread criada seja
proprietária de `tx`. A thread criada precisa ser proprietária do transmissor
para poder enviar mensagens pelo canal.

O transmissor tem um método `send` que recebe o valor que queremos enviar. O
método `send` retorna um tipo `Result<T, E>`, portanto, se o receptor já tiver
sido descartado e não houver para onde enviar um valor, a operação de envio
retornará um erro. Neste exemplo, chamamos `unwrap` para entrar em pânico em
caso de erro. Mas, em uma aplicação real, trataríamos o erro de maneira
adequada. Volte ao Capítulo 9 para rever estratégias de tratamento adequado de
erros.

Na Listagem 16-8, obteremos o valor do receptor na thread principal. Isso é como
retirar o pato de borracha da água no fim do rio ou receber uma mensagem de
bate-papo.

<Listing number="16-8" file-name="src/main.rs" caption='Recebimento do valor `"hi"` na thread principal e impressão desse valor'>

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-08/src/main.rs}}
```

</Listing>

O receptor tem dois métodos úteis, `recv` e `try_recv`. Estamos usando `recv`,
abreviação de _receive_ (receber), que bloqueará a execução da thread principal
e esperará até que um valor seja enviado pelo canal. Assim que um valor for
enviado, `recv` o retornará em um `Result<T, E>`. Quando o transmissor for
fechado, `recv` retornará um erro para sinalizar que não chegarão mais valores.

O método `try_recv` não bloqueia a execução. Em vez disso, retorna imediatamente
um `Result<T, E>`, com um valor `Ok` que contém uma mensagem, se houver alguma
disponível, ou um valor `Err` se não houver mensagens dessa vez. Usar `try_recv`
é útil se essa thread tiver outro trabalho a fazer enquanto espera por
mensagens. Poderíamos escrever um laço que chamasse `try_recv` de tempos em
tempos, tratasse uma mensagem se houvesse alguma disponível e, caso contrário,
fizesse outro trabalho por algum tempo até verificar novamente.

Usamos `recv` neste exemplo para simplificar. A thread principal não tem nenhum
outro trabalho a fazer além de esperar por mensagens, portanto é apropriado
bloqueá-la.

Quando executarmos o código da Listagem 16-8, veremos o valor impresso pela
thread principal:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
```

Perfeito!

<!-- Old headings. Do not remove or links may break. -->

<a id="channels-and-ownership-transference"></a>

### Transferência de ownership por canais

As regras de ownership desempenham um papel fundamental no envio de mensagens
porque ajudam você a escrever código concorrente seguro. Evitar erros na
programação concorrente é a vantagem de pensar no ownership ao longo de todos os
seus programas Rust. Vamos fazer um experimento para mostrar como os canais e o
ownership trabalham juntos para evitar problemas. Tentaremos usar um valor `val`
na thread criada _depois_ de enviá-lo pelo canal. Tente compilar o código da
Listagem 16-9 para ver por que esse código não é permitido.

<Listing number="16-9" file-name="src/main.rs" caption="Tentativa de usar `val` depois de enviá-lo pelo canal">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-09/src/main.rs}}
```

</Listing>

Aqui, tentamos imprimir `val` depois de enviá-lo pelo canal por meio de
`tx.send`. Permitir isso seria uma má ideia. Uma vez enviado o valor para outra
thread, essa thread poderia modificá-lo ou descartá-lo antes de tentarmos usá-lo
novamente. As modificações da outra thread poderiam causar erros ou resultados
inesperados devido a dados inconsistentes ou inexistentes. No entanto, o Rust
nos apresenta um erro se tentamos compilar o código da Listagem 16-9:

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-09/output.txt}}
```

Nosso engano quanto à concorrência causou um erro em tempo de compilação. A
função `send` assume o ownership de seu parâmetro e, quando o valor é movido, o
receptor assume o ownership dele. Isso nos impede de usar o valor de novo por
acidente depois de enviá-lo. O sistema de ownership verifica se está tudo certo.

<!-- Old headings. Do not remove or links may break. -->

<a id="sending-multiple-values-and-seeing-the-receiver-waiting"></a>

### Envio de vários valores

O código da Listagem 16-8 compilou e foi executado, mas não nos mostrou
claramente que duas threads distintas estavam se comunicando pelo canal.

Na Listagem 16-10, fizemos algumas modificações que comprovarão que o código da
Listagem 16-8 está sendo executado de forma concorrente. A thread criada agora
enviará várias mensagens e fará uma pausa de um segundo entre uma mensagem e
outra.

<Listing number="16-10" file-name="src/main.rs" caption="Envio de várias mensagens com uma pausa entre elas">

```rust,noplayground
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-10/src/main.rs}}
```

</Listing>

Desta vez, a thread criada tem um vetor de strings que queremos enviar à thread
principal. Iteramos sobre elas, enviando cada uma individualmente, e fazemos uma
pausa entre elas chamando a função `thread::sleep` com um valor de `Duration` de
um segundo.

Na thread principal, já não chamamos a função `recv` explicitamente. Em vez
disso, tratamos `rx` como um iterador. Imprimimos cada valor recebido. Quando o
canal for fechado, a iteração terminará.

Ao executar o código da Listagem 16-10, você deverá ver a seguinte saída, com
uma pausa de um segundo entre as linhas:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
Got: from
Got: the
Got: thread
```

Como não temos nenhum código que faça pausas ou introduza atrasos no laço `for`
da thread principal, podemos perceber que a thread principal está esperando para
receber valores da thread criada.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-multiple-producers-by-cloning-the-transmitter"></a>

### Criação de vários produtores

Mencionamos anteriormente que `mpsc` é a sigla de _multiple producer, single
consumer_ (múltiplos produtores, um único consumidor). Vamos colocar `mpsc` em
prática e expandir o código da Listagem 16-10 para criar várias threads que
enviem valores ao mesmo receptor. Podemos fazer isso clonando o transmissor,
como mostra a Listagem 16-11.

<Listing number="16-11" file-name="src/main.rs" caption="Envio de várias mensagens de vários produtores">

```rust,noplayground
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-11/src/main.rs:here}}
```

</Listing>

Desta vez, antes de criar a primeira thread, chamamos `clone` no transmissor.
Isso nos dará um novo transmissor que podemos passar à primeira thread criada.
Passamos o transmissor original a uma segunda thread criada. Assim, temos duas
threads, cada uma enviando mensagens diferentes ao único receptor.

Quando você executar o código, a saída deverá ser parecida com esta:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
Got: more
Got: from
Got: messages
Got: for
Got: the
Got: thread
Got: you
```

Talvez você veja os valores em outra ordem, dependendo do seu sistema. É isso
que torna a concorrência interessante e também difícil. Se fizer experiências
com `thread::sleep`, passando valores variados nas diferentes threads, cada
execução será mais não determinística e produzirá uma saída diferente a cada
vez.

Agora que vimos como os canais funcionam, vamos examinar outro método de
concorrência.
