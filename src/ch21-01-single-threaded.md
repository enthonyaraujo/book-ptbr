## Criação de um servidor web com uma única thread

Começaremos colocando em funcionamento um servidor web com uma única thread.
Antes de começar, vamos ter uma rápida visão geral dos protocolos envolvidos na
construção de servidores web. Os detalhes desses protocolos estão além do escopo
deste livro, mas uma breve visão geral lhe dará as informações de que precisa.

Os dois principais protocolos envolvidos nos servidores web são o _Protocolo de
Transferência de Hipertexto_ _(HTTP)_ e o _Protocolo de Controle de Transmissão_
_(TCP)_. Ambos são protocolos de _requisição e resposta_, o que significa que um
_cliente_ inicia requisições e um _servidor_ escuta as requisições e fornece uma
resposta ao cliente. O conteúdo dessas requisições e respostas é definido pelos
protocolos.

O TCP é o protocolo de nível mais baixo que descreve os detalhes de como as
informações vão de um servidor a outro, mas não especifica quais são essas
informações. O HTTP se baseia no TCP definindo o conteúdo das requisições e
respostas. É tecnicamente possível usar o HTTP com outros protocolos, mas na
grande maioria dos casos o HTTP envia seus dados pelo TCP. Trabalharemos com os
bytes brutos das requisições e respostas TCP e HTTP.

### Escuta de uma conexão TCP

Nosso servidor web precisa escutar uma conexão TCP, portanto essa é a primeira
parte em que trabalharemos. A biblioteca padrão oferece um módulo `std::net` que
nos permite fazer isso. Vamos criar um novo projeto da maneira habitual:

```console
$ cargo new hello
     Created binary (application) `hello` project
$ cd hello
```

Agora, para começar, insira o código da Listagem 21-1 em _src/main.rs_. Esse
código escutará os streams TCP de entrada no endereço local `127.0.0.1:7878`.
Quando receber um stream de entrada, imprimirá `Connection established!`.

<Listing number="21-1" file-name="src/main.rs" caption="Escuta de streams de entrada e impressão de uma mensagem quando recebemos um stream">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-01/src/main.rs}}
```

</Listing>

Usando `TcpListener`, podemos escutar conexões TCP no endereço `127.0.0.1:7878`.
No endereço, a parte antes dos dois-pontos é um endereço IP que representa seu
computador (é o mesmo em todos os computadores e não representa especificamente
o computador dos autores), e `7878` é a porta. Escolhemos essa porta por dois
motivos. Normalmente, o HTTP não é aceito nessa porta, portanto é improvável que
nosso servidor entre em conflito com qualquer outro servidor web que você possa
ter em execução na máquina, e 7878 é _rust_ digitado em um telefone.

A função `bind` neste cenário funciona como a função `new` no sentido de que
retornará uma nova instância de `TcpListener`. A função se chama `bind` porque,
em redes, conectar-se a uma porta para escutá-la é conhecido como “vincular-se a
uma porta”.

A função `bind` retorna um `Result<T, E>`, o que indica que é possível que a
vinculação falhe, por exemplo, se executássemos duas instâncias de nosso
programa e, portanto, tivéssemos dois programas escutando a mesma porta. Como
estamos escrevendo um servidor básico apenas para fins de aprendizado, não nos
preocuparemos em tratar esses tipos de erro. Em vez disso, usamos `unwrap` para
interromper o programa se ocorrerem erros.

O método `incoming` em `TcpListener` retorna um iterador que nos dá uma
sequência de streams (mais especificamente, streams do tipo `TcpStream`). Um
único _stream_ representa uma conexão aberta entre o cliente e o servidor.
_Conexão_ é o nome do processo completo de requisição e resposta em que um
cliente se conecta ao servidor, o servidor gera uma resposta e o servidor fecha
a conexão. Assim, leremos do `TcpStream` para ver o que o cliente enviou e
depois escreveremos nossa resposta no stream para enviar dados de volta ao
cliente. De modo geral, esse laço `for` processará cada conexão por vez e
produzirá uma série de streams para tratarmos.

Por enquanto, nosso tratamento do stream consiste em chamar `unwrap` para
encerrar o programa se o stream tiver algum erro. Se não houver erros, o
programa imprime uma mensagem. Adicionaremos mais funcionalidades para o caso de
sucesso na próxima listagem. O motivo pelo qual podemos receber erros do método
`incoming` quando um cliente se conecta ao servidor é que, na verdade, não
estamos iterando sobre conexões. Estamos iterando sobre _tentativas de conexão_.
A conexão pode não ser bem-sucedida por vários motivos, muitos deles específicos
do sistema operacional. Por exemplo, muitos sistemas operacionais têm um limite
para o número de conexões abertas simultaneamente que podem suportar. Novas
tentativas de conexão além desse número produzirão um erro até que algumas das
conexões abertas sejam fechadas.

Vamos experimentar executar esse código! Invoque `cargo run` no terminal e
depois carregue _127.0.0.1:7878_ em um navegador web. O navegador deve mostrar
uma mensagem de erro como “Connection reset” porque o servidor no momento não
está enviando nenhum dado de volta. Mas, ao olhar para o terminal, você deverá
ver várias mensagens que foram impressas quando o navegador se conectou ao
servidor!

```text
     Running `target/debug/hello`
