## Como melhorar nosso projeto de E/S

Com esse novo conhecimento sobre iteradores, podemos melhorar o projeto de E/S
do Capítulo 12 usando iteradores para tornar certos trechos do código mais
claros e concisos. Vamos ver como os iteradores podem melhorar nossa
implementação das funções `Config::build` e `search`.

### Remoção de um `clone` com um iterador

Na Listagem 12-6, adicionamos um código que recebia um slice de valores de
`String` e criava uma instância da struct `Config` indexando o slice e clonando
os valores, o que permitia que a struct `Config` fosse a proprietária desses
valores. Na Listagem 13-17, reproduzimos a implementação da função
`Config::build` tal como estava na Listagem 12-23.

<Listing number="13-17" file-name="src/main.rs" caption="Reprodução da função `Config::build` da Listagem 12-23">

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-12-23-reproduced/src/main.rs:ch13}}
```

</Listing>

Na ocasião, dissemos para não se preocupar com as chamadas ineficientes a
`clone` porque as removeríamos no futuro. Pois bem, chegou a hora!

Precisávamos de `clone` aqui porque temos um slice com elementos de `String` no
parâmetro `args`, mas a função `build` não é proprietária de `args`. Para
retornar o ownership de uma instância de `Config`, tivemos que clonar os valores
dos campos `query` e `file_path` de `Config` para que a instância de `Config`
pudesse ser a proprietária de seus valores.

Com nosso novo conhecimento sobre iteradores, podemos alterar a função `build`
para assumir o ownership de um iterador recebido como argumento em vez de tomar
um slice emprestado. Usaremos os recursos do iterador em vez do código que
verifica o comprimento do slice e acessa posições específicas por índice. Isso
deixará mais claro o que a função `Config::build` faz, porque o iterador
acessará os valores.

Assim que `Config::build` assumir o ownership do iterador e deixar de usar
operações de indexação que fazem empréstimos, poderemos mover os valores de
`String` do iterador para `Config` em vez de chamar `clone` e fazer uma nova
alocação.

#### Uso direto do iterador retornado

Abra o arquivo _src/main.rs_ do seu projeto de E/S, que deve estar assim:

<span class="filename">Nome do arquivo: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-12-24-reproduced/src/main.rs:ch13}}
```

Primeiro, vamos trocar o início da função `main` que tínhamos na Listagem 12-24
pelo código da Listagem 13-18, que desta vez usa um iterador. Esse código só
compilará depois que atualizarmos também `Config::build`.

<Listing number="13-18" file-name="src/main.rs" caption="Passagem do valor de retorno de `env::args` para `Config::build`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-18/src/main.rs:here}}
```

</Listing>

A função `env::args` retorna um iterador! Em vez de reunir os valores do
iterador em um vetor e depois passar um slice para `Config::build`, agora
passamos o ownership do iterador retornado por `env::args` diretamente para
`Config::build`.

Em seguida, precisamos atualizar a definição de `Config::build`. Vamos alterar a
assinatura de `Config::build` para que fique como na Listagem 13-19. Isso ainda
não compilará porque precisamos atualizar o corpo da função.

<Listing number="13-19" file-name="src/main.rs" caption="Atualização da assinatura de `Config::build` para esperar um iterador">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-19/src/main.rs:here}}
```

</Listing>

A documentação da função `env::args` na biblioteca padrão mostra que o tipo do
iterador que ela retorna é `std::env::Args` e que esse tipo implementa a trait
`Iterator` e retorna valores de `String`.

Atualizamos a assinatura da função `Config::build` para que o parâmetro `args`
tenha um tipo genérico com os limites de traits `impl Iterator<Item =
String>` em vez de `&[String]`. Esse uso da sintaxe `impl Trait` que discutimos
na seção [“Uso de traits como parâmetros”][impl-trait]<!-- ignore --> do
Capítulo 10 significa que `args` pode ser de qualquer tipo que implemente a
trait `Iterator` e retorne itens do tipo `String`.

Como estamos assumindo o ownership de `args` e vamos modificar `args` ao iterar
sobre ele, podemos adicionar a palavra-chave `mut` à especificação do parâmetro
`args` para torná-lo mutável.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-iterator-trait-methods-instead-of-indexing"></a>

#### Uso dos métodos da trait `Iterator`

Em seguida, corrigiremos o corpo de `Config::build`. Como `args` implementa a
trait `Iterator`, sabemos que podemos chamar o método `next` nele! A Listagem
13-20 atualiza o código da Listagem 12-23 para usar o método `next`.

