<!-- Old headings. Do not remove or links may break. -->

<a id="turning-our-single-threaded-server-into-a-multithreaded-server"></a>
<a id="from-single-threaded-to-multithreaded-server"></a>

## De um servidor com uma única thread a um servidor com várias threads

No momento, o servidor processará cada requisição por vez, o que significa que
não processará uma segunda conexão até que termine de processar a primeira. Se o
servidor recebesse cada vez mais requisições, essa execução em série seria cada
vez menos adequada. Se o servidor receber uma requisição que leve muito tempo
para ser processada, as requisições subsequentes terão de esperar até que a
requisição demorada termine, mesmo que as novas requisições possam ser
processadas rapidamente. Precisaremos corrigir isso, mas primeiro veremos o
problema em ação.

<!-- Old headings. Do not remove or links may break. -->

<a id="simulating-a-slow-request-in-the-current-server-implementation"></a>

### Simulação de uma requisição lenta

Veremos como uma requisição de processamento lento pode afetar outras
requisições feitas à implementação atual de nosso servidor. A Listagem 21-10
implementa o tratamento de uma requisição a _/sleep_ com uma resposta lenta
simulada que fará o servidor dormir por cinco segundos antes de responder.

<Listing number="21-10" file-name="src/main.rs" caption="Simulação de uma requisição lenta com uma pausa de cinco segundos">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-10/src/main.rs:here}}
```

</Listing>

Trocamos `if` por `match` agora que temos três casos. Precisamos verificar
explicitamente a correspondência de um slice de `request_line` com os padrões
dos valores literais de string. A expressão `match` não faz referenciação e
desreferenciação automáticas como faz o método de igualdade.

O primeiro braço é igual ao bloco `if` da Listagem 21-9. O segundo braço
corresponde a uma requisição a _/sleep_. Quando essa requisição for recebida, o
servidor dormirá por cinco segundos antes de renderizar a página HTML de
sucesso. O terceiro braço é igual ao bloco `else` da Listagem 21-9.

Você pode ver como nosso servidor é rudimentar. Bibliotecas reais tratariam o
reconhecimento de várias requisições de uma maneira muito menos verbosa!

Inicie o servidor usando `cargo run`. Depois, abra duas janelas do navegador,
uma para _http://127.0.0.1:7878_ e outra para _http://127.0.0.1:7878/sleep_. Se
inserir o URI _/_ algumas vezes, como antes, você verá que ele responde
rapidamente. Mas, se inserir _/sleep_ e depois carregar _/_, verá que _/_ espera
até que `sleep` tenha dormido os cinco segundos completos antes de carregar.

Há várias técnicas que poderíamos usar para evitar que requisições se acumulem
atrás de uma requisição lenta, incluindo o uso da programação assíncrona como
fizemos no Capítulo 17. A que implementaremos é um pool de threads.

### Aumento da vazão com um pool de threads

Um _pool de threads_ é um grupo de threads criadas e prontas, à espera de uma
tarefa para executar. Quando o programa recebe uma nova tarefa, ele designa uma
das threads do pool para a tarefa, e essa thread a processa. As demais threads
do pool ficam disponíveis para tratar quaisquer outras tarefas que cheguem
enquanto a primeira thread está processando. Quando a primeira thread termina de
processar sua tarefa, ela é devolvida ao pool de threads ociosas, pronta para
tratar uma nova tarefa. Um pool de threads permite processar conexões de forma
concorrente, aumentando a vazão do servidor.

Limitaremos a quantidade de threads no pool a um número pequeno para nos
proteger de ataques de DoS. Se fizéssemos nosso programa criar uma nova thread
para cada requisição à medida que chegasse, alguém que fizesse 10 milhões de
requisições ao nosso servidor poderia causar um estrago enorme, consumindo todos
os recursos do servidor e paralisando o processamento de requisições.

Assim, em vez de criar threads sem limite, teremos um número fixo de threads
aguardando no pool. As requisições que chegam são enviadas ao pool para
processamento. O pool manterá uma fila de requisições de entrada. Cada uma das
threads do pool retirará uma requisição dessa fila, tratará a requisição e então
pedirá outra à fila. Com esse projeto, podemos processar até _`N`_ requisições
de forma concorrente, em que _`N`_ é o número de threads. Se cada thread estiver
respondendo a uma requisição demorada, as requisições subsequentes ainda poderão
se acumular na fila, mas aumentamos o número de requisições demoradas que
podemos tratar antes de chegar a esse ponto.

Essa técnica é apenas uma das muitas maneiras de melhorar a vazão de um servidor
web. Outras opções que você pode explorar são o modelo fork/join, o modelo de
E/S assíncrona com uma única thread e o modelo de E/S assíncrona com múltiplas
threads. Se tiver interesse nesse assunto, você pode ler mais sobre outras
soluções e tentar implementá-las. Com uma linguagem de baixo nível como o Rust,
todas essas opções são possíveis.

Antes de começarmos a implementar um pool de threads, vamos falar sobre como
deve ser o uso do pool. Quando você está tentando projetar código, escrever
primeiro a interface do cliente pode ajudar a orientar o projeto. Escreva a API
do código de modo que esteja estruturada da maneira como você quer chamá-la e
depois implemente a funcionalidade dentro dessa estrutura, em vez de implementar
a funcionalidade e depois projetar a API pública.

Assim como usamos o desenvolvimento orientado a testes no projeto do Capítulo
12, aqui usaremos o desenvolvimento orientado pelo compilador. Escreveremos o
código que chama as funções que queremos e depois examinaremos os erros do
compilador para determinar o que devemos alterar em seguida para fazer o código
funcionar. Antes disso, porém, exploraremos como ponto de partida a técnica que
não vamos usar.

<!-- Old headings. Do not remove or links may break. -->

<a id="code-structure-if-we-could-spawn-a-thread-for-each-request"></a>

#### Criação de uma thread para cada requisição

Primeiro, vamos explorar como nosso código poderia ficar se de fato criasse uma
nova thread para cada conexão. Como mencionamos antes, esse não é nosso plano
final devido aos problemas de potencialmente criar um número ilimitado de
threads, mas é um ponto de partida para primeiro colocar em funcionamento um
servidor com múltiplas threads. Depois, adicionaremos o pool de threads como uma
melhoria, e será mais fácil comparar as duas soluções.

A Listagem 21-11 mostra as alterações a fazer em `main` para criar uma nova
thread para tratar cada stream dentro do laço `for`.

<Listing number="21-11" file-name="src/main.rs" caption="Criação de uma nova thread para cada stream">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-11/src/main.rs:here}}
```

