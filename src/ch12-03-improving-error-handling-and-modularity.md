## Refatoração para melhorar a modularidade e o tratamento de erros

Para melhorar nosso programa, vamos corrigir quatro problemas relacionados à
estrutura do programa e à forma como ele trata erros potenciais. Primeiro, a
função `main` agora realiza duas tarefas: analisa argumentos e lê arquivos. À
medida que o programa crescer, o número de tarefas distintas com que a função
`main` lidará aumentará. Quanto mais responsabilidades uma função adquire, mais
difícil será raciocinar sobre ela, mais difícil será testá-la e mais difícil
será modificá-la sem quebrar uma de suas partes. É melhor separar a
funcionalidade de forma que cada função seja responsável por uma única tarefa.

Este problema também está ligado ao segundo problema: embora `query` e
`file_path` sejam variáveis de configuração do nosso programa, variáveis como
`contents` são usadas para executar a lógica do programa. Quanto mais longa se
torna a função `main`, mais variáveis teremos que trazer para o escopo. Quanto
mais variáveis estiverem no escopo, mais difícil será manter o controle do
propósito de cada uma. É melhor agrupar as variáveis de configuração em uma
struct para tornar seu propósito claro.

O terceiro problema é que usamos `expect` para imprimir uma mensagem de erro
quando a leitura do arquivo falha, mas a mensagem de erro imprime apenas
`Should have been
able to read the file`. A leitura de um arquivo pode falhar de várias formas:
por exemplo, o arquivo pode estar ausente ou podemos não ter permissão para
abri-lo. Atualmente, independentemente da situação, imprimiríamos a mesma
mensagem de erro para tudo, o que não forneceria ao usuário nenhuma informação!

Quarto, usamos `expect` para lidar com um erro, e se o usuário executar nosso
programa sem especificar um número suficiente de argumentos, ele receberá um
erro `index out of bounds` do Rust que não explica claramente o problema. Seria
melhor se todo o código de tratamento de erros estivesse em um único local, para
que os futuros responsáveis pela manutenção tivessem apenas um lugar para
consultar o código caso a lógica de tratamento de erros precisasse ser alterada.
Ter todo o código de tratamento de erros em um único local também garantirá que
estamos imprimindo mensagens significativas para nossos usuários finais.

Vamos resolver esses quatro problemas refatorando nosso projeto.

<!-- Old headings. Do not remove or links may break. -->

<a id="separation-of-concerns-for-binary-projects"></a>

### Separação de responsabilidades em projetos binários

O problema organizacional de atribuir a responsabilidade por múltiplas tarefas à
função `main` é comum em muitos projetos binários. Como consequência, muitos
programadores em Rust acham útil dividir as diferentes responsabilidades de um
programa binário quando a função `main` começa a se tornar grande. Esse processo
tem os seguintes passos:

- Divida seu programa em um arquivo _main.rs_ e um arquivo _lib.rs_ e mova a
  lógica do programa para _lib.rs_.
- Desde que sua lógica de análise de linha de comando seja pequena, ela pode
  permanecer na função `main`.
- Quando a lógica de análise de linha de comando começa a se tornar complicada,
  extraia-a da função `main` para outras funções ou tipos.

As responsabilidades que permanecem na função `main` após este processo devem
ser limitadas às seguintes:

- Chamada à lógica de análise de argumentos com os valores dos argumentos
- Preparação de quaisquer outras configurações
- Chamada a uma função `run` no arquivo _lib.rs_
- Tratamento do erro se `run` retornar um erro

Este padrão trata da separação de responsabilidades: _main.rs_ encarrega-se de
executar o programa e _lib.rs_ trata de toda a lógica da tarefa em questão. Como
você não pode testar diretamente a função `main`, essa estrutura permite testar
toda a lógica do seu programa movendo-a para fora da função `main`. O código que
permanece na função `main` será pequeno o suficiente para que se possa verificar
se está correto apenas lendo-o. Vamos reescrever nosso programa seguindo esse
processo.

#### Extração do analisador de argumentos

Vamos extrair a funcionalidade de análise de argumentos para uma função que será
chamada pela função `main`. A Listagem 12-5 mostra o novo início da função
`main` que chama uma nova função `parse_config`, que definiremos em
_src/main.rs_.

