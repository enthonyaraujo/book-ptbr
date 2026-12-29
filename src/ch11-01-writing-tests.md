## How to Write Tests

_Testes_ são funções Rust que verificam se o código que não faz parte dos testes
está funcionando da maneira esperada. O corpo de uma função de teste normalmente
realiza estas três ações:

- Preparar os dados ou o estado necessários.
- Executar o código que você quer testar.
- Verificar por meio de asserções se os resultados são os esperados.

Vamos examinar os recursos que o Rust oferece especificamente para escrever
testes que realizam essas ações, entre eles o atributo `test`, algumas macros e
o atributo `should_panic`.

<!-- Old headings. Do not remove or links may break. -->

<a id="the-anatomy-of-a-test-function"></a>

### Estruturação de funções de teste

Em sua forma mais simples, um teste em Rust é uma função anotada com o atributo
`test`. Atributos são metadados sobre trechos de código Rust. Um exemplo é o
atributo `derive` que usamos com structs no Capítulo 5. Para transformar uma
função em uma função de teste, adicione `#[test]` na linha anterior a `fn`.
Quando você executa seus testes com o comando `cargo test`, o Rust compila um
binário executor de testes que executa as funções anotadas e informa se cada
função de teste passou ou falhou.

Sempre que criamos um novo projeto de biblioteca com o Cargo, ele gera
automaticamente para nós um módulo de testes com uma função de teste. Esse
módulo fornece um modelo para escrever seus testes, de modo que você não precise
consultar a estrutura e a sintaxe exatas toda vez que começar um novo projeto.
Você pode adicionar quantas funções de teste e quantos módulos de testes quiser!

Vamos explorar alguns aspectos do funcionamento dos testes fazendo experiências
com o teste do modelo antes de testar qualquer código de fato. Depois,
escreveremos alguns testes de situações reais que chamam um código que
escrevemos e usam asserções para verificar se o comportamento dele está correto.

Vamos criar um novo projeto de biblioteca chamado `adder` que somará dois
números:

```console
$ cargo new adder --lib
     Created library `adder` project
$ cd adder
```

O conteúdo do arquivo _src/lib.rs_ da sua biblioteca `adder` deve se parecer com
a Listagem 11-1.

<Listing number="11-1" file-name="src/lib.rs" caption="O código gerado automaticamente por `cargo new`">

<!-- manual-regeneration
cd listings/ch11-writing-automated-tests
rm -rf listing-11-01
cargo new listing-11-01 --lib --name adder
cd listing-11-01
echo "$ cargo test" > output.txt
RUSTFLAGS="-A unused_variables -A dead_code" RUST_TEST_THREADS=1 cargo test >> output.txt 2>&1
git diff output.txt # commit any relevant changes; discard irrelevant ones
cd ../../..
-->

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-01/src/lib.rs}}
```

</Listing>

O arquivo começa com uma função de exemplo `add` para termos algo para testar.

Por enquanto, vamos nos concentrar apenas na função `it_works`. Observe a
anotação `#[test]`. Esse atributo indica que se trata de uma função de teste, de
modo que o executor de testes sabe que deve tratar essa função como um teste.
Também podemos ter no módulo `tests` funções que não são testes e que ajudam a
preparar cenários comuns ou realizar operações comuns, por isso sempre
precisamos indicar quais funções são testes.

O corpo da função de exemplo usa a macro `assert_eq!` para afirmar que `result`,
que contém o resultado da chamada a `add` com 2 e 2, é igual a 4. Essa asserção
serve de exemplo do formato de um teste típico. Vamos executá-lo para ver que
esse teste passa.

O comando `cargo test` executa todos os testes do nosso projeto, como mostra a
Listagem 11-2.