</Listing>

Como você aprendeu no Capítulo 16, `thread::spawn` criará uma nova thread e
depois executará o código da closure na nova thread. Se executar esse código e
carregar _/sleep_ em seu navegador e depois _/_ em mais duas abas do navegador,
você de fato verá que as requisições a _/_ não precisam esperar que _/sleep_
termine. No entanto, como mencionamos, isso acabará sobrecarregando o sistema
porque você estará criando novas threads sem nenhum limite.

Talvez você também se lembre do Capítulo 17 de que esse é exatamente o tipo de
situação em que async e await realmente se destacam! Tenha isso em mente
enquanto construímos o pool de threads e pense em como as coisas seriam
diferentes ou iguais com a programação assíncrona.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-a-similar-interface-for-a-finite-number-of-threads"></a>

#### Creating a Finite Number of Threads

Queremos que nosso pool de threads funcione de maneira semelhante e familiar,
para que a mudança de threads para um pool de threads não exija grandes
alterações no código que usa nossa API. A Listagem 21-12 mostra a interface
hipotética de uma struct `ThreadPool` que queremos usar em vez de
`thread::spawn`.

<Listing number="21-12" file-name="src/main.rs" caption="Nossa interface ideal de `ThreadPool`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-12/src/main.rs:here}}
```

</Listing>

Usamos `ThreadPool::new` para criar um novo pool de threads com um número
configurável de threads, neste caso quatro. Depois, no laço `for`,
`pool.execute` tem uma interface semelhante à de `thread::spawn` no sentido de
que recebe uma closure que o pool deve executar para cada stream. Precisamos
implementar `pool.execute` de modo que receba a closure e a entregue a uma
thread do pool para execução. Esse código ainda não compilará, mas vamos tentar
para que o compilador possa nos orientar sobre como corrigi-lo.

<!-- Old headings. Do not remove or links may break. -->

<a id="building-the-threadpool-struct-using-compiler-driven-development"></a>

#### Construção de `ThreadPool` com desenvolvimento orientado pelo compilador

Faça as alterações da Listagem 21-12 em _src/main.rs_ e depois vamos usar os
erros do compilador provenientes de `cargo check` para orientar nosso
desenvolvimento. Aqui está o primeiro erro que obtemos:

```console
{{#include ../listings/ch21-web-server/listing-21-12/output.txt}}
```

Ótimo! Esse erro nos diz que precisamos de um tipo ou módulo `ThreadPool`, então
vamos construir um agora. Nossa implementação de `ThreadPool` será independente
do tipo de trabalho que nosso servidor web estiver fazendo. Assim, vamos
transformar o crate `hello` de um crate binário em um crate de biblioteca para
abrigar nossa implementação de `ThreadPool`. Depois de mudarmos para um crate de
biblioteca, também poderemos usar a biblioteca separada de pool de threads para
qualquer trabalho que quisermos fazer usando um pool de threads, e não apenas
para atender a requisições web.

Crie um arquivo _src/lib.rs_ que contenha o seguinte, que é a definição mais
simples de uma struct `ThreadPool` que podemos ter por enquanto:

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/src/lib.rs}}
```

</Listing>


Em seguida, edite o arquivo _main.rs_ para trazer `ThreadPool` do crate de
biblioteca para o escopo adicionando o seguinte código ao início de
_src/main.rs_:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/src/main.rs:here}}
```

</Listing>

Esse código ainda não funcionará, mas vamos verificá-lo novamente para obter o
próximo erro que precisamos resolver:

```console
{{#include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/output.txt}}
```

Esse erro indica que agora precisamos criar uma função associada chamada `new`
para `ThreadPool`. Também sabemos que `new` precisa ter um parâmetro que possa
aceitar `4` como argumento e deve retornar uma instância de `ThreadPool`. Vamos
implementar a função `new` mais simples que tenha essas características:

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-02-impl-threadpool-new/src/lib.rs}}
```

</Listing>

Escolhemos `usize` como tipo do parâmetro `size` porque sabemos que um número
negativo de threads não faz sentido algum. Também sabemos que usaremos esse `4`
como número de elementos em uma coleção de threads, que é para isso que serve o
tipo `usize`, como discutimos na seção [“Tipos inteiros”][integer-types]<!--
ignore --> do Capítulo 3.

Vamos verificar o código novamente:

```console
{{#include ../listings/ch21-web-server/no-listing-02-impl-threadpool-new/output.txt}}
```

Agora o erro ocorre porque não temos um método `execute` em `ThreadPool`.
Lembre-se de que, na seção [“Criação de um número finito de
threads”](#creating-a-finite-number-of-threads)<!-- ignore -->, decidimos que
nosso pool de threads deveria ter uma interface semelhante à de `thread::spawn`.
Além disso, implementaremos a função `execute` para que receba a closure
fornecida e a entregue a uma thread ociosa do pool para execução.

Definiremos o método `execute` em `ThreadPool` para receber uma closure como
parâmetro. Lembre-se de que, como vimos em [“Como mover valores capturados para
fora de closures”][moving-out-of-closures]<!-- ignore --> no Capítulo 13,
podemos receber closures como parâmetros com três traits diferentes, `Fn`,
`FnMut` e `FnOnce`. Precisamos decidir que tipo de closure usar aqui. Sabemos
que acabaremos fazendo algo semelhante à implementação de `thread::spawn` da
biblioteca padrão, portanto podemos examinar quais limites a assinatura de
`thread::spawn` impõe a seu parâmetro. A documentação nos mostra o seguinte:

```rust,ignore
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
    where
        F: FnOnce() -> T,
        F: Send + 'static,
        T: Send + 'static,
```

O parâmetro de tipo `F` é o que nos interessa aqui. O parâmetro de tipo `T` está
relacionado ao valor de retorno, e isso não nos interessa. Podemos ver que
`spawn` usa `FnOnce` como limite de trait em `F`. Provavelmente é o que queremos
também, pois acabaremos passando o argumento que recebemos em `execute` a
`spawn`. Podemos ter ainda mais confiança de que `FnOnce` é a trait que queremos
usar porque a thread que executará uma requisição só executará a closure dessa
requisição uma vez, o que corresponde ao `Once` em `FnOnce`.

O parâmetro de tipo `F` também tem o limite de trait `Send` e o limite de
lifetime `'static`, que são úteis em nossa situação. Precisamos de `Send` para
transferir a closure de uma thread para outra e de `'static` porque não sabemos
quanto tempo a thread levará para executar. Vamos criar um método `execute` em
`ThreadPool` que receberá um parâmetro genérico do tipo `F` com esses limites:

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-03-define-execute/src/lib.rs:here}}
```

</Listing>

Ainda usamos os `()` depois de `FnOnce` porque esse `FnOnce` representa uma
closure que não recebe parâmetros e retorna o tipo unitário `()`. Assim como nas
definições de funções, o tipo de retorno pode ser omitido da assinatura, mas,
mesmo que não tenhamos parâmetros, ainda precisamos dos parênteses.

Mais uma vez, essa é a implementação mais simples do método `execute`. Ele não
faz nada, mas só estamos tentando fazer nosso código compilar. Vamos verificá-lo
novamente:

```console
{{#include ../listings/ch21-web-server/no-listing-03-define-execute/output.txt}}
```

Compilou! Mas observe que, se você experimentar `cargo run` e fizer uma
requisição no navegador, verá no navegador os erros que vimos no início do
capítulo. Nossa biblioteca ainda não está de fato chamando a closure passada a
`execute`!

> Note: Um ditado que você talvez ouça a respeito de linguagens com compiladores
> rigorosos, como Haskell e Rust, é “Se o código compila, funciona”. Mas
> esse ditado não é universalmente verdadeiro. Nosso projeto compila, mas
> não faz absolutamente nada! Se estivéssemos construindo um projeto real
> e completo, este seria um bom momento para começar a escrever testes
> unitários para verificar se o código compila _e_ tem o comportamento que
> queremos.

Pense no que seria diferente aqui se fôssemos executar um future em vez de uma
closure.

#### Validação do número de threads em `new`

Não estamos fazendo nada com os parâmetros de `new` e `execute`. Vamos
implementar os corpos dessas funções com o comportamento que queremos. Para
começar, vamos pensar em `new`. Antes, escolhemos um tipo sem sinal para o
parâmetro `size` porque um pool com um número negativo de threads não faz
sentido. No entanto, um pool com zero threads também não faz sentido, e ainda
assim zero é um `usize` perfeitamente válido. Adicionaremos código para
verificar se `size` é maior que zero antes de retornarmos uma instância de
`ThreadPool` e faremos o programa entrar em pânico se receber um zero usando a
macro `assert!`, como mostra a Listagem 21-13.

<Listing number="21-13" file-name="src/lib.rs" caption="Implementação de `ThreadPool::new` para entrar em pânico se `size` for zero">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-13/src/lib.rs:here}}
```

</Listing>

Também adicionamos um pouco de documentação para nosso `ThreadPool` com
comentários de documentação. Observe que seguimos boas práticas de documentação
ao adicionar uma seção que destaca as situações em que nossa função pode entrar
em pânico, como discutimos no Capítulo 14. Experimente executar
`cargo doc --open` e clicar na struct `ThreadPool` para ver como fica a
documentação gerada para `new`!

Em vez de adicionar a macro `assert!` como fizemos aqui, poderíamos mudar `new`
para `build` e retornar um `Result` como fizemos com `Config::build` no projeto
de E/S da Listagem 12-9. Mas decidimos que, neste caso, tentar criar um pool de
threads sem nenhuma thread deve ser um erro irrecuperável. Se quiser ir além,
tente escrever uma função chamada `build` com a assinatura a seguir para
comparar com a função `new`:

```rust,ignore
pub fn build(size: usize) -> Result<ThreadPool, PoolCreationError> {
```

#### Criação de espaço para armazenar as threads

Agora que temos uma maneira de saber que temos um número válido de threads para
armazenar no pool, podemos criar essas threads e armazená-las na struct
`ThreadPool` antes de retornar a struct. Mas como “armazenamos” uma thread?
Vamos dar outra olhada na assinatura de `thread::spawn`:

```rust,ignore
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
    where
        F: FnOnce() -> T,
        F: Send + 'static,
        T: Send + 'static,
```

A função `spawn` retorna um `JoinHandle<T>`, em que `T` é o tipo que a closure
retorna. Vamos experimentar usar `JoinHandle` também e ver o que acontece. Em
nosso caso, as closures que passamos ao pool de threads tratarão a conexão e não
retornarão nada, portanto `T` será o tipo unitário `()`.

O código da Listagem 21-14 compilará, mas ainda não cria nenhuma thread.
Alteramos a definição de `ThreadPool` para conter um vetor de instâncias de
`thread::JoinHandle<()>`, inicializamos o vetor com capacidade de `size`,
preparamos um laço `for` que executará código para criar as threads e retornamos
uma instância de `ThreadPool` que as contém.

<Listing number="21-14" file-name="src/lib.rs" caption="Criação de um vetor para que `ThreadPool` armazene as threads">

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-14/src/lib.rs:here}}
```

</Listing>

Trouxemos `std::thread` para o escopo no crate de biblioteca porque estamos
usando `thread::JoinHandle` como o tipo dos itens do vetor em `ThreadPool`.

Assim que recebe um tamanho válido, nosso `ThreadPool` cria um novo vetor que
pode conter `size` itens. A função `with_capacity` realiza a mesma tarefa que
`Vec::new`, mas com uma diferença importante. Ela aloca espaço no vetor
antecipadamente. Como sabemos que precisamos armazenar `size` elementos no
vetor, fazer essa alocação de antemão é ligeiramente mais eficiente do que usar
`Vec::new`, que se redimensiona à medida que os elementos são inseridos.

Quando executar `cargo check` novamente, ele deverá terminar com sucesso.

<!-- Old headings. Do not remove or links may break. -->
<a id ="a-worker-struct-responsible-for-sending-code-from-the-threadpool-to-a-thread"></a>

#### Envio de código do `ThreadPool` para uma thread

Deixamos um comentário no laço `for` da Listagem 21-14 a respeito da criação de
threads. Aqui, veremos como de fato criamos threads. A biblioteca padrão fornece
`thread::spawn` como uma maneira de criar threads, e `thread::spawn` espera
receber algum código que a thread deve executar assim que for criada. No
entanto, em nosso caso, queremos criar as threads e fazer com que _esperem_ pelo
código que enviaremos mais tarde. A implementação de threads da biblioteca
padrão não inclui nenhuma maneira de fazer isso, precisamos implementá-la
manualmente.

Implementaremos esse comportamento introduzindo entre o `ThreadPool` e as
threads uma nova estrutura de dados que gerenciará esse novo comportamento.
Chamaremos essa estrutura de dados de _Worker_, um termo comum em implementações
de pools. O `Worker` pega o código que precisa ser executado e o executa em sua
thread.

Pense nas pessoas que trabalham na cozinha de um restaurante. Os funcionários
esperam até que cheguem pedidos dos clientes e então são responsáveis por
receber esses pedidos e atendê-los.

Em vez de armazenar um vetor de instâncias de `JoinHandle<()>` no pool de
threads, armazenaremos instâncias da struct `Worker`. Cada `Worker` armazenará
uma única instância de `JoinHandle<()>`. Em seguida, implementaremos um método
em `Worker` que receberá uma closure com o código a executar e a enviará à
thread que já está em execução para que a execute. Também daremos a cada
`Worker` um `id` para podermos distinguir as diferentes instâncias de `Worker`
no pool ao registrar eventos ou depurar.

Este é o novo processo que ocorrerá quando criarmos um `ThreadPool`.
Implementaremos o código que envia a closure à thread depois de configurarmos
`Worker` desta forma:

1. Defina uma struct `Worker` que contenha um `id` e um `JoinHandle<()>`.
2. Altere `ThreadPool` para conter um vetor de instâncias de `Worker`.
3. Defina uma função `Worker::new` que receba um número `id` e retorne uma
   instância de `Worker` que contenha o `id` e uma thread criada com uma closure
   vazia.
4. Em `ThreadPool::new`, use o contador do laço `for` para gerar um `id`, crie
   um novo `Worker` com esse `id` e armazene o `Worker` no vetor.

Se quiser encarar um desafio, tente implementar essas alterações por conta
própria antes de examinar o código da Listagem 21-15.

Tudo pronto? Aqui está a Listagem 21-15 com uma maneira de fazer as modificações
anteriores.

<Listing number="21-15" file-name="src/lib.rs" caption="Modificação de `ThreadPool` para armazenar instâncias de `Worker` em vez de armazenar threads diretamente">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-15/src/lib.rs:here}}
```

</Listing>

Mudamos o nome do campo em `ThreadPool` de `threads` para `workers` porque agora
ele contém instâncias de `Worker` em vez de instâncias de `JoinHandle<()>`.
Usamos o contador no laço `for` como argumento de `Worker::new` e armazenamos
cada novo `Worker` no vetor chamado `workers`.

O código externo (como nosso servidor em _src/main.rs_) não precisa conhecer os
detalhes de implementação relativos ao uso de uma struct `Worker` dentro de
`ThreadPool`, por isso tornamos privados a struct `Worker` e sua função `new`. A
função `Worker::new` usa o `id` que fornecemos a ela e armazena uma instância de
`JoinHandle<()>` criada ao iniciar uma nova thread usando uma closure vazia.

> Note: Se o sistema operacional não conseguir criar uma thread por falta de
> recursos do sistema, `thread::spawn` entrará em pânico. Isso fará nosso
> servidor inteiro entrar em pânico, embora a criação de algumas threads
> possa ser bem-sucedida. Por simplicidade, esse comportamento é
> aceitável, mas, em uma implementação de pool de threads para produção,
> você provavelmente preferiria usar
> [`std::thread::Builder`][builder]<!-- ignore --> e seu método
> [`spawn`][builder-spawn]<!-- ignore --> que retorna `Result`.

Esse código compilará e armazenará o número de instâncias de `Worker` que
especificamos como argumento de `ThreadPool::new`. Mas _ainda_ não estamos
processando a closure que recebemos em `execute`. Vamos ver como fazer isso a
seguir.

#### Envio de requisições às threads por canais

O próximo problema que enfrentaremos é que as closures fornecidas a
`thread::spawn` não fazem absolutamente nada. Atualmente, recebemos a closure
que queremos executar no método `execute`. Mas precisamos dar a `thread::spawn`
uma closure para executar quando criamos cada `Worker` durante a criação do
`ThreadPool`.

Queremos que as structs `Worker` que acabamos de criar busquem o código a
executar em uma fila mantida no `ThreadPool` e enviem esse código à respectiva
thread para execução.

Os canais que conhecemos no Capítulo 16, uma maneira simples de comunicação
entre duas threads, seriam perfeitos para esse caso de uso. Usaremos um canal
para funcionar como a fila de trabalhos, e `execute` enviará um trabalho do
`ThreadPool` às instâncias de `Worker`, que enviarão o trabalho à respectiva
thread. Aqui está o plano:

1. O `ThreadPool` criará um canal e ficará com o transmissor.
2. Cada `Worker` ficará com o receptor.
3. Criaremos uma nova struct `Job` que conterá as closures que queremos enviar
   pelo canal.
4. O método `execute` enviará pelo transmissor o trabalho que quer executar.
5. Em sua thread, o `Worker` percorrerá seu receptor em um laço e executará as
   closures de todos os trabalhos que receber.

Vamos começar criando um canal em `ThreadPool::new` e armazenando o transmissor
na instância de `ThreadPool`, como mostra a Listagem 21-16. A struct `Job` não
contém nada por enquanto, mas será o tipo de item que enviaremos pelo canal.

<Listing number="21-16" file-name="src/lib.rs" caption="Modificação de `ThreadPool` para armazenar o transmissor de um canal que transmite instâncias de `Job`">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-16/src/lib.rs:here}}
```

</Listing>

Em `ThreadPool::new`, criamos nosso novo canal e fazemos o pool armazenar o
transmissor. Isso compilará com sucesso.

Vamos tentar passar um receptor do canal para cada `Worker` quando o pool de
threads criar o canal. Sabemos que queremos usar o receptor na thread que as
instâncias de `Worker` criam, portanto faremos referência ao parâmetro
`receiver` na closure. O código da Listagem 21-17 ainda não compilará.

<Listing number="21-17" file-name="src/lib.rs" caption="Passagem do receptor para cada `Worker`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-17/src/lib.rs:here}}
```