Connection established!
Connection established!
Connection established!
```

Às vezes, você verá várias mensagens impressas para uma única requisição do
navegador. O motivo pode ser que o navegador esteja fazendo uma requisição para
a página e também outra para outros recursos, como o ícone _favicon.ico_ que
aparece na aba do navegador.

Também pode ser que o navegador esteja tentando se conectar ao servidor várias
vezes porque o servidor não está respondendo com nenhum dado. Quando `stream`
sai de escopo e é descartado no fim do laço, a conexão é fechada como parte da
implementação de `drop`. Às vezes, os navegadores lidam com conexões fechadas
tentando novamente, pois o problema pode ser temporário.

Às vezes, os navegadores também abrem várias conexões com o servidor sem enviar
nenhuma requisição para que, se *de fato* enviarem requisições mais tarde, elas
possam ocorrer mais rapidamente. Quando isso acontece, nosso servidor verá cada
conexão, independentemente de haver requisições por essa conexão. Muitas versões
de navegadores baseados no Chrome fazem isso, por exemplo. Você pode desativar
essa otimização usando o modo de navegação privada ou outro navegador.

O importante é que conseguimos obter um identificador para uma conexão TCP!

Lembre-se de interromper o programa pressionando <kbd>ctrl</kbd>-<kbd>C</kbd>
quando terminar de executar uma versão específica do código. Depois, reinicie o
programa invocando o comando `cargo run` após cada conjunto de alterações no
código para garantir que está executando o código mais recente.

### Leitura da requisição

Vamos implementar a funcionalidade de ler a requisição do navegador! Para
separar as responsabilidades de primeiro obter uma conexão e depois realizar
alguma ação com ela, começaremos uma nova função para processar conexões. Nessa
nova função `handle_connection`, leremos dados do stream TCP e os imprimiremos
para podermos ver os dados que o navegador está enviando. Altere o código para
que fique como na Listagem 21-2.

<Listing number="21-2" file-name="src/main.rs" caption="Leitura do `TcpStream` e impressão dos dados">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-02/src/main.rs}}
```

</Listing>

Trazemos `std::io::BufReader` e `std::io::prelude` para o escopo para ter acesso
a traits e tipos que nos permitem ler do stream e escrever nele. No laço `for`
da função `main`, em vez de imprimir uma mensagem dizendo que estabelecemos uma
conexão, agora chamamos a nova função `handle_connection` e passamos o `stream`
a ela.

Na função `handle_connection`, criamos uma nova instância de `BufReader` que
envolve uma referência ao `stream`. O `BufReader` adiciona armazenamento em
buffer gerenciando para nós as chamadas aos métodos da trait `std::io::Read`.

Criamos uma variável chamada `http_request` para coletar as linhas da requisição
que o navegador envia ao nosso servidor. Indicamos que queremos coletar essas
linhas em um vetor adicionando a anotação de tipo `Vec<_>`.

`BufReader` implementa a trait `std::io::BufRead`, que fornece o método `lines`.
O método `lines` retorna um iterador de `Result<String,
std::io::Error>` dividindo o stream de dados sempre que encontra um byte de nova
linha. Para obter cada `String`, aplicamos `map` e `unwrap` a cada `Result`. O
`Result` pode ser um erro se os dados não forem UTF-8 válido ou se houver um
problema na leitura do stream. Mais uma vez, um programa de produção deveria
tratar esses erros de maneira mais adequada, mas, por simplicidade, estamos
optando por interromper o programa em caso de erro.

O navegador sinaliza o fim de uma requisição HTTP enviando dois caracteres de
nova linha seguidos, portanto, para obter uma requisição do stream, pegamos
linhas até obtermos uma linha que seja a string vazia. Depois de coletar as
linhas no vetor, nós as imprimimos usando a formatação de depuração legível para
podermos examinar as instruções que o navegador web está enviando ao nosso
servidor.