<Listing number="11-2" caption="A saída da execução do teste gerado automaticamente">

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-01/output.txt}}
```

</Listing>

O Cargo compilou e executou o teste. Vemos a linha `running 1 test`. A linha
seguinte mostra o nome da função de teste gerada, chamada `tests::it_works`, e
que o resultado da execução desse teste é `ok`. O resumo geral `test
result: ok.` significa que todos os testes passaram, e o trecho em que se lê `1
passed; 0 failed` mostra o total de testes que passaram ou falharam.

É possível marcar um teste como ignorado para que ele não seja executado em
determinada ocasião. Veremos isso na seção [“Como ignorar testes a menos que
sejam solicitados explicitamente”][ignoring]<!-- ignore --> mais adiante neste
capítulo. Como não fizemos isso aqui, o resumo mostra `0 ignored`. Também
podemos passar um argumento ao comando `cargo test` para executar apenas os
testes cujo nome corresponda a uma string. Isso é chamado de _filtragem_ e será
abordado na seção [“Execução de um subconjunto de testes por
nome”][subset]<!-- ignore -->. Aqui, não filtramos os testes a executar, por
isso o fim do resumo mostra `0 filtered out`.

A estatística `0 measured` se refere aos testes de benchmark, que medem o
desempenho. No momento em que escrevemos, os testes de benchmark só estão
disponíveis no Rust nightly. Consulte [a documentação sobre testes de
benchmark][bench] para saber mais.

A próxima parte da saída dos testes, que começa em `Doc-tests adder`, é
destinada aos resultados de eventuais testes de documentação. Ainda não temos
testes de documentação, mas o Rust pode compilar quaisquer exemplos de código
que apareçam na documentação da nossa API. Esse recurso ajuda a manter a
documentação e o código em sincronia! Discutiremos como escrever testes de
documentação na seção [“Comentários de documentação como
testes”][doc-comments]<!-- ignore --> do Capítulo 14. Por enquanto, vamos
ignorar a saída de `Doc-tests`.

Vamos começar a personalizar o teste de acordo com nossas necessidades.
Primeiro, mude o nome da função `it_works` para outro nome, como `exploration`,
assim:

<span class="filename">Nome do arquivo: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-01-changing-test-name/src/lib.rs}}
```

Em seguida, execute `cargo test` novamente. Agora a saída mostra `exploration`
em vez de `it_works`:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-01-changing-test-name/output.txt}}
```

Agora vamos adicionar outro teste, mas desta vez criaremos um teste que falha!
Os testes falham quando algo na função de teste entra em pânico. Cada teste é
executado em uma nova thread e, quando a thread principal percebe que uma thread
de teste morreu, o teste é marcado como falho. No Capítulo 9, falamos que a
maneira mais simples de provocar um pânico é chamar a macro `panic!`. Insira o
novo teste como uma função chamada `another`, de modo que seu arquivo
_src/lib.rs_ fique como na Listagem 11-3.

<Listing number="11-3" file-name="src/lib.rs" caption="Adição de um segundo teste que falhará porque chamamos a macro `panic!`">

```rust,panics,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-03/src/lib.rs}}
```

</Listing>

Execute os testes novamente usando `cargo test`. A saída deve se parecer com a
Listagem 11-4, que mostra que nosso teste `exploration` passou e que `another`
falhou.

<Listing number="11-4" caption="Resultados dos testes quando um teste passa e outro falha">

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-03/output.txt}}
```

</Listing>

<!-- manual-regeneration
rg panicked listings/ch11-writing-automated-tests/listing-11-03/output.txt
check the line number of the panic matches the line number in the following paragraph
 -->

Em vez de `ok`, a linha `test tests::another` mostra `FAILED`. Duas novas seções
aparecem entre os resultados individuais e o resumo. A primeira exibe o motivo
detalhado da falha de cada teste. Nesse caso, recebemos a informação de que
`tests::another` falhou porque entrou em pânico com a mensagem `Make
this test fail` na linha 17 do arquivo _src/lib.rs_. A seção seguinte lista
apenas os nomes de todos os testes que falharam, o que é útil quando há muitos
testes e muita saída detalhada dos testes que falharam. Podemos usar o nome de
um teste que falhou para executar apenas esse teste e depurá-lo com mais
facilidade. Falaremos mais sobre as maneiras de executar testes na seção
[“Controle da execução dos
testes”][controlling-how-tests-are-run]<!-- ignore -->.

A linha de resumo aparece no fim. O resultado geral dos nossos testes é
`FAILED`. Tivemos um teste que passou e outro que falhou.

