<!-- Old headings. Do not remove or links may break. -->
<a id="developing-the-librarys-functionality-with-test-driven-development"></a>

## Adição de funcionalidades com desenvolvimento orientado a testes

Agora que temos a lógica de busca em _src/lib.rs_ separada da função `main`, é
muito mais fácil escrever testes para a funcionalidade central do nosso código.
Podemos chamar funções diretamente com diversos argumentos e verificar os
valores de retorno sem ter que executar nosso binário a partir da linha de
comando.

Nesta seção, vamos adicionar a lógica de busca ao programa `minigrep` usando o
processo de desenvolvimento orientado a testes (TDD) com os seguintes passos:

1. Escreva um teste que falhe e execute-o para garantir que ele falhe pelo
   motivo que você espera.
2. Escreva ou modifique apenas o código necessário para fazer o novo teste
   passar.
3. Refatore o código que você acabou de adicionar ou modificar e certifique-se
   de que os testes continuem passando.
4. Repita a partir do passo 1!

Embora seja apenas uma das muitas formas de escrever software, o TDD pode ajudar
a orientar o design do código. Escrever o teste antes de escrever o código que
faz o teste passar ajuda a manter uma cobertura elevada de testes ao longo do
processo.

Vamos usar o desenvolvimento orientado a testes para implementar a
funcionalidade que realmente realizará a busca da string de consulta no conteúdo
do arquivo e produzirá uma lista de linhas que correspondem à consulta. Vamos
adicionar essa funcionalidade em uma função chamada `search`.

### Escrita de um teste que falha

Em _src/lib.rs_, vamos adicionar um módulo `tests` com uma função de teste, da
mesma forma que fizemos no [Capítulo 11][ch11-anatomy]<!-- ignore -->. A função
de teste especifica o comportamento que a função `search` deve ter: ela receberá
uma consulta e o texto em que a busca será feita, e retornará apenas as linhas
do texto que contêm a consulta. A Listagem 12-15 mostra esse teste.

<Listing number="12-15" file-name="src/lib.rs" caption="Criação de um teste que falha para a função `search` com a funcionalidade que gostaríamos de ter">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-15/src/lib.rs:here}}
```

</Listing>

Esse teste procura a string `"duct"`. O texto em que fazemos a busca tem três
linhas, das quais apenas uma contém `"duct"` (observe que a barra invertida após
as aspas duplas de abertura instrui o Rust a não colocar um caractere de nova
linha no início do conteúdo desse literal de string). Afirmamos que o valor
retornado pela função `search` contém apenas a linha que esperamos.

Se executarmos esse teste agora, ele falhará porque a macro `unimplemented!`
entra em pânico com a mensagem “not implemented”. De acordo com os princípios do
TDD, vamos dar um pequeno passo adicionando apenas o código necessário para
evitar que o teste entre em pânico ao chamar a função, definindo a função
`search` para sempre retornar um vetor vazio, como mostrado na Listagem 12-16.
Depois disso, o teste deverá compilar e falhar porque um vetor vazio não
corresponde a um vetor contendo a linha `"safe,
fast, productive."`.

<Listing number="12-16" file-name="src/lib.rs" caption="Definição apenas da parte da função `search` necessária para que sua chamada não provoque um pânico">

```rust,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-16/src/lib.rs:here}}
```

</Listing>

Agora vamos discutir por que precisamos definir um lifetime explícito `'a` na
assinatura de `search` e usar esse lifetime com o argumento `contents` e o valor
de retorno. Lembre-se de que, como vimos no [Capítulo
10][ch10-lifetimes]<!-- ignore -->, os parâmetros de lifetime especificam o
lifetime de qual argumento está ligado ao lifetime do valor de retorno. Neste
caso, indicamos que o vetor retornado deve conter slices de string que fazem
referência a slices do argumento `contents` (em vez do argumento `query`).

Em outras palavras, dizemos ao Rust que os dados retornados pela função `search`
serão válidos pelo mesmo tempo que os dados passados para a função `search` no
argumento `contents`. Isso é importante! Os dados referenciados _por_ um slice
precisam ser válidos para que a referência seja válida. Se o compilador assumir
que estamos criando slices de string de `query` em vez de `contents`, ele fará
sua verificação de segurança de forma incorreta.

Se esquecermos das anotações de lifetime e tentarmos compilar essa função,
receberemos este erro:

```console
{{#include ../listings/ch12-an-io-project/output-only-02-missing-lifetimes/output.txt}}
```

O Rust não pode saber de qual dos dois parâmetros precisamos para a saída, então
precisamos informar isso explicitamente. Observe que o texto de ajuda sugere
especificar o mesmo parâmetro de lifetime para todos os parâmetros e o tipo de
retorno, o que é incorreto! Como `contents` é o parâmetro que contém todo o
nosso texto e queremos retornar as partes desse texto que correspondem, sabemos
que `contents` é o único parâmetro que deve estar conectado ao valor de retorno
usando a sintaxe de lifetime.

