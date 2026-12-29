## Armazenamento de chaves com valores associados em hash maps

A última das nossas coleções comuns é o hash map. O tipo `HashMap<K, V>`
armazena um mapeamento de chaves do tipo `K` para valores do tipo `V` usando uma
_função de hash_, que determina como ele dispõe essas chaves e valores na
memória. Muitas linguagens de programação oferecem suporte a esse tipo de
estrutura de dados, mas costumam usar um nome diferente, como _hash_, _mapa_,
_objeto_, _tabela hash_, _dicionário_ ou _array associativo_, para citar apenas
alguns.

Os hash maps são úteis quando você quer consultar dados usando uma chave que
pode ser de qualquer tipo em vez de usar um índice, como se pode fazer com
vetores. Por exemplo, em um jogo, você poderia acompanhar a pontuação de cada
equipe em um hash map em que cada chave fosse o nome de uma equipe e os valores
fossem as pontuações de cada equipe. Dado o nome de uma equipe, você poderia
recuperar sua pontuação.

Veremos a API básica dos hash maps nesta seção, mas há muitos outros recursos
interessantes nas funções que a biblioteca padrão define em `HashMap<K, V>`.
Como sempre, consulte a documentação da biblioteca padrão para obter mais
informações.

### Criação de um hash map

Uma maneira de criar um hash map vazio é usar `new` e adicionar elementos com
`insert`. Na Listagem 8-20, estamos acompanhando as pontuações de duas equipes
chamadas _Blue_ e _Yellow_. A equipe Blue começa com 10 pontos e a equipe Yellow
começa com 50.

<Listing number="8-20" caption="Criação de um novo hash map e inserção de algumas chaves e valores">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-20/src/main.rs:here}}
```

</Listing>

Observe que primeiro precisamos usar `use` para trazer para o escopo o `HashMap`
da parte da biblioteca padrão dedicada às coleções. Das nossas três coleções
comuns, essa é a menos usada, por isso não está incluída nos recursos que o
prelúdio traz automaticamente para o escopo. Os hash maps também contam com
menos suporte da biblioteca padrão. Não há, por exemplo, uma macro nativa para
construí-los.

Assim como os vetores, os hash maps armazenam seus dados no heap. Esse `HashMap`
tem chaves do tipo `String` e valores do tipo `i32`. Como os vetores, os hash
maps são homogêneos. Todas as chaves devem ter o mesmo tipo e todos os valores
devem ter o mesmo tipo.

### Accessing Values in a Hash Map

Podemos obter um valor do hash map fornecendo sua chave ao método `get`, como
mostra a Listagem 8-21.

<Listing number="8-21" caption="Acesso à pontuação da equipe Blue armazenada no hash map">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-21/src/main.rs:here}}
```

</Listing>

Aqui, `score` terá o valor associado à equipe Blue, e o resultado será `10`. O
método `get` retorna um `Option<&V>`. Se não houver valor para essa chave no
hash map, `get` retornará `None`. Esse programa trata o `Option` chamando
`copied` para obter um `Option<i32>` em vez de um `Option<&i32>` e depois
`unwrap_or` para definir `score` como zero se `scores` não tiver uma entrada
para a chave.

Podemos iterar sobre cada par chave-valor de um hash map de maneira semelhante à
que usamos com vetores, com um laço `for`:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-03-iterate-over-hashmap/src/main.rs:here}}
```

Esse código imprimirá cada par em uma ordem arbitrária:

```text
Yellow: 50
Blue: 10
```

<!-- Old headings. Do not remove or links may break. -->

<a id="hash-maps-and-ownership"></a>

### Gerenciamento de ownership em hash maps

Para tipos que implementam a trait `Copy`, como `i32`, os valores são copiados
para o hash map. No caso de valores com ownership, como `String`, os valores
serão movidos e o hash map se tornará o proprietário desses valores, como
demonstra a Listagem 8-22.

<Listing number="8-22" caption="Demonstração de que as chaves e os valores passam a pertencer ao hash map assim que são inseridos">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-22/src/main.rs:here}}
```