<Listing number="12-5" file-name="src/main.rs" caption="Extração de uma função `parse_config` de `main`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-05/src/main.rs:here}}
```

</Listing>

Ainda estamos coletando os argumentos da linha de comando em um vetor, mas em
vez de atribuir o valor do argumento no índice 1 à variável `query` e o valor do
argumento no índice 2 à variável `file_path` dentro da função `main`, passamos
todo o vetor para a função `parse_config`. A função `parse_config` então contém
a lógica que determina qual argumento vai em qual variável e retorna os valores
para `main`. Ainda criamos as variáveis `query` e `file_path` dentro de `main`,
mas `main` não tem mais a responsabilidade de determinar a correspondência entre
os argumentos da linha de comando e as variáveis.

Essa reestruturação pode parecer excessiva para nosso pequeno programa, mas
estamos refatorando em passos pequenos e incrementais. Após fazer essa
alteração, execute o programa novamente para verificar se a análise de
argumentos ainda funciona. É bom verificar seu progresso com frequência, para
ajudar a identificar a causa de problemas quando eles ocorrerem.

#### Agrupamento de valores de configuração

Podemos dar outro passo pequeno para aprimorar ainda mais a função
`parse_config`. Atualmente, estamos retornando uma tupla, mas então
imediatamente a desmontamos novamente em partes individuais. Isso é um sinal de
que talvez não tenhamos a abstração correta ainda.

Outro indício de que há espaço para melhorias é a parte `config` de
`parse_config`, que implica que os dois valores que retornamos estão
relacionados e fazem parte de um mesmo valor de configuração. Atualmente, não
estamos transmitindo essa relação na estrutura dos dados, a não ser pelo
agrupamento dos dois valores em uma tupla. Em vez disso, colocaremos os dois
valores em uma única struct e daremos a cada campo da struct um nome
significativo. Isso fará com que os futuros responsáveis pela manutenção desse
código entendam melhor como os diferentes valores se relacionam e qual a sua
finalidade.

A Listagem 12-6 mostra as melhorias na função `parse_config`.

<Listing number="12-6" file-name="src/main.rs" caption="Refatoração de `parse_config` para retornar uma instância da struct `Config`">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-06/src/main.rs:here}}
```

</Listing>

Adicionamos uma struct chamada `Config` definida com os campos `query` e
`file_path`. A assinatura de `parse_config` agora indica que ela retorna um
valor de `Config`. No corpo de `parse_config`, onde antes retornávamos slices de
string que fazem referência a valores de `String` em `args`, agora definimos
`Config` para que detenha o ownership de valores de `String`. A variável `args`
em `main` é a proprietária dos valores dos argumentos e só permite que a função
`parse_config` os tome emprestados, o que significa que violaríamos as regras de
empréstimo do Rust se `Config` tentasse assumir o ownership dos valores em
`args`.

Existem várias formas de gerenciar os dados de `String`. A mais simples, embora
um pouco ineficiente, é chamar o método `clone` nos valores. Isso fará uma cópia
completa dos dados para que a instância de `Config` os possua, o que consome
mais tempo e memória do que armazenar uma referência aos dados da string. No
entanto, clonar os dados torna nosso código muito simples, pois não precisamos
gerenciar os lifetimes das referências. Nesse caso, sacrificar um pouco de
desempenho para ganhar simplicidade vale a pena.

> ### Vantagens e desvantagens do uso de `clone`
>
> Há uma tendência entre muitos Rustaceans de evitar o uso de `clone` para
> resolver problemas de ownership devido ao custo em tempo de execução. No
> [Capítulo 13][ch13]<!-- ignore -->, você aprenderá a usar métodos mais
> eficientes nessa situação. Mas, por enquanto, é aceitável copiar algumas
> strings para continuar avançando, pois essas cópias serão feitas apenas uma
> vez e o caminho do arquivo e a string de consulta são muito pequenos. É melhor
> ter um programa funcional que seja um pouco ineficiente do que tentar otimizar
> o código ao extremo já na primeira tentativa. À medida que você se tornar mais
> experiente com o Rust, será mais fácil começar com a solução mais eficiente,
> mas, por enquanto, chamar `clone` é perfeitamente aceitável.

Atualizamos `main` para que coloque a instância de `Config` retornada por
`parse_config` em uma variável chamada `config`, e atualizamos o código que
anteriormente usava as variáveis separadas `query` e `file_path` para que agora
utilize os campos da struct `Config`.

