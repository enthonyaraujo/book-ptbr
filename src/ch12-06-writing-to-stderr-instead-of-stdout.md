<!-- Old headings. Do not remove or links may break. -->

<a id="writing-error-messages-to-standard-error-instead-of-standard-output"></a>

## Redirecionamento de erros para a saída de erro padrão

No momento, estamos escrevendo toda a nossa saída para o terminal usando a macro
`println!`. Na maioria dos terminais, existem dois tipos de saída: a _saída
padrão_ (`stdout`) para informações gerais e a _saída de erro padrão_ (`stderr`)
para mensagens de erro. Essa distinção permite que os usuários optem por
direcionar a saída bem-sucedida de um programa para um arquivo, e ainda exibir
mensagens de erro na tela.

A macro `println!` é capaz apenas de imprimir na saída padrão, então precisamos
usar algo diferente para imprimir na saída de erro.

### Verificação de onde os erros são escritos

Primeiro, vamos observar como o conteúdo impresso pelo `minigrep` está
atualmente sendo escrito na saída padrão, incluindo as mensagens de erro que
desejamos escrever na saída de erro. Faremos isso redirecionando o fluxo de
saída padrão para um arquivo, enquanto provocamos intencionalmente um erro. Não
redirecionaremos o fluxo de erro padrão, de modo que qualquer conteúdo enviado
para a saída de erro continuará sendo exibido na tela.

Espera-se que os programas de linha de comando enviem mensagens de erro para o
fluxo de erro padrão para que ainda possamos ver as mensagens de erro na tela
mesmo quando redirecionamos o fluxo de saída padrão para um arquivo. No momento,
nosso programa não se comporta bem. Estamos prestes a ver que ele salva as
mensagens de erro em um arquivo!

Para demonstrar este comportamento, vamos executar o programa com `>` e o
caminho do arquivo, _output.txt_, para o qual queremos redirecionar o fluxo de
saída padrão. Nós não passaremos nenhum argumento, o que deveria causar um erro:

```console
$ cargo run > output.txt
```

A sintaxe `>` instrui o shell a escrever o conteúdo da saída padrão em
_output.txt_ em vez de exibi-lo na tela. Não vimos a mensagem de erro que
esperávamos ser impressa na tela, o que significa que ela deve ter sido gravada
no arquivo. Este é o conteúdo de _output.txt_:

```text
Problem parsing arguments: not enough arguments
```

Sim, nossa mensagem de erro está sendo impressa na saída padrão. É muito mais
útil que mensagens de erro como essa sejam impressas na saída de erro, para que
apenas os dados de uma execução bem-sucedida fiquem no arquivo. Vamos mudar
isso.

### Impressão de erros na saída de erro padrão

Vamos usar o código da Listagem 12-24 para alterar como as mensagens de erro são
impressas. Devido à refatoração que realizamos anteriormente neste capítulo,
todo o código que imprime mensagens de erro está em uma única função, `main`. A
biblioteca padrão fornece a macro `eprintln!` que imprime no fluxo de erro
padrão, por isso vamos alterar os dois lugares em que chamávamos `println!` para
imprimir erros e usar `eprintln!` em seu lugar.

<Listing number="12-24" file-name="src/main.rs" caption="Escrita de mensagens de erro na saída de erro padrão em vez de na saída padrão com `eprintln!`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-24/src/main.rs:here}}
```

</Listing>

Agora, execute novamente o programa da mesma forma, sem nenhum argumento e
redirecione a saída padrão com `>`:

```console
$ cargo run > output.txt
Problem parsing arguments: not enough arguments
```

Agora vemos o erro na tela e _output.txt_ está vazio, o que é o comportamento
que esperamos de programas de linha de comando.

Vamos executar o programa novamente com argumentos que não causem erro, mas
ainda redirecionando a saída padrão para um arquivo, assim:

```console
$ cargo run -- to poem.txt > output.txt
```

Não veremos nenhuma saída no terminal, e _output.txt_ conterá nossos resultados:

<span class="filename">Nome do arquivo: output.txt</span>

```text
Are you nobody, too?
How dreary to be somebody!
```

Isso demonstra que agora estamos usando a saída padrão para os resultados de uma
execução bem-sucedida e a saída de erro padrão para as mensagens de erro, como
convém.

## Resumo

Este capítulo recapitulou alguns dos conceitos principais que você já aprendeu
até agora e abordou como realizar operações comuns de E/S em Rust. Ao utilizar
argumentos da linha de comando, arquivos, variáveis de ambiente e a macro
`eprintln!` para exibir erros, você está agora preparado para escrever
aplicações de linha de comando. Com isso e os conceitos dos capítulos
anteriores, seu código será bem organizado, armazenará dados de forma eficaz
usando as estruturas de dados apropriadas, tratará erros de forma adequada e
será bem testado.

Em seguida, vamos explorar algumas características do Rust influenciadas por
linguagens funcionais: closures e iteradores.