Agora que você viu como são os resultados dos testes em diferentes cenários,
vamos examinar algumas macros além de `panic!` que são úteis nos testes.

<!-- Old headings. Do not remove or links may break. -->

<a id="checking-results-with-the-assert-macro"></a>

### Verificação de resultados com `assert!`

A macro `assert!`, fornecida pela biblioteca padrão, é útil quando você quer
garantir que alguma condição em um teste seja avaliada como `true`. Passamos à
macro `assert!` um argumento que resulta em um booleano. Se o valor for `true`,
nada acontece e o teste passa. Se o valor for `false`, a macro `assert!` chama
`panic!` para fazer o teste falhar. Usar a macro `assert!` nos ajuda a verificar
se nosso código está funcionando da maneira que pretendemos.

No Capítulo 5, na Listagem 5-15, usamos uma struct `Rectangle` e um método
`can_hold`, que reproduzimos aqui na Listagem 11-5. Vamos colocar esse código no
arquivo _src/lib.rs_ e depois escrever alguns testes para ele usando a macro
`assert!`.

<Listing number="11-5" file-name="src/lib.rs" caption="A struct `Rectangle` e seu método `can_hold` do Capítulo 5">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-05/src/lib.rs}}
```

</Listing>

O método `can_hold` retorna um booleano, o que significa que é um caso de uso
perfeito para a macro `assert!`. Na Listagem 11-6, escrevemos um teste que
exercita o método `can_hold` criando uma instância de `Rectangle` com largura 8
e altura 7 e afirmando que ela pode conter outra instância de `Rectangle` com
largura 5 e altura 1.

<Listing number="11-6" file-name="src/lib.rs" caption="Um teste de `can_hold` que verifica se um retângulo maior pode de fato conter um retângulo menor">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-06/src/lib.rs:here}}
```

</Listing>

Observe a linha `use super::*;` dentro do módulo `tests`. O módulo `tests` é um
módulo comum que segue as regras habituais de visibilidade que vimos no Capítulo
7, na seção [“Caminhos para fazer referência a um item na árvore de
módulos”][paths-for-referring-to-an-item-in-the-module-tree]<!-- ignore -->.
Como o módulo `tests` é um módulo interno, precisamos trazer o código em teste,
que está no módulo externo, para o escopo do módulo interno. Usamos um glob
aqui, de modo que tudo o que definimos no módulo externo fica disponível para
esse módulo `tests`.

Demos ao teste o nome `larger_can_hold_smaller` e criamos as duas instâncias de
`Rectangle` de que precisamos. Em seguida, chamamos a macro `assert!` e passamos
a ela o resultado de chamar `larger.can_hold(&smaller)`. Essa expressão deve
retornar `true`, portanto nosso teste deve passar. Vamos descobrir!

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-06/output.txt}}
```

Passou mesmo! Vamos adicionar outro teste, desta vez afirmando que um retângulo
menor não pode conter um retângulo maior:

<span class="filename">Nome do arquivo: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-02-adding-another-rectangle-test/src/lib.rs:here}}
```

Como o resultado correto da função `can_hold` nesse caso é `false`, precisamos
negar esse resultado antes de passá-lo à macro `assert!`. Assim, nosso teste
passará se `can_hold` retornar `false`:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-02-adding-another-rectangle-test/output.txt}}
```

Dois testes que passam! Agora vamos ver o que acontece com os resultados dos
testes quando introduzimos um bug no nosso código. Vamos alterar a implementação
do método `can_hold` substituindo o sinal de maior que (`>`) por um sinal de
menor que (`<`) na comparação das larguras:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-03-introducing-a-bug/src/lib.rs:here}}
```