</Listing>

Fizemos algumas alterações pequenas e simples. Passamos o receptor para
`Worker::new` e depois o usamos dentro da closure.

Quando tentamos verificar esse código, obtemos este erro:

```console
{{#include ../listings/ch21-web-server/listing-21-17/output.txt}}
```

O código está tentando passar `receiver` para várias instâncias de `Worker`.
Isso não funcionará, como você deve se lembrar do Capítulo 16. A implementação
de canal que o Rust fornece tem múltiplos _produtores_ e um único _consumidor_.
Isso significa que não podemos simplesmente clonar a extremidade consumidora do
canal para corrigir esse código. Também não queremos enviar uma mensagem várias
vezes a vários consumidores. Queremos uma única lista de mensagens com várias
instâncias de `Worker`, de modo que cada mensagem seja processada uma vez.

Além disso, retirar um trabalho da fila do canal envolve alterar o `receiver`,
portanto as threads precisam de uma maneira segura de compartilhar e modificar
`receiver`. Caso contrário, poderíamos ter condições de corrida (como abordamos
no Capítulo 16).

Lembre-se dos ponteiros inteligentes seguros para uso entre threads que
discutimos no Capítulo 16. Para compartilhar o ownership entre várias threads e
permitir que elas alterem o valor, precisamos usar `Arc<Mutex<T>>`. O tipo `Arc`
permitirá que várias instâncias de `Worker` sejam proprietárias do receptor, e
`Mutex` garantirá que apenas um `Worker` por vez obtenha um trabalho do
receptor. A Listagem 21-18 mostra as alterações que precisamos fazer.