Agora nosso código transmite com mais clareza que `query` e `file_path` estão
relacionados e que seu propósito é configurar como o programa funcionará.
Qualquer código que utilize esses valores sabe onde encontrá-los na instância
`config`, nos campos nomeados de acordo com seu propósito.

#### Criação de um construtor para `Config`

Até agora, extraímos a lógica responsável por analisar os argumentos da linha de
comando da função `main` e a colocamos em uma função chamada `parse_config`.
Isso nos ajudou a perceber que os valores `query` e `file_path` estavam
relacionados, e que essa relação deveria ser expressa no código. Adicionamos
então uma struct `Config` para dar um nome à finalidade comum de `query` e
`file_path`, e para poder retornar os nomes dos valores como nomes de campos da
struct a partir da função `parse_config`.

Então, agora que o propósito da função `parse_config` é criar uma instância de
`Config`, podemos mudar `parse_config` de uma função simples para uma função
chamada `new` associada à struct `Config`. Fazer essa mudança tornará o código
mais idiomático. Podemos criar instâncias de tipos da biblioteca padrão, como
`String`, chamando `String::new`. Da mesma forma, ao mudar `parse_config` para
uma função `new` associada a `Config`, seremos capazes de criar instâncias de
`Config` chamando `Config::new`. A Listagem 12-7 mostra as mudanças que
precisamos fazer.