A execução dos testes agora produz o seguinte:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-03-introducing-a-bug/output.txt}}
```

Nossos testes detectaram o bug! Como `larger.width` é `8` e `smaller.width` é
`5`, a comparação das larguras em `can_hold` agora retorna `false`, pois 8 não é
menor que 5.

<!-- Old headings. Do not remove or links may break. -->

<a id="testing-equality-with-the-assert_eq-and-assert_ne-macros"></a>

### Teste de igualdade com `assert_eq!` e `assert_ne!`

Uma maneira comum de verificar uma funcionalidade é testar a igualdade entre o
resultado do código em teste e o valor que você espera que o código retorne.
Você poderia fazer isso usando a macro `assert!` e passando a ela uma expressão
com o operador `==`. No entanto, esse teste é tão comum que a biblioteca padrão
fornece um par de macros, `assert_eq!` e `assert_ne!`, para realizá-lo de
maneira mais conveniente. Essas macros comparam dois argumentos para verificar
se são iguais ou diferentes, respectivamente. Elas também imprimem os dois
valores se a asserção falhar, o que facilita ver _por que_ o teste falhou. Já a
macro `assert!` indica apenas que obteve um valor `false` para a expressão `==`,
sem imprimir os valores que levaram ao resultado `false`.

Na Listagem 11-7, escrevemos uma função chamada `add_two` que soma `2` ao seu
parâmetro e depois testamos essa função usando a macro `assert_eq!`.

<Listing number="11-7" file-name="src/lib.rs" caption="Teste da função `add_two` com a macro `assert_eq!`">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-07/src/lib.rs}}
```

</Listing>

Vamos verificar se o teste passa!

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-07/output.txt}}
```

Criamos uma variável chamada `result` que contém o resultado da chamada a
`add_two(2)`. Em seguida, passamos `result` e `4` como argumentos à macro
`assert_eq!`. A linha de saída desse teste é `test tests::it_adds_two
... ok`, e o texto `ok` indica que nosso teste passou!

Vamos introduzir um bug no código para ver como fica a saída de `assert_eq!`
quando a asserção falha. Altere a implementação da função `add_two` para que
passe a somar `3`:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-04-bug-in-add-two/src/lib.rs:here}}
```

Execute os testes novamente:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-04-bug-in-add-two/output.txt}}
```

Nosso teste detectou o bug! O teste `tests::it_adds_two` falhou, e a mensagem
nos informa que a asserção que falhou foi `left == right` e quais são os valores
de `left` e `right`. Essa mensagem nos ajuda a começar a depuração. O argumento
`left`, em que tínhamos o resultado da chamada a `add_two(2)`, era `5`, mas o
argumento `right` era `4`. Você pode imaginar como isso seria especialmente útil
quando tivéssemos muitos testes em execução.

Observe que, em algumas linguagens e frameworks de teste, os parâmetros das
funções de asserção de igualdade são chamados de `expected` e `actual`, e a
ordem em que especificamos os argumentos importa. No entanto, em Rust, eles são
chamados de `left` e `right`, e a ordem em que especificamos o valor que
esperamos e o valor que o código produz não importa. Poderíamos escrever a
asserção desse teste como `assert_eq!(4, result)`, o que resultaria na mesma
mensagem de falha que exibe `` assertion `left == right` failed ``.

A macro `assert_ne!` passará se os dois valores que fornecermos a ela forem
diferentes e falhará se forem iguais. Essa macro é mais útil nos casos em que
não temos certeza de qual _será_ um valor, mas sabemos o que esse valor
definitivamente _não deveria_ ser. Por exemplo, se estivermos testando uma
função que garantidamente altera sua entrada de alguma forma, mas a maneira como
a entrada é alterada depender do dia da semana em que executamos os testes,
talvez a melhor asserção seja a de que a saída da função é diferente da entrada.

Internamente, as macros `assert_eq!` e `assert_ne!` usam os operadores `==` e
`!=`, respectivamente. Quando as asserções falham, essas macros imprimem seus
argumentos usando a formatação de depuração, o que significa que os valores
comparados devem implementar as traits `PartialEq` e `Debug`. Todos os tipos
primitivos e a maioria dos tipos da biblioteca padrão implementam essas traits.
Para as structs e os enums que você mesmo definir, precisará implementar
`PartialEq` para fazer asserções de igualdade com esses tipos. Também precisará
implementar `Debug` para imprimir os valores quando a asserção falhar. Como
ambas as traits são deriváveis, conforme mencionamos na Listagem 5-12 do
Capítulo 5, isso costuma ser tão simples quanto adicionar a anotação
`#[derive(PartialEq, Debug)]` à definição da struct ou do enum. Consulte o
Apêndice C, [“Traits deriváveis”][derivable-traits]<!-- ignore -->, para obter
mais detalhes sobre essas e outras traits deriváveis.

