## Como aceitar argumentos da linha de comando

Vamos criar um novo projeto com o comando de sempre, `cargo new`. Vamos chamar
nosso projeto de `minigrep` para diferenciá-lo da ferramenta `grep` que você
pode já ter no seu sistema:

```console
$ cargo new minigrep
     Created binary (application) `minigrep` project
$ cd minigrep
```

A primeira tarefa é fazer `minigrep` aceitar seus dois argumentos de linha de
comando: o caminho do arquivo e uma string para ser buscada. Ou seja, queremos
que nosso programa seja executado com `cargo run`, dois hifens para indicar que
os argumentos seguintes são para o nosso programa e não para o `cargo`, uma
string para ser buscada e o caminho de um arquivo em que fazer a busca, assim:

```console
$ cargo run -- searchstring example-filename.txt
```

Agora, o programa gerado por `cargo new` não consegue processar os argumentos
que lhe fornecemos. Algumas bibliotecas existentes no
[crates.io](https://crates.io/) podem ajudar a escrever um programa que aceite
argumentos da linha de comando, mas como você está apenas aprendendo este
conceito, vamos implementar essa capacidade por conta própria.

### Leitura dos valores dos argumentos

Para permitir que o `minigrep` leia os valores dos argumentos da linha de
comando que lhe são passados, precisaremos da função `std::env::args` fornecida
na biblioteca padrão do Rust. Essa função retorna um iterador dos argumentos da
linha de comando passados para o `minigrep`. Abordaremos os iteradores em
detalhes no [Capítulo 13][ch13]<!-- ignore
-->. Por enquanto, você precisa apenas saber dois detalhes sobre iteradores: os
iteradores produzem uma sequência de valores, e podemos chamar o método
`collect` em um iterador para transformá-lo em uma coleção, como um vetor, que
contém todos os elementos produzidos pelo iterador.

O código da Listagem 12-1 permite que o programa `minigrep` leia quaisquer
argumentos da linha de comando passados para ele e depois reúna os valores em um
vetor.

<Listing number="12-1" file-name="src/main.rs" caption="Coleta dos argumentos da linha de comando em um vetor e impressão desses argumentos">

```rust
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-01/src/main.rs}}
```

</Listing>

Primeiro, colocamos o módulo `std::env` no escopo com uma instrução `use` para
que possamos usar sua função `args`. Observe que a função `std::env::args` está
aninhada em dois níveis de módulos. Como discutimos no [Capítulo
7][ch7-idiomatic-use]<!-- ignore -->, em casos em que a função desejada está
aninhada em mais de um módulo, escolhemos trazer o módulo pai para o escopo em
vez da função. Assim, podemos facilmente usar outras funções do `std::env`.
Também é menos ambíguo do que adicionar `use std::env::args` e depois chamar a
função apenas com `args`, pois `args` poderia facilmente ser confundido com uma
função definida no módulo atual.

> ### A função `args` e Unicode inválido
>
> Note que `std::env::args` entrará em pânico se algum argumento contiver
> Unicode inválido. Se o seu programa precisar aceitar argumentos contendo
> Unicode inválido, use `std::env::args_os` em vez disso. Essa função retorna um
> iterador que produz valores de `OsString` em vez de valores de `String`.
> Escolhemos usar `std::env::args` aqui por simplicidade, pois os valores de
> `OsString` diferem por plataforma e são mais complexos de manipular do que os
> valores de `String`.

Na primeira linha de `main`, chamamos `env::args`, e imediatamente usamos
`collect` para transformar o iterador em um vetor contendo todos os valores
produzidos pelo iterador. Podemos usar a função `collect` para criar diversos
tipos de coleções, por isso anotamos explicitamente o tipo de `args` para
especificar que desejamos um vetor de strings. Embora você raramente precise
anotar tipos em Rust, a função `collect` é uma das que frequentemente exigem
essa anotação, pois o Rust não consegue inferir o tipo de coleção desejada.

Finalmente, imprimimos o vetor usando a macro de depuração. Vamos tentar
executar o código primeiro sem argumentos e depois com dois argumentos:

```console
{{#include ../listings/ch12-an-io-project/listing-12-01/output.txt}}
```

```console
{{#include ../listings/ch12-an-io-project/output-only-01-with-args/output.txt}}
```

Observe que o primeiro valor no vetor é `"target/debug/minigrep"`, que é o nome
do nosso binário. Isso corresponde ao comportamento da lista de argumentos em C,
permitindo que os programas usem o nome pelo qual foram invocados durante a
execução. É muitas vezes conveniente ter acesso ao nome do programa, caso você
queira imprimi-lo em mensagens ou alterar o comportamento do programa com base
no alias da linha de comando usado para invocar o programa. Mas, para os fins
deste capítulo, vamos ignorar esse valor e manter apenas os dois argumentos de
que precisamos.

### Armazenamento dos valores dos argumentos em variáveis

O programa já consegue acessar os valores especificados como argumentos da linha
de comando. Agora precisamos salvar os valores dos dois argumentos em variáveis
para que possamos usar esses valores ao longo do restante do programa. Fazemos
isso na Listagem 12-2.

<Listing number="12-2" file-name="src/main.rs" caption="Criação de variáveis para armazenar o argumento de consulta e o argumento de caminho do arquivo">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-02/src/main.rs}}
```

</Listing>

Como vimos quando imprimimos o vetor, o nome do programa ocupa o primeiro valor
no vetor em `args[0]`, então estamos iniciando os argumentos a partir do índice 1.
O primeiro argumento que `minigrep` recebe é a string que estamos buscando,
então colocamos uma referência ao primeiro argumento na variável `query`. O
segundo argumento será o caminho do arquivo, então colocamos uma referência ao
segundo argumento na variável `file_path`.

Nós imprimimos temporariamente os valores dessas variáveis para comprovar que o
código está funcionando conforme queremos. Vamos executar novamente este
programa com os argumentos `test` e `sample.txt`:

```console
{{#include ../listings/ch12-an-io-project/listing-12-02/output.txt}}
```

Ótimo, o programa está funcionando! Os valores dos argumentos de que precisamos
estão sendo salvos nas variáveis corretas. Mais adiante, adicionaremos
tratamento de erros para lidar com certas possíveis situações de erro, como
quando o usuário não fornece argumentos. Por enquanto, ignoraremos essa situação
e nos concentraremos em adicionar o recurso de leitura de arquivos.

[ch13]: ch13-00-functional-features.html
[ch7-idiomatic-use]: ch07-04-bringing-paths-into-scope-with-the-use-keyword.html#creating-idiomatic-use-paths
