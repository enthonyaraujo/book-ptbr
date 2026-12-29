## Erros recuperáveis com `Result`

A maioria dos erros não é grave o suficiente para exigir a interrupção completa
do programa. Às vezes, uma função falha por um motivo que você pode interpretar
facilmente e ao qual pode responder. Por exemplo, se você tentar abrir um
arquivo e a operação falhar porque o arquivo não existe, talvez queira criar o
arquivo em vez de encerrar o processo.

Lembre-se de que, como vimos em [“Tratamento de possíveis falhas com
`Result`”][handle_failure]<!--
ignore --> no Capítulo 2, o enum `Result` é definido com duas variantes, `Ok` e
`Err`, da seguinte maneira:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

Os parâmetros `T` e `E` são parâmetros de tipo genéricos. Discutiremos os
genéricos em mais detalhes no Capítulo 10. O que você precisa saber agora é que
`T` representa o tipo do valor que será retornado em caso de sucesso dentro da
variante `Ok`, e `E` representa o tipo do erro que será retornado em caso de
falha dentro da variante `Err`. Como `Result` tem esses parâmetros de tipo
genéricos, podemos usar o tipo `Result` e as funções definidas nele em muitas
situações diferentes em que o valor de sucesso e o valor de erro que queremos
retornar podem variar.

Vamos chamar uma função que retorna um valor de `Result` porque pode falhar. Na
Listagem 9-3, tentamos abrir um arquivo.

<Listing number="9-3" file-name="src/main.rs" caption="Abertura de um arquivo">

```rust
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-03/src/main.rs}}
```

</Listing>

O tipo de retorno de `File::open` é um `Result<T, E>`. O parâmetro genérico `T`
foi preenchido pela implementação de `File::open` com o tipo do valor de
sucesso, `std::fs::File`, que é um identificador de arquivo. O tipo de `E` usado
no valor de erro é `std::io::Error`. Esse tipo de retorno significa que a
chamada a `File::open` pode ter sucesso e retornar um identificador de arquivo
que podemos usar para leitura ou escrita. A chamada à função também pode falhar.
Por exemplo, o arquivo pode não existir ou podemos não ter permissão para
acessá-lo. A função `File::open` precisa de uma maneira de nos informar se teve
sucesso ou se falhou e, ao mesmo tempo, nos fornecer o identificador do arquivo
ou informações sobre o erro. É exatamente isso que o enum `Result` comunica.

Se `File::open` tiver sucesso, o valor da variável `greeting_file_result` será
uma instância de `Ok` que contém um identificador de arquivo. Em caso de falha,
o valor de `greeting_file_result` será uma instância de `Err` que contém mais
informações sobre o tipo de erro ocorrido.

Precisamos acrescentar algo ao código da Listagem 9-3 para tomar medidas
diferentes dependendo do valor que `File::open` retornar. A Listagem 9-4 mostra
uma forma de tratar o `Result` usando uma ferramenta básica, a expressão `match`
que discutimos no Capítulo 6.