<Listing number="21-18" file-name="src/lib.rs" caption="Compartilhamento do receptor entre as instâncias de `Worker` usando `Arc` e `Mutex`">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-18/src/lib.rs:here}}
```

</Listing>

Em `ThreadPool::new`, colocamos o receptor em um `Arc` e um `Mutex`. Para cada
novo `Worker`, clonamos o `Arc` para incrementar a contagem de referências de
modo que as instâncias de `Worker` possam compartilhar o ownership do receptor.

Com essas alterações, o código compila! Estamos chegando lá!

#### Implementação do método `execute`

Vamos finalmente implementar o método `execute` em `ThreadPool`. Também
transformaremos `Job` de uma struct em um alias de tipo para um objeto de trait
que contém o tipo de closure que `execute` recebe. Como discutimos na seção
[“Sinônimos e aliases de tipos”][type-aliases]<!-- ignore --> do Capítulo 20, os
aliases de tipos nos permitem encurtar tipos longos para facilitar seu uso. Veja
a Listagem 21-19.

<Listing number="21-19" file-name="src/lib.rs" caption="Criação de um alias de tipo `Job` para um `Box` que contém cada closure e envio do trabalho pelo canal em seguida">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-19/src/lib.rs:here}}
```

</Listing>

Depois de criar uma nova instância de `Job` usando a closure que recebemos em
`execute`, enviamos esse trabalho pela extremidade de envio do canal. Chamamos
`unwrap` em `send` para o caso de o envio falhar. Isso poderia acontecer se, por
exemplo, interrompêssemos a execução de todas as nossas threads, o que
significaria que a extremidade receptora teria parado de receber novas
mensagens. No momento, não podemos interromper a execução de nossas threads.
Elas continuam em execução enquanto o pool existe. O motivo pelo qual usamos
`unwrap` é que sabemos que o caso de falha não ocorrerá, mas o compilador não
sabe disso.