</Listing>

Não podemos usar as variáveis `field_name` e `field_value` depois que elas são
movidas para o hash map pela chamada a `insert`.

Se inserirmos referências a valores no hash map, os valores não serão movidos
para ele. Os valores para os quais as referências apontam devem permanecer
válidos pelo menos enquanto o hash map for válido. Falaremos mais sobre essas
questões em [“Validação de referências com
lifetimes”][validating-references-with-lifetimes]<!-- ignore --> no Capítulo 10.

### Atualização de um hash map

Embora o número de pares de chave e valor possa crescer, cada chave distinta só
pode ter um valor associado a ela por vez (mas a recíproca não é verdadeira: por
exemplo, tanto a equipe Blue quanto a equipe Yellow poderiam ter o valor `10`
armazenado no hash map `scores`).

Quando quiser alterar os dados de um hash map, você terá que decidir como lidar
com o caso em que uma chave já tem um valor atribuído. Você pode substituir o
valor antigo pelo novo, desconsiderando por completo o valor antigo. Pode manter
o valor antigo e ignorar o novo, adicionando o novo valor somente se a chave
ainda _não_ tiver um valor. Ou pode combinar o valor antigo e o novo. Vamos ver
como fazer cada uma dessas coisas!

#### Sobrescrita de um valor

Se inserirmos uma chave e um valor em um hash map e depois inserirmos a mesma
chave com um valor diferente, o valor associado a essa chave será substituído.
Embora o código da Listagem 8-23 chame `insert` duas vezes, o hash map conterá
apenas um par chave-valor porque, nas duas vezes, estamos inserindo o valor da
chave da equipe Blue.

<Listing number="8-23" caption="Substituição de um valor armazenado com uma chave específica">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-23/src/main.rs:here}}
```

</Listing>

Esse código imprimirá `{"Blue": 25}`. O valor original de `10` foi sobrescrito.

<!-- Old headings. Do not remove or links may break. -->

<a id="only-inserting-a-value-if-the-key-has-no-value"></a>

#### Adição de uma chave e um valor somente se a chave estiver ausente

É comum verificar se determinada chave já existe no hash map com um valor e
então proceder da seguinte maneira: se a chave existir no hash map, o valor
existente deve permanecer como está. Se a chave não existir, insira a chave e um
valor para ela.

Os hash maps têm uma API especial para isso, chamada `entry`, que recebe como
parâmetro a chave que você quer verificar. O valor de retorno do método `entry`
é um enum chamado `Entry` que representa um valor que pode ou não existir.
Digamos que queiramos verificar se a chave da equipe Yellow tem um valor
associado a ela. Se não tiver, queremos inserir o valor `50` e fazer o mesmo
para a equipe Blue. Com a API `entry`, o código fica como na Listagem 8-24.

<Listing number="8-24" caption="Uso do método `entry` para inserir somente se a chave ainda não tiver um valor">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-24/src/main.rs:here}}
```

</Listing>

O método `or_insert` de `Entry` é definido para retornar uma referência mutável
ao valor da chave de `Entry` correspondente, caso essa chave exista. Caso
contrário, ele insere o parâmetro como o novo valor dessa chave e retorna uma
referência mutável ao novo valor. Essa técnica é muito mais simples do que
escrevermos a lógica por conta própria e, além disso, se dá melhor com o
verificador de empréstimos.

A execução do código da Listagem 8-24 imprimirá `{"Yellow": 50, "Blue": 10}`. A
primeira chamada a `entry` inserirá a chave da equipe Yellow com o valor `50`
porque a equipe Yellow ainda não tem um valor. A segunda chamada a `entry` não
alterará o hash map, porque a equipe Blue já tem o valor `10`.

#### Atualização de um valor com base no valor anterior

Outro caso de uso comum dos hash maps é consultar o valor de uma chave e depois
atualizá-lo com base no valor antigo. Por exemplo, a Listagem 8-25 mostra um
código que conta quantas vezes cada palavra aparece em um texto. Usamos um hash
map com as palavras como chaves e incrementamos o valor para acompanhar quantas
vezes vimos cada palavra. Se for a primeira vez que vemos uma palavra, primeiro
inseriremos o valor `0`.