<Listing number="9-4" file-name="src/main.rs" caption="Uso de uma expressão `match` para tratar as variantes de `Result` que podem ser retornadas">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-04/src/main.rs}}
```

</Listing>

Observe que, assim como o enum `Option`, o enum `Result` e suas variantes foram
trazidos para o escopo pelo prelúdio, por isso não precisamos especificar
`Result::` antes das variantes `Ok` e `Err` nos braços de `match`.

Quando o resultado for `Ok`, esse código retornará o valor interno `file` da
variante `Ok`, e então atribuiremos esse identificador de arquivo à variável
`greeting_file`. Depois do `match`, podemos usar o identificador de arquivo para
leitura ou escrita.

O outro braço do `match` trata o caso em que recebemos um valor `Err` de
`File::open`. Neste exemplo, optamos por chamar a macro `panic!`. Se não houver
um arquivo chamado _hello.txt_ no diretório atual e executarmos esse código,
veremos a seguinte saída da macro `panic!`:

```console
{{#include ../listings/ch09-error-handling/listing-09-04/output.txt}}
```

Como de costume, essa saída nos diz exatamente o que deu errado.

### Correspondência com erros distintos

O código da Listagem 9-4 chamará `panic!` independentemente do motivo da falha
de `File::open`. No entanto, queremos tomar medidas diferentes para diferentes
motivos de falha. Se `File::open` falhar porque o arquivo não existe, queremos
criar o arquivo e retornar o identificador do novo arquivo. Se `File::open`
falhar por qualquer outro motivo, por exemplo, porque não temos permissão para
abrir o arquivo, ainda queremos que o código chame `panic!` da mesma forma que
na Listagem 9-4. Para isso, adicionamos uma expressão `match` interna, mostrada
na Listagem 9-5.

<Listing number="9-5" file-name="src/main.rs" caption="Tratamento de diferentes tipos de erro de maneiras distintas">

<!-- ignore this test because otherwise it creates hello.txt which causes other
tests to fail lol -->

```rust,ignore
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-05/src/main.rs}}
```

</Listing>

O tipo do valor que `File::open` retorna dentro da variante `Err` é `io::Error`,
uma struct fornecida pela biblioteca padrão. Essa struct tem um método, `kind`,
que podemos chamar para obter um valor de `io::ErrorKind`. O enum
`io::ErrorKind` é fornecido pela biblioteca padrão e tem variantes que
representam os diferentes tipos de erro que podem resultar de uma operação de
`io`. A variante que queremos usar é `ErrorKind::NotFound`, que indica que o
arquivo que estamos tentando abrir ainda não existe. Assim, fazemos a
correspondência com `greeting_file_result`, mas também temos uma correspondência
interna com `error.kind()`.

A condição que queremos verificar na correspondência interna é se o valor
retornado por `error.kind()` é a variante `NotFound` do enum `ErrorKind`. Se
for, tentamos criar o arquivo com `File::create`. No entanto, como
`File::create` também pode falhar, precisamos de um segundo braço na expressão
`match` interna. Quando não é possível criar o arquivo, uma mensagem de erro
diferente é impressa. O segundo braço do `match` externo permanece o mesmo, de
modo que o programa entra em pânico diante de qualquer erro que não seja o de
arquivo inexistente.

> #### Alternativas ao uso de `match` com `Result<T, E>`
>
> É muito `match`! A expressão `match` é muito útil, mas também é uma construção
> bastante primitiva. No Capítulo 13, você aprenderá sobre closures, usadas com
> muitos dos métodos definidos em `Result<T, E>`. Esses métodos podem ser mais
> concisos do que usar `match` para tratar valores de `Result<T, E>` no código.
>
> Por exemplo, aqui está outra forma de escrever a mesma lógica mostrada na
> Listagem 9-5, desta vez usando closures e o método `unwrap_or_else`:
>
> <!-- CAN'T EXTRACT SEE https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust,ignore
> use std::fs::File;
> use std::io::ErrorKind;
>
> fn main() {
>     let greeting_file = File::open("hello.txt").unwrap_or_else(|error| {
>         if error.kind() == ErrorKind::NotFound {
>             File::create("hello.txt").unwrap_or_else(|error| {
>                 panic!("Problem creating the file: {error:?}");
>             })
>         } else {
>             panic!("Problem opening the file: {error:?}");
>         }
>     });
> }
> ```
>
> Embora esse código tenha o mesmo comportamento que o da Listagem 9-5, não
> contém nenhuma expressão `match` e é mais fácil de ler. Volte a esse exemplo
> depois de ler o Capítulo 13 e consulte o método `unwrap_or_else` na
> documentação da biblioteca padrão. Muitos outros métodos desse tipo podem
> simplificar enormes expressões `match` aninhadas quando você estiver lidando
> com erros.

<!-- Old headings. Do not remove or links may break. -->

<a id="shortcuts-for-panic-on-error-unwrap-and-expect"></a>

#### Atalhos para entrar em pânico em caso de erro

Usar `match` funciona bem, mas pode ser um pouco verboso e nem sempre comunica
bem a intenção. O tipo `Result<T, E>` tem muitos métodos auxiliares definidos
para realizar diversas tarefas mais específicas. O método `unwrap` é um atalho
implementado exatamente como a expressão `match` que escrevemos na Listagem 9-4.
Se o valor de `Result` for a variante `Ok`, `unwrap` retornará o valor contido
no `Ok`. Se o `Result` for a variante `Err`, `unwrap` chamará a macro `panic!`
por nós. Veja um exemplo de `unwrap` em ação:

<Listing file-name="src/main.rs">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-04-unwrap/src/main.rs}}
```

</Listing>

Se executarmos esse código sem um arquivo _hello.txt_, veremos uma mensagem de
erro da chamada a `panic!` que o método `unwrap` faz:

<!-- manual-regeneration
cd listings/ch09-error-handling/no-listing-04-unwrap
cargo run
copy and paste relevant text
-->

```text
thread 'main' panicked at src/main.rs:4:49:
called `Result::unwrap()` on an `Err` value: Os { code: 2, kind: NotFound, message: "No such file or directory" }
```

De modo semelhante, o método `expect` nos permite também escolher a mensagem de
erro de `panic!`. Usar `expect` em vez de `unwrap` e fornecer boas mensagens de
erro pode comunicar sua intenção e facilitar a localização da origem de um
pânico. A sintaxe de `expect` é a seguinte:

<Listing file-name="src/main.rs">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-05-expect/src/main.rs}}
```

</Listing>

Usamos `expect` da mesma forma que `unwrap`, para retornar o identificador do
arquivo ou chamar a macro `panic!`. A mensagem de erro usada por `expect` na
chamada a `panic!` será o parâmetro que passarmos a `expect`, em vez da mensagem
padrão de `panic!` que `unwrap` usa. Veja como fica:

<!-- manual-regeneration
cd listings/ch09-error-handling/no-listing-05-expect
cargo run
copy and paste relevant text
-->

```text
thread 'main' panicked at src/main.rs:5:10:
hello.txt should be included in this project: Os { code: 2, kind: NotFound, message: "No such file or directory" }
```

Em código com qualidade de produção, a maioria dos Rustaceans prefere `expect` a
`unwrap` e fornece mais contexto sobre por que se espera que a operação sempre
tenha sucesso. Dessa forma, se algum dia suas suposições se mostrarem
incorretas, você terá mais informações para usar na depuração.

### Propagação de erros

Quando a implementação de uma função chama algo que pode falhar, em vez de
tratar o erro na própria função, você pode retornar o erro ao código que a
chamou para que ele decida o que fazer. Isso é conhecido como _propagar_ o erro
e dá mais controle ao código que fez a chamada, que pode dispor de mais
informações ou de mais lógica para determinar como tratar o erro do que você tem
à disposição no contexto do seu código.

Por exemplo, a Listagem 9-6 mostra uma função que lê um nome de usuário de um
arquivo. Se o arquivo não existir ou não puder ser lido, essa função retornará
esses erros ao código que a chamou.