<Listing number="12-7" file-name="src/main.rs" caption="Alteração de `parse_config` para `Config::new`">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-07/src/main.rs:here}}
```

</Listing>

Atualizamos `main` onde chamávamos `parse_config` para chamar agora
`Config::new`. Mudamos o nome de `parse_config` para `new` e movemos a função
para dentro de um bloco `impl`, o que associa a função `new` à struct `Config`.
Tente compilar novamente este código para garantir que funcione.

### Correção do tratamento de erros

Agora vamos trabalhar na correção do nosso tratamento de erros. Lembre-se de que
tentar acessar os valores no vetor `args` no índice 1 ou no índice 2 fará o
programa entrar em pânico se o vetor contiver menos de três itens. Tente
executar o programa sem nenhum argumento. Veja o resultado:

```console
{{#include ../listings/ch12-an-io-project/listing-12-07/output.txt}}
```

A linha `index out of bounds: the len is 1 but the index is 1` é uma mensagem de
erro destinada aos programadores. Ela não ajudará nossos usuários finais a
entenderem o que deveriam fazer em vez disso. Vamos corrigir isso agora.

#### Melhoria da mensagem de erro

Na Listagem 12-8, adicionamos uma verificação na função `new` que irá confirmar
que o slice é longo o suficiente antes de acessar o índice 1 e o índice 2. Se o
slice não for longo o suficiente, o programa entra em pânico e exibe uma
mensagem de erro melhor.

<Listing number="12-8" file-name="src/main.rs" caption="Adição de uma verificação do número de argumentos">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-08/src/main.rs:here}}
```

</Listing>

Este código é semelhante à [função `Guess::new` que escrevemos na Listagem
9-13][ch9-custom-types]<!-- ignore -->, onde chamávamos `panic!` quando o
argumento `value` estava fora do intervalo de valores válidos. Aqui, em vez de
verificar um intervalo de valores, estamos verificando se o comprimento de
`args` é pelo menos `3` e o restante da função pode operar sob a suposição de
que essa condição foi atendida. Se `args` tiver menos de três itens, essa
condição será `true`, e chamaremos a macro `panic!` para encerrar o programa
imediatamente.

Com essas poucas linhas adicionais de código no método `new`, vamos executar o
programa sem nenhum argumento novamente para ver como é o erro agora:

```console
{{#include ../listings/ch12-an-io-project/listing-12-08/output.txt}}
```

Essa saída é melhor. Agora temos uma mensagem de erro razoável. No entanto,
também temos informações excessivas que não queremos fornecer aos nossos
usuários. Talvez a técnica que usamos na Listagem 9-13 não seja a melhor para
esse caso: uma chamada a `panic!` é mais apropriada para um problema de
programação do que para um problema de uso, [como discutido no Capítulo
9][ch9-error-guidelines]<!-- ignore -->. Em vez disso, usaremos a outra técnica
que você aprendeu no Capítulo 9 — [retornar um
`Result`][ch9-result]<!-- ignore --> que indica sucesso ou um erro.

<!-- Old headings. Do not remove or links may break. -->

<a id="returning-a-result-from-new-instead-of-calling-panic"></a>

#### Retorno de um `Result` em vez de uma chamada a `panic!`

Em vez disso, podemos retornar um valor de `Result` que conterá uma instância de
`Config` no caso de sucesso e descreverá o problema no caso de erro. Vamos
também mudar o nome da função de `new` para `build`, pois muitos programadores
esperam que funções `new` nunca falhem. Quando `Config::build` se comunica com
`main`, podemos usar o tipo `Result` para indicar que houve um problema. Então,
podemos alterar `main` para converter a variante `Err` em um erro mais prático
para nossos usuários, sem o texto adicional sobre `thread
'main'` e `RUST_BACKTRACE` que uma chamada a `panic!` gera.

A Listagem 12-9 mostra as alterações que precisamos fazer no valor de retorno da
função que agora chamamos de `Config::build` e no corpo da função para que ela
retorne um `Result`. Observe que isso não compilará até que também atualizemos
`main`, o que faremos na próxima listagem.

<Listing number="12-9" file-name="src/main.rs" caption="Retorno de um `Result` pela função `Config::build`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-09/src/main.rs:here}}
```

</Listing>

Nossa função `build` retorna um `Result` com uma instância de `Config` no caso
de sucesso e um literal de string no caso de erro. Os valores de erro serão
sempre literais de string que possuem o lifetime `'static`.

Nós fizemos duas alterações no corpo da função: em vez de chamar `panic!` quando
o usuário não passa argumentos suficientes, agora retornamos um valor `Err`, e
envolvemos o valor de retorno `Config` em um `Ok`. Essas mudanças fazem com que
a função fique de acordo com sua nova assinatura de tipo.

Retornar um valor `Err` da função `Config::build` permite que a função `main`
trate o valor `Result` retornado pela função `build` e encerre o processo de
forma mais limpa no caso de erro.

<!-- Old headings. Do not remove or links may break. -->

<a id="calling-confignew-and-handling-errors"></a>

#### Chamada de `Config::build` e tratamento de erros

Para lidar com o caso de erro e imprimir uma mensagem amigável ao usuário,
precisamos atualizar `main` para lidar com o `Result` retornado por
`Config::build`, como mostrado na Listagem 12-10. Vamos também assumir a
responsabilidade de encerrar a ferramenta de linha de comando com um código de
saída diferente de zero, deixando de lado o `panic!` e implementando isso
manualmente. Um código de saída diferente de zero é uma convenção para indicar
ao processo que chamou nosso programa que o programa encerrou em estado de erro.

<Listing number="12-10" file-name="src/main.rs" caption="Encerramento com um código de erro se a construção de uma instância de `Config` falhar">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-10/src/main.rs:here}}
```

</Listing>

Nesta listagem, usamos um método que ainda não tratamos com detalhes:
`unwrap_or_else`, definido em `Result<T, E>` pela biblioteca padrão. O uso de
`unwrap_or_else` permite definir um tratamento personalizado de erro que não
envolve `panic!`. Se o `Result` for um valor `Ok`, o comportamento desse método
é semelhante ao de `unwrap`: ele retorna o valor interno que o `Ok` está
envolvendo. No entanto, se o valor for um `Err`, esse método chama o código
dentro da closure, que é uma função anônima que definimos e passamos como
argumento para `unwrap_or_else`. Vamos abordar closures com mais detalhes no
[Capítulo 13][ch13]<!-- ignore -->. Por enquanto, você só precisa saber que
`unwrap_or_else` passará o valor interno do `Err`, que, neste caso, é a string
estática `"not enough arguments"` que adicionamos na Listagem 12-9, para a nossa
closure por meio do argumento `err` que aparece entre as barras verticais. O
código dentro da closure então pode usar o valor `err` quando for executado.

Adicionamos uma nova linha `use` para trazer `process` da biblioteca padrão para
o escopo. O código dentro da closure que será executado no caso de erro tem
apenas duas linhas. Imprimimos o valor `err` e então chamamos `process::exit`. A
função `process::exit` interromperá imediatamente o programa e retornará o
número passado como código de saída. Isso é semelhante ao tratamento baseado em
`panic!` que usamos na Listagem 12-8, mas não obtemos mais as saídas adicionais.
Vamos testar:

```console
{{#include ../listings/ch12-an-io-project/listing-12-10/output.txt}}
```

Ótimo! Esta saída é muito mais amigável para nossos usuários.

<!-- Old headings. Do not remove or links may break. -->

<a id="extracting-logic-from-the-main-function"></a>

### Extração da lógica de `main`

Agora que terminamos a refatoração da análise de configuração, vamos voltar para
a lógica do programa. Como afirmamos em [“Separação de responsabilidades em
projetos binários”](#separation-of-concerns-for-binary-projects)<!-- ignore -->,
extrairemos uma função chamada `run` que conterá toda a lógica atualmente
presente na função `main` que não esteja relacionada à configuração inicial ou
ao tratamento de erros. Quando terminarmos, a função `main` será concisa e fácil
de verificar por inspeção, e seremos capazes de escrever testes para toda a
outra lógica.

A Listagem 12-11 mostra a pequena melhoria incremental de extrair uma função
`run`.

<Listing number="12-11" file-name="src/main.rs" caption="Extração de uma função `run` que contém a lógica restante do programa">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-11/src/main.rs:here}}
```

</Listing>

A função `run` agora contém toda a lógica restante da função `main`, iniciando
pela leitura do arquivo. A função `run` recebe a instância `Config` como
argumento.

<!-- Old headings. Do not remove or links may break. -->

<a id="returning-errors-from-the-run-function"></a>

#### Retorno de erros de `run`

Com a lógica restante do programa separada na função `run`, podemos melhorar o
tratamento de erros, da mesma forma que fizemos com `Config::build` na Listagem
12-9. Em vez de permitir que o programa entre em pânico chamando `expect`, a
função `run` retornará um `Result<T, E>` quando algo der errado. Isso permitirá
que consolidemos ainda mais a lógica de tratamento de erros dentro de `main` de
forma amigável ao usuário. A Listagem 12-12 mostra as alterações que precisamos
fazer na assinatura e no corpo da função `run`.

<Listing number="12-12" file-name="src/main.rs" caption="Alteração da função `run` para retornar `Result`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-12/src/main.rs:here}}
```

</Listing>

Fizemos três mudanças significativas aqui. Primeiro, mudamos o tipo de retorno
da função `run` para `Result<(), Box<dyn Error>>`. Essa função retornava
anteriormente o tipo unitário, `()`, e continuamos com esse valor como retorno
no caso de `Ok`.

Para o tipo de erro, usamos o objeto de trait `Box<dyn Error>` (e trazemos
`std::error::Error` para o escopo com uma instrução `use` no início). Vamos
abordar os objetos de trait no [Capítulo 18][ch18]<!-- ignore -->. Por enquanto,
basta saber que `Box<dyn Error>` significa que a função retornará um tipo que
implementa a trait `Error`, mas não é necessário especificar qual será o tipo
específico do valor de retorno. Isso nos dá flexibilidade para retornar valores
de erro que possam ter tipos diferentes em casos diferentes. A palavra-chave
`dyn` é abreviação de _dinâmico_.

Segundo, removemos a chamada a `expect` em favor do operador `?`, como discutido
no [Capítulo 9][ch9-question-mark]<!-- ignore -->. Em vez de chamar `panic!` em
caso de erro, o `?` retornará o valor de erro da função atual para o chamador
tratar.

Terceiro, a função `run` agora retorna um valor `Ok` no caso de sucesso.
Declaramos o tipo de sucesso da função `run` como `()` na assinatura, o que
significa que precisamos colocar o valor do tipo unitário dentro do valor `Ok`.
Essa sintaxe `Ok(())` pode parecer um pouco estranha no início. Mas usar `()`
dessa forma é a maneira idiomática de indicar que estamos chamando `run` apenas
para seus efeitos colaterais. Ela não retorna um valor de que precisamos.

Quando você executa este código, ele compilará, mas exibirá uma advertência:

```console
{{#include ../listings/ch12-an-io-project/listing-12-12/output.txt}}
```

O Rust nos diz que nosso código ignorou o valor `Result` e o valor `Result` pode
indicar que ocorreu um erro. Mas não estamos verificando se houve ou não um
erro, e o compilador nos lembra que provavelmente queríamos ter algum código de
tratamento de erros aqui! Vamos corrigir esse problema agora.

#### Tratamento dos erros retornados por `run` em `main`

Vamos verificar erros e tratá-los usando uma técnica semelhante à que usamos com
`Config::build` na Listagem 12-10, mas com uma pequena diferença:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/no-listing-01-handling-errors-in-main/src/main.rs:here}}
```

Usamos `if let` em vez de `unwrap_or_else` para verificar se `run` retorna um
valor `Err` e chamar `process::exit(1)` se isso ocorrer. A função `run` não
retorna um valor ao qual queiramos aplicar `unwrap` da mesma forma que
`Config::build` retorna a instância `Config`. Como `run` retorna `()` no caso de
sucesso, apenas nos interessa detectar um erro, portanto não precisamos de
`unwrap_or_else` para retornar o valor desempacotado, que seria apenas `()`.

Os corpos das funções `if let` e `unwrap_or_else` são os mesmos nos dois casos:
nós imprimimos o erro e saímos.

### Separação do código em um crate de biblioteca

Nosso projeto `minigrep` está indo muito bem! Agora vamos dividir o arquivo
_src/main.rs_ e colocar algum código no arquivo _src/lib.rs_. Dessa forma,
podemos testar o código e ter um arquivo _src/main.rs_ com menos
responsabilidades.

Vamos definir o código responsável pela busca de texto em _src/lib.rs_ em vez de
_src/main.rs_, o que nos permitirá (ou permitirá a qualquer outro usuário da
nossa biblioteca `minigrep`) chamar a função de busca a partir de outros
contextos além do nosso binário `minigrep`.

Primeiro, vamos definir a assinatura da função `search` no arquivo _src/lib.rs_,
como mostrado na Listagem 12-13, com um corpo que chama a macro
`unimplemented!`. Explicaremos a assinatura com mais detalhe quando completarmos
a implementação.

<Listing number="12-13" file-name="src/lib.rs" caption="Definição da função `search` em *src/lib.rs*">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-13/src/lib.rs}}
```

</Listing>

Nós usamos a palavra-chave `pub` na definição da função para indicar que
`search` faz parte da API pública do nosso crate de biblioteca. Agora temos um
crate de biblioteca que podemos usar a partir do nosso crate binário e que
podemos testar!

Agora precisamos trazer o código definido em _src/lib.rs_ para o escopo do crate
binário em _src/main.rs_ e chamá-lo, como mostrado na Listagem 12-14.

<Listing number="12-14" file-name="src/main.rs" caption="Uso do crate de biblioteca `minigrep` e de sua função `search` em *src/main.rs*">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-14/src/main.rs:here}}
```

</Listing>

Adicionamos uma linha `use minigrep::search` para trazer a função `search` do
crate de biblioteca para o escopo do crate binário. Em seguida, na função `run`,
em vez de imprimir o conteúdo do arquivo, chamamos a função `search` e passamos
o valor `config.query` e `contents` como argumentos. Em seguida, `run` utilizará
um laço `for` para imprimir cada linha retornada pela função `search` que
corresponde à consulta. Este também é um bom momento para remover as chamadas
`println!` na função `main` que exibiam a consulta e o caminho do arquivo, para
que o programa imprima apenas os resultados da busca (se não houver erros).

Note que a função de busca irá coletar todos os resultados em um vetor que será
retornado antes de qualquer impressão acontecer. Esta implementação pode ser
lenta para exibir resultados ao fazer buscas em arquivos grandes, porque os
resultados não são impressos enquanto são encontrados. Discutiremos uma possível
forma de corrigir isso usando iteradores no Capítulo 13.

Ufa! Deu muito trabalho, mas preparamos o terreno para ter sucesso no futuro.
Agora é muito mais fácil tratar os erros e tornamos o código mais modular. Daqui
em diante, faremos quase todo o trabalho em _src/lib.rs_.

Vamos aproveitar essa nova modularidade fazendo algo que teria sido difícil com
o código antigo, mas é fácil com o novo código: vamos escrever alguns testes!

[ch13]: ch13-00-functional-features.html
[ch9-custom-types]: ch09-03-to-panic-or-not-to-panic.html#creating-custom-types-for-validation
[ch9-error-guidelines]: ch09-03-to-panic-or-not-to-panic.html#guidelines-for-error-handling
[ch9-result]: ch09-02-recoverable-errors-with-result.html
[ch18]: ch18-00-oop.html
[ch9-question-mark]: ch09-02-recoverable-errors-with-result.html#a-shortcut-for-propagating-errors-the--operator