<Listing number="8-25" caption="Contagem de ocorrências de palavras com um hash map que armazena palavras e contagens">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-25/src/main.rs:here}}
```

</Listing>

Esse código imprimirá `{"world": 2, "hello": 1, "wonderful": 1}`. Talvez você
veja os mesmos pares chave-valor impressos em outra ordem. Lembre-se de que,
como vimos em [“Acesso aos valores de um hash map”][access]<!-- ignore -->, a
iteração sobre um hash map ocorre em ordem arbitrária.

O método `split_whitespace` retorna um iterador sobre os subslices do valor em
`text` separados por caracteres de espaço em branco. O método `or_insert`
retorna uma referência mutável (`&mut V`) ao valor da chave especificada. Aqui,
armazenamos essa referência mutável na variável `count`, portanto, para fazer
uma atribuição a esse valor, precisamos primeiro desreferenciar `count` usando o
asterisco (`*`). A referência mutável sai de escopo no fim do laço `for`, de
modo que todas essas alterações são seguras e permitidas pelas regras de
empréstimo.

### Funções de hash

Por padrão, `HashMap` usa uma função de hash chamada _SipHash_ que pode oferecer
resistência a ataques de negação de serviço (DoS) envolvendo tabelas
hash[^siphash]<!-- ignore -->. Esse não é o algoritmo de hash mais rápido
disponível, mas o ganho de segurança compensa a queda de desempenho. Se você
analisar o desempenho do código e descobrir que a função de hash padrão é lenta
demais para seus objetivos, poderá trocar de função especificando outro hasher.
Um _hasher_ é um tipo que implementa a trait `BuildHasher`. Falaremos sobre
traits e como implementá-las no [Capítulo 10][traits]<!-- ignore -->. Você não
precisa necessariamente implementar seu próprio hasher do zero. O
[crates.io](https://crates.io/)<!-- ignore --> tem bibliotecas compartilhadas
por outros usuários de Rust que oferecem hashers que implementam muitos
algoritmos de hash comuns.

[^siphash]: [https://en.wikipedia.org/wiki/SipHash](https://en.wikipedia.org/wiki/SipHash)

## Resumo

Vetores, strings e hash maps oferecerão grande parte das funcionalidades
necessárias em programas quando você precisar armazenar, acessar e modificar
dados. Aqui estão alguns exercícios que você já deve ter condições de resolver:

1. Dada uma lista de inteiros, use um vetor e retorne a mediana (o valor na
   posição central quando a lista está ordenada) e a moda (o valor que ocorre
   com mais frequência, para o qual um hash map será útil) da lista.
1. Converta strings para Pig Latin. A primeira consoante de cada palavra é
   movida para o fim da palavra e acrescenta-se _ay_, de modo que _first_ se
   torna _irst-fay_. No caso de palavras que começam com uma vogal,
   acrescenta-se _hay_ ao final (_apple_ se torna _apple-hay_). Tenha em mente
   os detalhes da codificação UTF-8!
1. Usando um hash map e vetores, crie uma interface de texto que permita ao
   usuário adicionar nomes de funcionários a um departamento de uma empresa, por
   exemplo, “Add Sally to Engineering” ou “Add Amir to Sales”. Em seguida,
   permita que o usuário obtenha uma lista de todas as pessoas de um
   departamento ou de todas as pessoas da empresa por departamento, em ordem
   alfabética.

A documentação da API da biblioteca padrão descreve métodos dos vetores, das
strings e dos hash maps que serão úteis para esses exercícios!

Estamos chegando a programas mais complexos em que as operações podem falhar,
portanto este é o momento ideal para discutir o tratamento de erros. Faremos
isso a seguir!

[validating-references-with-lifetimes]: ch10-03-lifetime-syntax.html#validating-references-with-lifetimes
[access]: #accessing-values-in-a-hash-map
[traits]: ch10-02-traits.html