<Listing number="9-6" file-name="src/main.rs" caption="Uma função que retorna erros ao código que a chamou usando `match`">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-06/src/main.rs:here}}
```

</Listing>

É possível escrever essa função de forma muito mais curta, mas vamos começar
fazendo boa parte do trabalho manualmente para explorar o tratamento de erros.
No fim, mostraremos a forma mais curta. Vamos examinar primeiro o tipo de
retorno da função, `Result<String, io::Error>`. Isso significa que a função
retorna um valor do tipo `Result<T, E>`, em que o parâmetro genérico `T` foi
preenchido com o tipo concreto `String` e o tipo genérico `E` foi preenchido com
o tipo concreto `io::Error`.

Se essa função for bem-sucedida sem nenhum problema, o código que a chamar
receberá um valor `Ok` que contém uma `String`, o `username` que a função leu do
arquivo. Se a função encontrar algum problema, o código que a chamou receberá um
valor `Err` que contém uma instância de `io::Error` com mais informações sobre
os problemas encontrados. Escolhemos `io::Error` como tipo de retorno dessa
função porque esse é justamente o tipo do valor de erro retornado pelas duas
operações que chamamos no corpo da função e que podem falhar, a função
`File::open` e o método `read_to_string`.

O corpo da função começa com uma chamada à função `File::open`. Em seguida,
tratamos o valor de `Result` com um `match` semelhante ao `match` da Listagem
9-4. Se `File::open` tiver sucesso, o identificador de arquivo na variável de
padrão `file` se tornará o valor da variável mutável `username_file`, e a função
continuará. No caso de `Err`, em vez de chamar `panic!`, usamos a palavra-chave
`return` para sair antecipadamente da função por completo e devolver ao código
que a chamou o valor de erro de `File::open`, agora na variável de padrão `e`,
como valor de erro dessa função.

Assim, se tivermos um identificador de arquivo em `username_file`, a função
criará uma nova `String` na variável `username` e chamará o método
`read_to_string` no identificador de arquivo em `username_file` para ler o
conteúdo do arquivo em `username`. O método `read_to_string` também retorna um
`Result` porque pode falhar, mesmo que `File::open` tenha tido sucesso. Por
isso, precisamos de outro `match` para tratar esse `Result`. Se `read_to_string`
tiver sucesso, nossa função terá sido bem-sucedida e retornaremos o nome de
usuário lido do arquivo, que agora está em `username`, dentro de um `Ok`. Se
`read_to_string` falhar, retornaremos o valor de erro da mesma maneira que
retornamos o valor de erro no `match` que tratou o valor de retorno de
`File::open`. No entanto, não precisamos escrever `return` explicitamente,
porque essa é a última expressão da função.

O código que chama esse código terá então que lidar com o recebimento de um
valor `Ok` que contém um nome de usuário ou de um valor `Err` que contém um
`io::Error`. Cabe ao código que faz a chamada decidir o que fazer com esses
valores. Se ele receber um valor `Err`, poderá, por exemplo, chamar `panic!` e
encerrar abruptamente o programa, usar um nome de usuário padrão ou buscar o
nome de usuário em algum lugar que não seja um arquivo. Não temos informações
suficientes sobre o que o código que faz a chamada está de fato tentando fazer,
por isso propagamos todas as informações de sucesso ou erro para que ele as
trate de maneira adequada.

Esse padrão de propagação de erros é tão comum em Rust que a linguagem oferece o
operador de ponto de interrogação `?` para facilitar essa tarefa.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-shortcut-for-propagating-errors-the--operator"></a>

#### O atalho do operador `?`

A Listagem 9-7 mostra uma implementação de `read_username_from_file` com a mesma
funcionalidade da Listagem 9-6, mas que usa o operador `?`.

<Listing number="9-7" file-name="src/main.rs" caption="Uma função que retorna erros ao código que a chamou usando o operador `?`">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-07/src/main.rs:here}}
```

</Listing>

O `?` colocado após um valor de `Result` é definido para funcionar quase da
mesma maneira que as expressões `match` que definimos para tratar os valores de
`Result` na Listagem 9-6. Se o valor do `Result` for um `Ok`, essa expressão
retornará o valor dentro do `Ok` e o programa continuará. Se o valor for um
`Err`, a função inteira retornará o `Err` como se tivéssemos usado a
palavra-chave `return`, de modo que o valor de erro seja propagado para o código
que fez a chamada.

Há uma diferença entre o que faz a expressão `match` da Listagem 9-6 e o que faz
o operador `?`. Os valores de erro aos quais se aplica o operador `?` passam
pela função `from`, definida na trait `From` da biblioteca padrão, que é usada
para converter valores de um tipo em outro. Quando o operador `?` chama a função
`from`, o tipo de erro recebido é convertido no tipo de erro definido no tipo de
retorno da função atual. Isso é útil quando uma função retorna um único tipo de
erro para representar todas as formas pelas quais pode falhar, ainda que partes
dela possam falhar por muitos motivos diferentes.

Por exemplo, poderíamos alterar a função `read_username_from_file` da Listagem
9-7 para retornar um tipo de erro personalizado chamado `OurError` definido por
nós. Se também definirmos `impl From<io::Error> for OurError` para construir uma
instância de `OurError` a partir de um `io::Error`, então as chamadas ao
operador `?` no corpo de `read_username_from_file` chamarão `from` e converterão
os tipos de erro sem que seja preciso acrescentar mais código à função.

No contexto da Listagem 9-7, o `?` no fim da chamada a `File::open` retornará o
valor dentro de um `Ok` para a variável `username_file`. Se ocorrer um erro, o
operador `?` sairá antecipadamente da função inteira e fornecerá qualquer valor
`Err` ao código que fez a chamada. O mesmo se aplica ao `?` no fim da chamada a
`read_to_string`.

O operador `?` elimina muito código repetitivo e simplifica a implementação
dessa função. Poderíamos até encurtar ainda mais esse código encadeando chamadas
de método logo após o `?`, como mostra a Listagem 9-8.