Mas ainda não terminamos! No `Worker`, a closure que passamos a `thread::spawn`
ainda apenas _faz referência_ à extremidade receptora do canal. Em vez disso,
precisamos que a closure execute um laço infinito, pedindo um trabalho à
extremidade receptora do canal e executando o trabalho quando receber um. Vamos
fazer a alteração mostrada na Listagem 21-20 em `Worker::new`.

<Listing number="21-20" file-name="src/lib.rs" caption="Recebimento e execução dos trabalhos na thread da instância de `Worker`">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-20/src/lib.rs:here}}
```

</Listing>

Aqui, primeiro chamamos `lock` no `receiver` para adquirir o mutex e depois
chamamos `unwrap` para entrar em pânico em caso de erro. A aquisição de um lock
pode falhar se o mutex estiver em um estado _envenenado_, o que pode acontecer
se alguma outra thread entrar em pânico enquanto estiver de posse do lock em vez
de liberá-lo. Nessa situação, chamar `unwrap` para fazer essa thread entrar em
pânico é a ação correta a tomar. Fique à vontade para trocar esse `unwrap` por
um `expect` com uma mensagem de erro que faça sentido para você.

Se obtivermos o lock do mutex, chamaremos `recv` para receber um `Job` do canal.
Um último `unwrap` também trata quaisquer erros aqui, que podem ocorrer se a
thread que contém o transmissor tiver sido encerrada, de modo semelhante a como
o método `send` retorna `Err` se o receptor for encerrado.

A chamada a `recv` bloqueia, portanto, se ainda não houver um trabalho, a thread
atual esperará até que um trabalho fique disponível. O `Mutex<T>` garante que
apenas uma thread de `Worker` por vez esteja tentando solicitar um trabalho.

Nosso pool de threads agora está funcionando! Execute `cargo run` e faça algumas
requisições:

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-20
cargo run
make some requests to 127.0.0.1:7878
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
warning: field `workers` is never read
 --> src/lib.rs:7:5
  |
6 | pub struct ThreadPool {
  |            ---------- field in this struct
7 |     workers: Vec<Worker>,
  |     ^^^^^^^
  |
  = note: `#[warn(dead_code)]` on by default