Vamos experimentar esse código! Inicie o programa e faça uma requisição em um
navegador web novamente. Observe que ainda obteremos uma página de erro no
navegador, mas a saída de nosso programa no terminal agora será semelhante a
esta:

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-02
cargo run
make a request to 127.0.0.1:7878
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.42s
     Running `target/debug/hello`
Request: [
    "GET / HTTP/1.1",
    "Host: 127.0.0.1:7878",
    "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:99.0) Gecko/20100101 Firefox/99.0",
    "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8",
    "Accept-Language: en-US,en;q=0.5",
    "Accept-Encoding: gzip, deflate, br",
    "DNT: 1",
    "Connection: keep-alive",
    "Upgrade-Insecure-Requests: 1",
    "Sec-Fetch-Dest: document",
    "Sec-Fetch-Mode: navigate",
    "Sec-Fetch-Site: none",
    "Sec-Fetch-User: ?1",
    "Cache-Control: max-age=0",
]
```

Dependendo do navegador, você pode obter uma saída ligeiramente diferente. Agora
que estamos imprimindo os dados da requisição, podemos ver por que obtemos
várias conexões de uma única requisição do navegador examinando o caminho depois
de `GET` na primeira linha da requisição. Se todas as conexões repetidas
estiverem solicitando _/_, sabemos que o navegador está tentando buscar _/_
repetidamente porque não está recebendo resposta de nosso programa.

Vamos decompor esses dados da requisição para entender o que o navegador está
pedindo ao nosso programa.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-closer-look-at-an-http-request"></a>
<a id="looking-closer-at-an-http-request"></a>

### Análise mais detalhada de uma requisição HTTP

O HTTP é um protocolo baseado em texto, e uma requisição tem este formato:

```text
Method Request-URI HTTP-Version CRLF
headers CRLF
message-body
```

A primeira linha é a _linha de requisição_, que contém informações sobre o que o
cliente está solicitando. A primeira parte da linha de requisição indica o
método usado, como `GET` ou `POST`, que descreve como o cliente está fazendo
essa requisição. Nosso cliente usou uma requisição `GET`, o que significa que
está solicitando informações.

A parte seguinte da linha de requisição é _/_, que indica o _identificador
uniforme de recurso_ _(URI)_ que o cliente está solicitando. Um URI é quase, mas
não exatamente, a mesma coisa que um _localizador uniforme de recurso_ _(URL)_.
A diferença entre URIs e URLs não é importante para nossos propósitos neste
capítulo, mas a especificação do HTTP usa o termo _URI_, portanto podemos
simplesmente substituir mentalmente o termo por _URL_ onde aparece _URI_ aqui.

A última parte é a versão do HTTP que o cliente usa e, em seguida, a linha de
requisição termina em uma sequência CRLF. (_CRLF_ significa _retorno de carro_ e
_avanço de linha_, termos da época das máquinas de escrever!) A sequência CRLF
também pode ser escrita como `\r\n`, em que `\r` é um retorno de carro e `\n` é
um avanço de linha. A _sequência CRLF_ separa a linha de requisição do restante
dos dados da requisição. Observe que, quando o CRLF é impresso, vemos uma nova
linha começar em vez de `\r\n`.

Examinando os dados da linha de requisição que recebemos ao executar nosso
programa até agora, vemos que `GET` é o método, _/_ é o URI da requisição e
`HTTP/1.1` é a versão.

Depois da linha de requisição, as linhas restantes a partir de `Host:` são
cabeçalhos. As requisições `GET` não têm corpo.

Experimente fazer uma requisição a partir de outro navegador ou solicitar outro
endereço, como _127.0.0.1:7878/test_, para ver como os dados da requisição
mudam.

Agora que sabemos o que o navegador está solicitando, vamos enviar alguns dados
de volta!

### Escrita de uma resposta

Vamos implementar o envio de dados em resposta a uma requisição do cliente. As
respostas têm o seguinte formato:

```text
HTTP-Version Status-Code Reason-Phrase CRLF
headers CRLF
message-body
```

A primeira linha é uma _linha de status_ que contém a versão do HTTP usada na
resposta, um código de status numérico que resume o resultado da requisição e
uma frase de motivo que fornece uma descrição textual do código de status.
Depois da sequência CRLF vêm os cabeçalhos, se houver, outra sequência CRLF e o
corpo da resposta.

Veja um exemplo de resposta que usa a versão 1.1 do HTTP e tem o código de
status 200, a frase de motivo OK, nenhum cabeçalho e nenhum corpo:

```text
HTTP/1.1 200 OK\r\n\r\n
```

O código de status 200 é a resposta padrão de sucesso. O texto é uma resposta
HTTP de sucesso minúscula. Vamos escrever isso no stream como nossa resposta a
uma requisição bem-sucedida! Na função `handle_connection`, remova o `println!`
que imprimia os dados da requisição e substitua-o pelo código da Listagem 21-3.

<Listing number="21-3" file-name="src/main.rs" caption="Escrita de uma pequena resposta HTTP de sucesso no stream">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-03/src/main.rs:here}}
```