### Adição de mensagens de falha personalizadas

Você também pode adicionar uma mensagem personalizada a ser impressa junto com a
mensagem de falha, passando argumentos opcionais às macros `assert!`,
`assert_eq!` e `assert_ne!`. Quaisquer argumentos especificados depois dos
argumentos obrigatórios são repassados à macro `format!` (discutida em
[“Concatenação com `+` ou `format!`”][concatenating]<!--
ignore --> no Capítulo 8), portanto você pode passar uma string de formatação
que contenha marcadores de posição `{}` e valores para ocupar essas posições.
Mensagens personalizadas são úteis para documentar o significado de uma
asserção. Quando um teste falhar, você terá uma ideia melhor de qual é o
problema no código.

Por exemplo, digamos que tenhamos uma função que cumprimenta as pessoas pelo
nome e queiramos testar se o nome que passamos à função aparece na saída:

<span class="filename">Nome do arquivo: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-05-greeter/src/lib.rs}}
```

Ainda não chegamos a um acordo sobre os requisitos desse programa e temos quase
certeza de que o texto `Hello` no início da saudação mudará. Decidimos que não
queremos ter que atualizar o teste quando os requisitos mudarem, por isso, em
vez de verificar a igualdade exata com o valor retornado pela função `greeting`,
vamos apenas afirmar que a saída contém o texto do parâmetro de entrada.

Agora vamos introduzir um bug nesse código alterando `greeting` para excluir
`name` e ver como é a mensagem padrão de falha do teste:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-06-greeter-with-bug/src/lib.rs:here}}
```

A execução desse teste produz o seguinte:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-06-greeter-with-bug/output.txt}}
```

Esse resultado indica apenas que a asserção falhou e em que linha ela está. Uma
mensagem de falha mais útil imprimiria o valor da função `greeting`. Vamos
adicionar uma mensagem de falha personalizada composta por uma string de
formatação com um marcador de posição preenchido com o valor que de fato
obtivemos da função `greeting`:

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-07-custom-failure-message/src/lib.rs:here}}
```

Agora, quando executarmos o teste, receberemos uma mensagem de erro mais
informativa:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-07-custom-failure-message/output.txt}}
```

Podemos ver na saída do teste o valor que de fato obtivemos, o que nos ajudaria
a depurar o que aconteceu em vez do que esperávamos que acontecesse.

### Verificação de pânicos com `should_panic`

Além de verificar valores de retorno, é importante verificar se nosso código
trata condições de erro como esperamos. Por exemplo, considere o tipo `Guess`
que criamos no Capítulo 9, na Listagem 9-13. Outros trechos de código que usam
`Guess` dependem da garantia de que as instâncias de `Guess` conterão apenas
valores entre 1 e 100. Podemos escrever um teste que garanta que tentar criar
uma instância de `Guess` com um valor fora desse intervalo provoque um pânico.

Fazemos isso adicionando o atributo `should_panic` à função de teste. O teste
passa se o código dentro da função entrar em pânico e falha se o código dentro
da função não entrar em pânico.

A Listagem 11-8 mostra um teste que verifica se as condições de erro de
`Guess::new` ocorrem quando esperamos que ocorram.

<Listing number="11-8" file-name="src/lib.rs" caption="Teste para verificar se uma condição provocará um `panic!`">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-08/src/lib.rs}}
```

</Listing>

Colocamos o atributo `#[should_panic]` depois do atributo `#[test]` e antes da
função de teste à qual ele se aplica. Vamos ver o resultado quando esse teste
passa:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-08/output.txt}}
```

Parece bom! Agora vamos introduzir um bug no código removendo a condição que faz
a função `new` entrar em pânico se o valor for maior que 100:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-08-guess-with-bug/src/lib.rs:here}}
```

Quando executarmos o teste da Listagem 11-8, ele falhará:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-08-guess-with-bug/output.txt}}
```

Não recebemos uma mensagem muito útil nesse caso, mas, quando examinamos a
função de teste, vemos que ela está anotada com `#[should_panic]`. A falha que
obtivemos significa que o código na função de teste não provocou um pânico.