<Listing number="9-8" file-name="src/main.rs" caption="Encadeamento de chamadas de método após o operador `?`">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-08/src/main.rs:here}}
```

</Listing>

Movemos a criação da nova `String` em `username` para o início da função. Essa
parte não mudou. Em vez de criar uma variável `username_file`, encadeamos a
chamada a `read_to_string` diretamente ao resultado de
`File::open("hello.txt")?`. Ainda temos um `?` no fim da chamada a
`read_to_string` e ainda retornamos um valor `Ok` que contém `username` quando
tanto `File::open` quanto `read_to_string` têm sucesso em vez de retornar erros.
Mais uma vez, a funcionalidade é a mesma das Listagens 9-6 e 9-7. Essa é apenas
uma forma diferente e mais ergonômica de escrevê-la.

A Listagem 9-9 mostra como encurtar ainda mais esse código usando
`fs::read_to_string`.

<Listing number="9-9" file-name="src/main.rs" caption="Uso de `fs::read_to_string` em vez de abrir e depois ler o arquivo">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-09/src/main.rs:here}}
```

</Listing>

Ler um arquivo para uma string é uma operação bastante comum, por isso a
biblioteca padrão oferece a prática função `fs::read_to_string`, que abre o
arquivo, cria uma nova `String`, lê o conteúdo do arquivo, coloca o conteúdo
nessa `String` e a retorna. É claro que usar `fs::read_to_string` não nos dá a
oportunidade de explicar todo o tratamento de erros, por isso fizemos primeiro
da maneira mais longa.

<!-- Old headings. Do not remove or links may break. -->

<a id="where-the--operator-can-be-used"></a>

#### Onde usar o operador `?`

O operador `?` só pode ser usado em funções cujo tipo de retorno seja compatível
com o valor ao qual se aplica o `?`. Isso ocorre porque o operador `?` é
definido para fazer a função retornar um valor antecipadamente, da mesma maneira
que a expressão `match` que definimos na Listagem 9-6. Na Listagem 9-6, o
`match` usava um valor de `Result`, e o braço de retorno antecipado retornava um
valor `Err(e)`. O tipo de retorno da função deve ser um `Result` para ser
compatível com esse `return`.

Na Listagem 9-10, vamos examinar o erro que receberemos se usarmos o operador
`?` em uma função `main` com um tipo de retorno incompatível com o tipo do valor
ao qual aplicamos `?`.