warning: fields `id` and `thread` are never read
  --> src/lib.rs:48:5
   |
47 | struct Worker {
   |        ------ fields in this struct
48 |     id: usize,
   |     ^^
49 |     thread: thread::JoinHandle<()>,
   |     ^^^^^^

warning: `hello` (lib) generated 2 warnings
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 4.91s
     Running `target/debug/hello`
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
```

Sucesso! Agora temos um pool de threads que executa conexões de forma
assíncrona. Nunca são criadas mais de quatro threads, portanto nosso sistema não
ficará sobrecarregado se o servidor receber muitas requisições. Se fizermos uma
requisição a _/sleep_, o servidor poderá atender a outras requisições fazendo
com que outra thread as execute.

> Note: Se você abrir _/sleep_ em várias janelas do navegador simultaneamente,
> elas poderão carregar uma por vez em intervalos de cinco segundos.
> Alguns navegadores web executam várias instâncias da mesma requisição em
> sequência por motivos de armazenamento em cache. Essa limitação não é
> causada por nosso servidor web.

Este é um bom momento para fazer uma pausa e pensar em como o código das
Listagens 21-18, 21-19 e 21-20 seria diferente se usássemos futures em vez de
uma closure para o trabalho a realizar. Quais tipos mudariam? Em que as
assinaturas dos métodos seriam diferentes, se é que seriam? Quais partes do
código permaneceriam iguais?

Depois de aprender sobre o laço `while let` no Capítulo 17 e no Capítulo 19,
você talvez esteja se perguntando por que não escrevemos o código da thread de
`Worker` como mostra a Listagem 21-21.

<Listing number="21-21" file-name="src/lib.rs" caption="Uma implementação alternativa de `Worker::new` usando `while let`">

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-21/src/lib.rs:here}}
```

</Listing>

Esse código compila e é executado, mas não resulta no comportamento desejado das
threads. Uma requisição lenta ainda fará com que outras requisições tenham de
esperar para serem processadas. O motivo é um tanto sutil. A struct `Mutex` não
tem um método público `unlock` porque o ownership do lock se baseia no lifetime
do `MutexGuard<T>` dentro do `LockResult<MutexGuard<T>>` que o método `lock`
retorna. Em tempo de compilação, o verificador de empréstimos pode então impor a
regra de que um recurso protegido por um `Mutex` não pode ser acessado a menos
que tenhamos o lock. No entanto, essa implementação também pode fazer com que o
lock seja mantido por mais tempo do que o pretendido se não prestarmos atenção
ao lifetime do `MutexGuard<T>`.

O código da Listagem 21-20 que usa `let job =
receiver.lock().unwrap().recv().unwrap();` funciona porque, com `let`, quaisquer
valores temporários usados na expressão à direita do sinal de igual são
descartados imediatamente quando a instrução `let` termina. No entanto, `while
let` (assim como `if let` e `match`) não descarta valores temporários até o fim
do bloco associado. Na Listagem 21-21, o lock permanece adquirido durante toda a
chamada a `job()`, o que significa que outras instâncias de `Worker` não podem
receber trabalhos.

[type-aliases]: ch20-03-advanced-types.html#type-synonyms-and-type-aliases
[integer-types]: ch03-02-data-types.html#integer-types
[moving-out-of-closures]: ch13-01-closures.html#moving-captured-values-out-of-closures
[builder]: ../std/thread/struct.Builder.html
[builder-spawn]: ../std/thread/struct.Builder.html#method.spawn