Outras linguagens de programação não exigem que você relacione os argumentos aos
valores de retorno na assinatura, mas essa prática ficará mais fácil com o
tempo. Talvez você queira comparar esse exemplo com os exemplos da seção
[“Validação de referências com
lifetimes”][validating-references-with-lifetimes]<!-- ignore --> do Capítulo 10.

### Escrita de código para passar no teste

Atualmente, nosso teste está falhando porque sempre retornamos um vetor vazio.
Para corrigir isso e implementar `search`, o programa precisa seguir esses
passos:

1. Itere sobre cada linha do conteúdo.
2. Verifique se a linha contém nossa string de consulta.
3. Se contiver, adicione a linha à lista de valores que vamos retornar.
4. Caso contrário, não faça nada.
5. Retorne a lista de resultados correspondentes.

Vamos trabalhar em cada etapa, começando pela iteração sobre as linhas.

#### Iteração pelas linhas com o método `lines`

O Rust possui um método útil para percorrer as strings linha por linha,
convenientemente chamado de `lines`, que funciona conforme mostrado na Listagem
12-17. Observe que isso ainda não compila.

<Listing number="12-17" file-name="src/lib.rs" caption="Iteração sobre cada linha de `contents`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-17/src/lib.rs:here}}
```

</Listing>

O método `lines` retorna um iterador. Vamos falar sobre iteradores de forma
detalhada no [Capítulo 13][ch13-iterators]<!-- ignore -->. Mas lembre-se de que
você viu esse modo de usar um iterador na [Listagem
3-5][ch3-iter]<!-- ignore -->, onde usamos um laço `for` com um iterador para
executar algum código em cada item de uma coleção.

#### Busca do termo de consulta em cada linha

Em seguida, verificaremos se a linha atual contém nossa string de consulta.
Felizmente, as strings possuem um método útil chamado `contains` que faz isso
por nós! Adicione uma chamada ao método `contains` na função `search`, conforme
mostrado na Listagem 12-18. Observe que isso ainda não compilará.

<Listing number="12-18" file-name="src/lib.rs" caption="Adição da funcionalidade de verificar se a linha contém a string em `query`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-18/src/lib.rs:here}}
```

</Listing>

No momento, estamos desenvolvendo a funcionalidade. Para que o código compile,
precisamos retornar um valor do corpo, como indicamos na assinatura da função.

#### Armazenamento das linhas correspondentes

Para finalizar essa função, precisamos de uma forma de armazenar as linhas que
desejamos retornar. Para isso, podemos criar um vetor mutável antes do laço
`for` e chamar o método `push` para armazenar uma `line` no vetor. Após o laço
`for`, retornamos o vetor, como mostrado na Listagem 12-19.

<Listing number="12-19" file-name="src/lib.rs" caption="Armazenamento das linhas correspondentes para que possamos retorná-las">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-19/src/lib.rs:here}}
```

</Listing>

Agora a função `search` deve retornar apenas as linhas que contêm `query`, e
nosso teste deve passar. Vamos rodar o teste:

```console
{{#include ../listings/ch12-an-io-project/listing-12-19/output.txt}}
```

Nosso teste passou, então sabemos que funciona!

Neste ponto, poderíamos considerar oportunidades de refatoração na implementação
da função de busca, garantindo que os testes continuem passando para preservar a
mesma funcionalidade. O código dentro da função de busca não é muito ruim, mas
não explora algumas características úteis dos iteradores. Voltaremos a este
exemplo no [Capítulo 13][ch13-iterators]<!-- ignore -->, onde exploraremos os
iteradores em detalhes e analisaremos como melhorá-lo.

Agora todo o programa deve funcionar! Vamos testá-lo, primeiro com uma palavra
que deve retornar exatamente uma linha do poema de Emily Dickinson: _frog_.

```console
{{#include ../listings/ch12-an-io-project/no-listing-02-using-search-in-run/output.txt}}
```

Legal! Agora vamos tentar uma palavra que corresponderá a múltiplas linhas, como
_body_:

```console
{{#include ../listings/ch12-an-io-project/output-only-03-multiple-matches/output.txt}}
```

E, por fim, vamos garantir que não recebamos nenhuma linha quando procurarmos
por uma palavra que não está em nenhum lugar no poema, como _monomorphization_:

```console
{{#include ../listings/ch12-an-io-project/output-only-04-no-matches/output.txt}}
```

Excelente! Construímos nossa própria versão em miniatura de uma ferramenta
clássica e aprendemos muito sobre como estruturar aplicações. Também aprendemos
um pouco sobre entrada e saída de arquivos, lifetimes, testes e análise de linha
de comando.

Para concluir este projeto, vamos demonstrar brevemente como trabalhar com
variáveis de ambiente e como imprimir na saída de erro padrão, dois recursos
úteis ao escrever programas de linha de comando.

[validating-references-with-lifetimes]: ch10-03-lifetime-syntax.html#validating-references-with-lifetimes
[ch11-anatomy]: ch11-01-writing-tests.html#the-anatomy-of-a-test-function
[ch10-lifetimes]: ch10-03-lifetime-syntax.html
[ch3-iter]: ch03-05-control-flow.html#looping-through-a-collection-with-for
[ch13-iterators]: ch13-02-iterators.html