<Listing number="9-10" file-name="src/main.rs" caption="A tentativa de usar `?` na função `main` que retorna `()` não compilará.">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-10/src/main.rs}}
```

</Listing>

Esse código abre um arquivo, operação que pode falhar. O operador `?` vem após o
valor de `Result` retornado por `File::open`, mas essa função `main` tem como
tipo de retorno `()`, e não `Result`. Quando compilamos esse código, recebemos a
seguinte mensagem de erro:

```console
{{#include ../listings/ch09-error-handling/listing-09-10/output.txt}}
```

Esse erro indica que só podemos usar o operador `?` em uma função que retorne
`Result`, `Option` ou outro tipo que implemente `FromResidual`.

Para corrigir o erro, você tem duas opções. Uma delas é alterar o tipo de
retorno da função para que seja compatível com o valor ao qual você está
aplicando o operador `?`, desde que não haja restrições que impeçam essa
alteração. A outra opção é usar um `match` ou um dos métodos de `Result<T, E>`
para tratar o `Result<T, E>` da maneira apropriada.

A mensagem de erro também mencionou que `?` pode ser usado com valores de
`Option<T>`. Assim como acontece ao usar `?` em `Result`, você só pode usar `?`
em `Option` em uma função que retorne um `Option`. O comportamento do operador
`?` quando aplicado a um `Option<T>` é semelhante ao seu comportamento quando
aplicado a um `Result<T, E>`. Se o valor for `None`, a função retornará `None`
antecipadamente nesse ponto. Se o valor for `Some`, o valor dentro do `Some`
será o valor resultante da expressão, e a função continuará. A Listagem 9-11
traz um exemplo de uma função que encontra o último caractere da primeira linha
do texto fornecido.

<Listing number="9-11" caption="Uso do operador `?` em um valor de `Option<T>`">

```rust
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-11/src/main.rs:here}}
```

</Listing>

Essa função retorna `Option<char>` porque é possível que haja um caractere ali,
mas também é possível que não haja. Esse código recebe o argumento `text`, um
slice de string, e chama nele o método `lines`, que retorna um iterador sobre as
linhas da string. Como essa função quer examinar a primeira linha, chama `next`
no iterador para obter o primeiro valor dele. Se `text` for a string vazia, essa
chamada a `next` retornará `None`, caso em que usamos `?` para interromper a
execução e retornar `None` de `last_char_of_first_line`. Se `text` não for a
string vazia, `next` retornará um valor `Some` que contém um slice de string da
primeira linha de `text`.

O `?` extrai o slice de string, e podemos chamar `chars` nesse slice de string
para obter um iterador sobre seus caracteres. Estamos interessados no último
caractere dessa primeira linha, por isso chamamos `last` para retornar o último
item do iterador. Esse é um `Option` porque é possível que a primeira linha seja
a string vazia, por exemplo, se `text` começar com uma linha em branco, mas
tiver caracteres em outras linhas, como em `"\nhi"`. No entanto, se houver um
último caractere na primeira linha, ele será retornado na variante `Some`. O
operador `?` no meio nos dá uma maneira concisa de expressar essa lógica,
permitindo implementar a função em uma linha. Se não pudéssemos usar o operador
`?` em `Option`, teríamos que implementar essa lógica usando mais chamadas de
método ou uma expressão `match`.

Observe que você pode usar o operador `?` em um `Result` em uma função que
retorna `Result` e pode usar o operador `?` em um `Option` em uma função que
retorna `Option`, mas não pode misturar os dois casos. O operador `?` não
converterá automaticamente um `Result` em um `Option` ou vice-versa. Nesses
casos, você pode usar métodos como o método `ok` de `Result` ou o método `ok_or`
de `Option` para fazer a conversão explicitamente.

Até agora, todas as funções `main` que usamos retornam `()`. A função `main` é
especial porque é o ponto de entrada e de saída de um programa executável, e há
restrições quanto ao tipo de retorno que ela pode ter para que o programa se
comporte como esperado.

Felizmente, `main` também pode retornar um `Result<(), E>`. A Listagem 9-12
contém o código da Listagem 9-10, mas alteramos o tipo de retorno de `main` para
`Result<(), Box<dyn Error>>` e adicionamos um valor de retorno `Ok(())` ao
final. Agora esse código compilará.

<Listing number="9-12" file-name="src/main.rs" caption="Alterar `main` para retornar `Result<(), E>` permite usar o operador `?` em valores de `Result`.">

```rust,ignore
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-12/src/main.rs}}
```

</Listing>

O tipo `Box<dyn Error>` é um objeto de trait, do qual falaremos em [“Uso de
objetos de trait para abstrair o comportamento
compartilhado”][trait-objects]<!-- ignore --> no Capítulo 18. Por enquanto, você
pode interpretar `Box<dyn Error>` como “qualquer tipo de erro”. É permitido usar
`?` em um valor de `Result` em uma função `main` com o tipo de erro
`Box<dyn Error>` porque isso permite retornar antecipadamente qualquer valor
`Err`. Embora o corpo dessa função `main` só retorne erros do tipo
`std::io::Error`, ao especificarmos `Box<dyn Error>`, essa assinatura continuará
correta mesmo que se acrescente ao corpo de `main` mais código que retorne
outros erros.

Quando uma função `main` retorna um `Result<(), E>`, o executável termina com o
valor `0` se `main` retornar `Ok(())` e com um valor diferente de zero se `main`
retornar um valor `Err`. Executáveis escritos em C retornam inteiros ao
terminar. Programas que terminam com sucesso retornam o inteiro `0`, e programas
que terminam com erro retornam algum inteiro diferente de `0`. Rust também
retorna inteiros dos executáveis para manter a compatibilidade com essa
convenção.

A função `main` pode retornar qualquer tipo que implemente [a trait
`std::process::Termination`][termination]<!-- ignore -->, que contém uma função
`report` que retorna um `ExitCode`. Consulte a documentação da biblioteca padrão
para saber mais sobre como implementar a trait `Termination` para seus próprios
tipos.

Agora que discutimos os detalhes de chamar `panic!` ou retornar `Result`, vamos
voltar à questão de como decidir qual é a opção adequada em cada caso.

[handle_failure]: ch02-00-guessing-game-tutorial.html#handling-potential-failure-with-result
[trait-objects]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[termination]: ../std/process/trait.Termination.html