</Listing>

A primeira linha nova define a variável `response` que contém os dados da
mensagem de sucesso. Em seguida, chamamos `as_bytes` em nossa `response` para
converter os dados da string em bytes. O método `write_all` em `stream` recebe
um `&[u8]` e envia esses bytes diretamente pela conexão. Como a operação
`write_all` pode falhar, usamos `unwrap` em qualquer resultado de erro, como
antes. Mais uma vez, em uma aplicação real, você adicionaria tratamento de erros
aqui.

Com essas alterações, vamos executar nosso código e fazer uma requisição. Já não
estamos imprimindo nenhum dado no terminal, portanto não veremos nenhuma saída
além da saída do Cargo. Quando carregar _127.0.0.1:7878_ em um navegador web,
você deverá obter uma página em branco em vez de um erro. Você acabou de
programar à mão o recebimento de uma requisição HTTP e o envio de uma resposta!

### Retorno de HTML de verdade

Vamos implementar a funcionalidade de retornar mais do que uma página em branco.
Crie o novo arquivo _hello.html_ na raiz do diretório do seu projeto, e não no
diretório _src_. Você pode inserir o HTML que quiser. A Listagem 21-4 mostra uma
possibilidade.

<Listing number="21-4" file-name="hello.html" caption="Um exemplo de arquivo HTML para retornar em uma resposta">

```html
{{#include ../listings/ch21-web-server/listing-21-05/hello.html}}
```

</Listing>

Este é um documento HTML5 mínimo com um título e um pouco de texto. Para que o
servidor retorne isso quando receber uma requisição, modificaremos
`handle_connection` como mostra a Listagem 21-5 para ler o arquivo HTML,
adicioná-lo à resposta como corpo e enviá-la.

<Listing number="21-5" file-name="src/main.rs" caption="Envio do conteúdo de *hello.html* como corpo da resposta">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-05/src/main.rs:here}}
```

</Listing>

Adicionamos `fs` à instrução `use` para trazer o módulo de sistema de arquivos
da biblioteca padrão para o escopo. O código para ler o conteúdo de um arquivo
para uma string deve parecer familiar. Nós o usamos quando lemos o conteúdo de
um arquivo para nosso projeto de E/S na Listagem 12-4.

Em seguida, usamos `format!` para adicionar o conteúdo do arquivo como corpo da
resposta de sucesso. Para garantir uma resposta HTTP válida, adicionamos o
cabeçalho `Content-Length`, que é definido como o tamanho do corpo de nossa
resposta, neste caso, o tamanho de `hello.html`.

Execute esse código com `cargo run` e carregue _127.0.0.1:7878_ em seu
navegador. Você deverá ver seu HTML renderizado!

No momento, estamos ignorando os dados da requisição em `http_request` e
simplesmente enviando de volta o conteúdo do arquivo HTML incondicionalmente.
Isso significa que, se você tentar solicitar _127.0.0.1:7878/something-else_ em
seu navegador, ainda receberá essa mesma resposta HTML. Por enquanto, nosso
servidor é muito limitado e não faz o que a maioria dos servidores web faz.
Queremos personalizar nossas respostas dependendo da requisição e só enviar de
volta o arquivo HTML para uma requisição bem-formada a _/_.

### Validação da requisição e resposta seletiva

No momento, nosso servidor web retornará o HTML do arquivo independentemente do
que o cliente tiver solicitado. Vamos adicionar a funcionalidade de verificar se
o navegador está solicitando _/_ antes de retornar o arquivo HTML e de retornar
um erro se o navegador solicitar qualquer outra coisa. Para isso, precisamos
modificar `handle_connection`, como mostra a Listagem 21-6. Esse novo código
compara o conteúdo da requisição recebida com o formato que sabemos que uma
requisição a _/_ tem e adiciona blocos `if` e `else` para tratar as requisições
de formas diferentes.

<Listing number="21-6" file-name="src/main.rs" caption="Tratamento de requisições a */* de forma diferente das outras requisições">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-06/src/main.rs:here}}
```

</Listing>