Testes que usam `should_panic` podem ser imprecisos. Um teste com `should_panic`
passaria mesmo que entrasse em pânico por um motivo diferente do que
esperávamos. Para tornar os testes com `should_panic` mais precisos, podemos
adicionar um parâmetro opcional `expected` ao atributo `should_panic`. A
infraestrutura de testes verificará se a mensagem de falha contém o texto
fornecido. Por exemplo, considere o código modificado de `Guess` na Listagem
11-9, em que a função `new` entra em pânico com mensagens diferentes dependendo
de o valor ser pequeno ou grande demais.

<Listing number="11-9" file-name="src/lib.rs" caption="Teste para verificar se ocorre um `panic!` com uma mensagem de pânico que contém uma substring específica">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-09/src/lib.rs:here}}
```

</Listing>

Esse teste passará porque o valor que colocamos no atributo `should_panic`, no
parâmetro `expected`, é uma substring da mensagem com a qual a função
`Guess::new` entra em pânico. Poderíamos ter especificado a mensagem de pânico
inteira que esperamos, que nesse caso seria
`Guess value must be less than or equal to
100, got 200`. O que você decide especificar depende de quanto da mensagem de
pânico é exclusivo ou dinâmico e da precisão que você quer para o teste. Nesse
caso, uma substring da mensagem de pânico basta para garantir que o código na
função de teste execute o caso `else if value > 100`.

Para ver o que acontece quando um teste com `should_panic` e uma mensagem
`expected` falha, vamos introduzir novamente um bug em nosso código trocando
entre si os corpos dos blocos `if value < 1` e `else if value > 100`:

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-09-guess-with-panic-msg-bug/src/lib.rs:here}}
```

Desta vez, quando executarmos o teste com `should_panic`, ele falhará:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-09-guess-with-panic-msg-bug/output.txt}}
```

A mensagem de falha indica que esse teste de fato entrou em pânico como
esperávamos, mas a mensagem de pânico não incluiu a string esperada
`less than or equal
to 100`. A mensagem de pânico que de fato recebemos nesse caso foi
`Guess value must
be greater than or equal to 1, got 200`. Agora podemos começar a descobrir onde
está o bug!

### Uso de `Result<T, E>` em testes

Até agora, todos os nossos testes entram em pânico quando falham. Também podemos
escrever testes que usam `Result<T, E>`! Veja o teste da Listagem 11-1,
reescrito para usar `Result<T,
E>` e retornar um `Err` em vez de entrar em pânico:

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-10-result-in-tests/src/lib.rs:here}}
```

A função `it_works` agora tem o tipo de retorno `Result<(), String>`. No corpo
da função, em vez de chamar a macro `assert_eq!`, retornamos `Ok(())` quando o
teste passa e um `Err` com uma `String` dentro quando o teste falha.

Escrever testes de modo que retornem um `Result<T, E>` permite usar o operador
de ponto de interrogação no corpo dos testes, o que pode ser uma maneira
conveniente de escrever testes que devem falhar se alguma operação dentro deles
retornar uma variante `Err`.

Você não pode usar a anotação `#[should_panic]` em testes que usam `Result<T,
E>`. Para afirmar que uma operação retorna uma variante `Err`, _não_ use o
operador de ponto de interrogação no valor de `Result<T, E>`. Em vez disso, use
`assert!(value.is_err())`.

Agora que você conhece várias maneiras de escrever testes, vamos examinar o que
acontece quando executamos nossos testes e explorar as diferentes opções que
podemos usar com `cargo
test`.

[concatenating]: ch08-02-strings.html#concatenating-with--or-format
[bench]: ../unstable-book/library-features/test.html
[ignoring]: ch11-02-running-tests.html#ignoring-tests-unless-specifically-requested
[subset]: ch11-02-running-tests.html#running-a-subset-of-tests-by-name
[controlling-how-tests-are-run]: ch11-02-running-tests.html#controlling-how-tests-are-run
[derivable-traits]: appendix-03-derivable-traits.html
[doc-comments]: ch14-02-publishing-to-crates-io.html#documentation-comments-as-tests
[paths-for-referring-to-an-item-in-the-module-tree]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