<Listing number="13-20" file-name="src/main.rs" caption="Alteração do corpo de `Config::build` para usar métodos de iteradores">

```rust,ignore,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-20/src/main.rs:here}}
```

</Listing>

Lembre-se de que o primeiro valor no retorno de `env::args` é o nome do
programa. Queremos ignorá-lo e chegar ao próximo valor, por isso primeiro
chamamos `next` e não fazemos nada com o valor de retorno. Depois, chamamos
`next` para obter o valor que queremos colocar no campo `query` de `Config`. Se
`next` retornar `Some`, usamos um `match` para extrair o valor. Se retornar
`None`, significa que não foram fornecidos argumentos suficientes, e retornamos
antecipadamente com um valor `Err`. Fazemos o mesmo para o valor de `file_path`.

<!-- Old headings. Do not remove or links may break. -->

<a id="making-code-clearer-with-iterator-adapters"></a>

### Como tornar o código mais claro com adaptadores de iteradores

Também podemos aproveitar os iteradores na função `search` do nosso projeto de
E/S, reproduzida aqui na Listagem 13-21 tal como estava na Listagem 12-19.

<Listing number="13-21" file-name="src/lib.rs" caption="A implementação da função `search` da Listagem 12-19">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-19/src/lib.rs:ch13}}
```

</Listing>

Podemos escrever esse código de forma mais concisa usando métodos adaptadores de
iteradores. Isso também nos permite evitar um vetor intermediário mutável
`results`. O estilo de programação funcional dá preferência a minimizar a
quantidade de estado mutável para tornar o código mais claro. Remover o estado
mutável pode viabilizar uma melhoria futura para que a busca aconteça em
paralelo, porque não precisaríamos gerenciar o acesso concorrente ao vetor
`results`. A Listagem 13-22 mostra essa alteração.

<Listing number="13-22" file-name="src/lib.rs" caption="Uso de métodos adaptadores de iteradores na implementação da função `search`">

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-22/src/lib.rs:here}}
```

</Listing>

Lembre-se de que o objetivo da função `search` é retornar todas as linhas de
`contents` que contêm `query`. De forma semelhante ao exemplo de `filter` da
Listagem 13-16, esse código usa o adaptador `filter` para manter apenas as
linhas para as quais `line.contains(query)` retorna `true`. Em seguida, reunimos
as linhas correspondentes em outro vetor com `collect`. Muito mais simples!
Fique à vontade para fazer a mesma alteração para usar métodos de iteradores
também na função `search_case_insensitive`.

Para melhorar ainda mais, retorne um iterador da função `search` removendo a
chamada a `collect` e alterando o tipo de retorno para `impl
Iterator<Item = &'a str>`, de modo que a função se torne um adaptador de
iteradores. Observe que você também precisará atualizar os testes! Faça uma
busca em um arquivo grande usando sua ferramenta `minigrep` antes e depois dessa
alteração para observar a diferença de comportamento. Antes da alteração, o
programa não imprimirá nenhum resultado até ter reunido todos os resultados,
mas, após a alteração, os resultados serão impressos à medida que cada linha
correspondente for encontrada, porque o laço `for` na função `run` consegue
tirar proveito da avaliação preguiçosa do iterador.

<!-- Old headings. Do not remove or links may break. -->

<a id="choosing-between-loops-or-iterators"></a>

### Escolha entre laços e iteradores

A próxima pergunta lógica é qual estilo você deve escolher para o seu próprio
código e por quê: a implementação original da Listagem 13-21 ou a versão com
iteradores da Listagem 13-22 (supondo que estejamos reunindo todos os resultados
antes de retorná-los em vez de retornar o iterador). A maioria dos programadores
Rust prefere usar o estilo com iteradores. É um pouco mais difícil pegar o jeito
no início, mas, quando você se familiarizar com os diversos adaptadores de
iteradores e com o que fazem, os iteradores poderão ser mais fáceis de entender.
Em vez de lidar com os vários detalhes dos laços e da construção de novos
vetores, o código se concentra no objetivo de alto nível do laço. Isso abstrai
parte do código corriqueiro para que seja mais fácil ver os conceitos
específicos desse código, como a condição de filtragem que cada elemento do
iterador deve satisfazer.

Mas será que as duas implementações são realmente equivalentes? Intuitivamente,
poderíamos supor que o laço de nível mais baixo seria mais rápido. Vamos falar
sobre desempenho.

[impl-trait]: ch10-02-traits.html#traits-as-parameters