Vamos examinar apenas a primeira linha da requisição HTTP, então, em vez de ler
a requisição inteira para um vetor, chamamos `next` para obter o primeiro item
do iterador. O primeiro `unwrap` cuida do `Option` e interrompe o programa se o
iterador não tiver itens. O segundo `unwrap` trata o `Result` e tem o mesmo
efeito que o `unwrap` que estava no `map` adicionado na Listagem 21-2.

Em seguida, verificamos se `request_line` é igual à linha de requisição de uma
requisição GET ao caminho _/_. Se for, o bloco `if` retorna o conteúdo de nosso
arquivo HTML.

Se `request_line` _não_ for igual à requisição GET ao caminho _/_, isso
significa que recebemos alguma outra requisição. Adicionaremos código ao bloco
`else` em instantes para responder a todas as outras requisições.

Execute esse código agora e solicite _127.0.0.1:7878_. Você deverá obter o HTML
de _hello.html_. Se fizer qualquer outra requisição, como
_127.0.0.1:7878/something-else_, receberá um erro de conexão como os que viu ao
executar o código da Listagem 21-1 e da Listagem 21-2.

Agora vamos adicionar o código da Listagem 21-7 ao bloco `else` para retornar
uma resposta com o código de status 404, que sinaliza que o conteúdo da
requisição não foi encontrado. Também retornaremos um pouco de HTML para uma
página a ser renderizada no navegador indicando a resposta ao usuário final.

<Listing number="21-7" file-name="src/main.rs" caption="Resposta com o código de status 404 e uma página de erro se tiver sido solicitada qualquer coisa diferente de */*">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-07/src/main.rs:here}}
```

</Listing>

Aqui, nossa resposta tem uma linha de status com o código de status 404 e a
frase de motivo `NOT FOUND`. O corpo da resposta será o HTML do arquivo
_404.html_. Você precisará criar um arquivo _404.html_ ao lado de _hello.html_
para a página de erro. Mais uma vez, fique à vontade para usar o HTML que quiser
ou use o HTML de exemplo da Listagem 21-8.

<Listing number="21-8" file-name="404.html" caption="Exemplo de conteúdo da página a ser enviada de volta com qualquer resposta 404">

```html
{{#include ../listings/ch21-web-server/listing-21-07/404.html}}
```

</Listing>

Com essas alterações, execute seu servidor novamente. Solicitar _127.0.0.1:7878_
deve retornar o conteúdo de _hello.html_, e qualquer outra requisição, como
_127.0.0.1:7878/foo_, deve retornar o HTML de erro de _404.html_.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-touch-of-refactoring"></a>

### Refatoração

No momento, os blocos `if` e `else` têm muita repetição. Ambos leem arquivos e
escrevem o conteúdo dos arquivos no stream. As únicas diferenças são a linha de
status e o nome do arquivo. Vamos tornar o código mais conciso extraindo essas
diferenças para linhas separadas de `if` e `else` que atribuirão os valores da
linha de status e do nome do arquivo a variáveis. Poderemos então usar essas
variáveis incondicionalmente no código para ler o arquivo e escrever a resposta.
A Listagem 21-9 mostra o código resultante após a substituição dos grandes
blocos `if` e `else`.

<Listing number="21-9" file-name="src/main.rs" caption="Refatoração dos blocos `if` e `else` para conter apenas o código que difere entre os dois casos">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-09/src/main.rs:here}}
```

</Listing>

Agora os blocos `if` e `else` apenas retornam em uma tupla os valores
apropriados para a linha de status e o nome do arquivo. Em seguida, usamos a
desestruturação para atribuir esses dois valores a `status_line` e `filename`
usando um padrão na instrução `let`, como discutimos no Capítulo 19.

O código anteriormente duplicado agora está fora dos blocos `if` e `else` e usa
as variáveis `status_line` e `filename`. Isso facilita ver a diferença entre os
dois casos e significa que temos apenas um lugar para atualizar o código se
quisermos mudar o funcionamento da leitura do arquivo e da escrita da resposta.
O comportamento do código da Listagem 21-9 será o mesmo do código da Listagem
21-7.

Excelente! Agora temos um servidor web simples em aproximadamente 40 linhas de
código Rust que responde a uma requisição com uma página de conteúdo e a todas
as outras requisições com uma resposta 404.

Atualmente, nosso servidor é executado em uma única thread, o que significa que
só pode atender a uma requisição por vez. Vamos examinar como isso pode ser um
problema simulando algumas requisições lentas. Depois, resolveremos isso para
que nosso servidor possa tratar várias requisições ao mesmo tempo.
