## Caminhos para fazer referência a um item na árvore de módulos

Para mostrar ao Rust onde encontrar um item em uma árvore de módulos, usamos um
caminho da mesma forma que ao navegar em um sistema de arquivos. Para chamar uma
função, precisamos conhecer seu caminho.

Um caminho pode assumir duas formas:

- Um _caminho absoluto_ é o caminho completo a partir da raiz de um crate. Para
  código de um crate externo, o caminho absoluto começa com o nome do crate e,
  para código do crate atual, começa com o literal `crate`.
- Um _caminho relativo_ parte do módulo atual e usa `self`, `super` ou um
  identificador no módulo atual.

Tanto os caminhos absolutos quanto os relativos são seguidos por um ou mais
identificadores separados por dois sinais de dois-pontos (`::`).

Voltando à Listagem 7-1, suponha que queiramos chamar a função
`add_to_waitlist`. Isso equivale a perguntar: qual é o caminho da função
`add_to_waitlist`? A Listagem 7-3 contém a Listagem 7-1 com alguns dos módulos e
funções removidos.

Mostraremos duas maneiras de chamar a função `add_to_waitlist` a partir de uma
nova função, `eat_at_restaurant`, definida na raiz do crate. Esses caminhos
estão corretos, mas ainda há outro problema que impedirá a compilação desse
exemplo como está. Explicaremos o motivo em breve.

A função `eat_at_restaurant` faz parte da API pública do nosso crate de
biblioteca, por isso a marcamos com a palavra-chave `pub`. Na seção [“Exposição
de caminhos com a palavra-chave `pub`”][pub]<!-- ignore -->, entraremos em mais
detalhes sobre `pub`.

<Listing number="7-3" file-name="src/lib.rs" caption="Chamada da função `add_to_waitlist` usando caminhos absolutos e relativos">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-03/src/lib.rs}}
```

</Listing>

Na primeira vez que chamamos a função `add_to_waitlist` em `eat_at_restaurant`,
usamos um caminho absoluto. A função `add_to_waitlist` é definida no mesmo crate
que `eat_at_restaurant`, o que significa que podemos usar a palavra-chave
`crate` para iniciar um caminho absoluto. Depois, incluímos cada um dos módulos
sucessivos até chegarmos a `add_to_waitlist`. Você pode imaginar um sistema de
arquivos com a mesma estrutura: especificaríamos o caminho
`/front_of_house/hosting/add_to_waitlist` para executar o programa
`add_to_waitlist`. Usar o nome `crate` para partir da raiz do crate é como usar
`/` para partir da raiz do sistema de arquivos no shell.

Na segunda vez que chamamos `add_to_waitlist` em `eat_at_restaurant`, usamos um
caminho relativo. O caminho começa com `front_of_house`, o nome do módulo
definido no mesmo nível da árvore de módulos que `eat_at_restaurant`. Aqui, o
equivalente no sistema de arquivos seria usar o caminho
`front_of_house/hosting/add_to_waitlist`. Começar com o nome de um módulo
significa que o caminho é relativo.

A escolha entre usar um caminho relativo ou absoluto será feita com base no
projeto e dependerá de ser mais provável que você mova o código de definição de
um item separadamente do código que o usa ou junto com ele. Por exemplo, se
movêssemos o módulo `front_of_house` e a função `eat_at_restaurant` para um
módulo chamado `customer_experience`, precisaríamos atualizar o caminho absoluto
para `add_to_waitlist`, mas o caminho relativo continuaria válido. No entanto,
se movêssemos a função `eat_at_restaurant` separadamente para um módulo chamado
`dining`, o caminho absoluto para a chamada a `add_to_waitlist` continuaria o
mesmo, mas o relativo precisaria ser atualizado. Em geral, preferimos
especificar caminhos absolutos porque é mais provável que queiramos mover as
definições de código e as chamadas aos itens de forma independente.

Vamos tentar compilar a Listagem 7-3 e descobrir por que ela ainda não compila!
Os erros que recebemos estão na Listagem 7-4.

<Listing number="7-4" caption="Erros do compilador ao compilar o código da Listagem 7-3">

```console
{{#include ../listings/ch07-managing-growing-projects/listing-07-03/output.txt}}
```

</Listing>

As mensagens de erro dizem que o módulo `hosting` é privado. Em outras palavras,
temos os caminhos corretos para o módulo `hosting` e a função `add_to_waitlist`,
mas o Rust não nos permite usá-los porque não tem acesso às partes privadas. Em
Rust, por padrão, todos os itens (funções, métodos, structs, enums, módulos e
constantes) são privados em relação aos módulos pais. Se quiser tornar privado
um item como uma função ou struct, coloque-o em um módulo.

Os itens em um módulo pai não podem usar os itens privados dentro de módulos
filhos, mas os itens em módulos filhos podem usar os itens em seus módulos
ancestrais. Isso ocorre porque os módulos filhos envolvem e escondem seus
detalhes de implementação, mas os módulos filhos podem ver o contexto em que são
definidos. Para continuar com a nossa metáfora, pense na privacidade como sendo
semelhante ao escritório de back office de um restaurante: o que acontece lá é
privado para os clientes do restaurante, mas os gerentes do escritório podem ver
e fazer tudo o que está sendo feito no restaurante.

O Rust optou por fazer o sistema de módulos funcionar assim para que a ocultação
dos detalhes internos de implementação fosse o comportamento padrão. Desse modo,
você sabe quais partes do código interno pode alterar sem prejudicar o código
externo. No entanto, o Rust oferece a opção de expor partes internas do código
dos módulos filhos aos módulos ancestrais externos usando a palavra-chave `pub`
para tornar um item público.

### Exposing Paths with the `pub` Keyword

Vamos voltar ao erro da Listagem 7-4 que nos informou que o módulo `hosting` é
privado. Queremos que a função `eat_at_restaurant` no módulo pai tenha acesso à
função `add_to_waitlist` no módulo filho, então marcamos o módulo `hosting` com
a palavra-chave `pub`, como mostra a Listagem 7-5.

<Listing number="7-5" file-name="src/lib.rs" caption="Declaração do módulo `hosting` como `pub` para usá-lo a partir de `eat_at_restaurant`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-05/src/lib.rs:here}}
```

</Listing>

Infelizmente, o código da Listagem 7-5 ainda resulta em erros do compilador,
como mostra a Listagem 7-6.

<Listing number="7-6" caption="Erros do compilador ao compilar o código da Listagem 7-5">

```console
{{#include ../listings/ch07-managing-growing-projects/listing-07-05/output.txt}}
```

</Listing>

O que aconteceu? Adicionar a palavra-chave `pub` antes de `mod hosting` torna o
módulo público. Com essa alteração, se podemos acessar `front_of_house`, podemos
acessar `hosting`. Mas o _conteúdo_ de `hosting` continua privado. Tornar o
módulo público não torna público o conteúdo dele. A palavra-chave `pub` em um
módulo só permite que o código dos módulos ancestrais faça referência a ele, sem
dar acesso a seu código interno. Como os módulos são contêineres, não há muito
que possamos fazer tornando apenas o módulo público. Precisamos ir além e optar
por tornar públicos também um ou mais itens dentro do módulo.

Os erros da Listagem 7-6 dizem que a função `add_to_waitlist` é privada. As
regras de privacidade se aplicam tanto a structs, enums, funções e métodos
quanto a módulos.

Vamos tornar pública também a função `add_to_waitlist` adicionando a
palavra-chave `pub` antes de sua definição, como na Listagem 7-7.

<Listing number="7-7" file-name="src/lib.rs" caption="Adicionar a palavra-chave `pub` a `mod hosting` e a `fn add_to_waitlist` permite chamar a função a partir de `eat_at_restaurant`.">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-07/src/lib.rs:here}}
```

</Listing>

Agora o código compilará! Para entender por que adicionar a palavra-chave `pub`
permite usar esses caminhos em `eat_at_restaurant` respeitando as regras de
privacidade, vamos examinar o caminho absoluto e o relativo.

No caminho absoluto, começamos por `crate`, a raiz da árvore de módulos do nosso
crate. O módulo `front_of_house` está definido na raiz do crate. Embora
`front_of_house` não seja público, como a função `eat_at_restaurant` está
definida no mesmo módulo que `front_of_house` (ou seja, `eat_at_restaurant` e
`front_of_house` são irmãos), podemos fazer referência a `front_of_house` a
partir de `eat_at_restaurant`. Em seguida vem o módulo `hosting`, marcado com
`pub`. Temos acesso ao módulo pai de `hosting`, portanto temos acesso a
`hosting`. Por fim, a função `add_to_waitlist` está marcada com `pub` e temos
acesso ao módulo pai dela, então essa chamada de função funciona!

No caminho relativo, a lógica é a mesma do caminho absoluto, exceto pelo
primeiro passo: em vez de partir da raiz do crate, o caminho parte de
`front_of_house`. O módulo `front_of_house` está definido no mesmo módulo que
`eat_at_restaurant`, por isso o caminho relativo que parte do módulo em que
`eat_at_restaurant` está definida funciona. Depois, como `hosting` e
`add_to_waitlist` estão marcados com `pub`, o restante do caminho funciona, e
essa chamada de função é válida!

Se você pretende compartilhar seu crate de biblioteca para que outros projetos
possam usar seu código, a API pública é seu contrato com os usuários do crate,
que determina como eles podem interagir com o código. Há muitos aspectos a
considerar ao gerenciar mudanças na API pública para que seja mais fácil para as
pessoas dependerem do crate. Essas considerações estão além do escopo deste
livro. Se tiver interesse no assunto, consulte [as diretrizes para APIs em
Rust][api-guidelines].

> #### Boas práticas para pacotes com um binário e uma biblioteca
>
> Mencionamos que um pacote pode conter tanto a raiz de um crate binário,
> _src/main.rs_, quanto a raiz de um crate de biblioteca, _src/lib.rs_, e que
> ambos os crates terão o nome do pacote por padrão. Em geral, os pacotes que
> seguem esse padrão de conter um crate de biblioteca e um binário têm no crate
> binário apenas o código necessário para iniciar um executável que chama código
> definido no crate de biblioteca. Isso permite que outros projetos aproveitem o
> máximo das funcionalidades oferecidas pelo pacote, pois o código do crate de
> biblioteca pode ser compartilhado.
>
> A árvore de módulos deve ser definida em _src/lib.rs_. Depois, é possível usar
> qualquer item público no crate binário iniciando os caminhos com o nome do
> pacote. O crate binário torna-se um usuário do crate de biblioteca da mesma
> maneira que um crate inteiramente externo usaria o crate de biblioteca: só
> pode usar a API pública. Isso ajuda você a projetar uma boa API, pois, além de
> autor, você também é cliente!
>
> No [Capítulo 12][ch12]<!-- ignore -->, demonstraremos essa prática de
> organização com um programa de linha de comando que conterá tanto um crate
> binário quanto um crate de biblioteca.

### Como iniciar caminhos relativos com `super`

Podemos construir caminhos relativos que começam no módulo pai, em vez de no
módulo atual ou na raiz do crate, usando `super` no início do caminho. É como
iniciar um caminho no sistema de arquivos com a sintaxe `..`, que significa ir
para o diretório pai. Usar `super` permite fazer referência a um item que
sabemos estar no módulo pai, o que pode facilitar a reorganização da árvore de
módulos quando o módulo tem uma relação estreita com o pai, mas o pai talvez
seja movido um dia para outro lugar na árvore de módulos.

Considere o código da Listagem 7-8, que representa a situação em que um chef
corrige um pedido errado e o leva pessoalmente ao cliente. A função
`fix_incorrect_order` definida no módulo `back_of_house` chama a função
`deliver_order` definida no módulo pai especificando o caminho para
`deliver_order` a partir de `super`.

<Listing number="7-8" file-name="src/lib.rs" caption="Chamada de uma função com um caminho relativo que começa com `super`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-08/src/lib.rs}}
```

</Listing>

A função `fix_incorrect_order` está no módulo `back_of_house`, então podemos
usar `super` para acessar o módulo pai de `back_of_house`, que, neste caso, é
`crate`, a raiz. A partir daí, procuramos `deliver_order` e a encontramos.
Sucesso! Acreditamos que o módulo `back_of_house` e a função `deliver_order`
provavelmente permanecerão em relação similar entre si e serão movidos juntos
caso decidamos reorganizar a árvore de módulos do crate. Por isso, usamos
`super` para que, no futuro, se o código for movido para um módulo diferente,
tenhamos menos locais para atualizar o código.

### Como tornar structs e enums públicos

Também podemos usar `pub` para designar structs e enums como públicos, mas há
alguns detalhes adicionais no uso de `pub` com structs e enums. Se usarmos `pub`
antes da definição de uma struct, tornaremos a struct pública, mas os campos
dela continuarão privados. Podemos decidir caso a caso se tornaremos cada campo
público. Na Listagem 7-9, definimos uma struct pública
`back_of_house::Breakfast` com um campo público `toast` e um campo privado
`seasonal_fruit`. Isso representa a situação de um restaurante em que o cliente
pode escolher o tipo de pão que acompanha uma refeição, mas o chef decide qual
fruta acompanhará a refeição com base nas frutas da estação disponíveis no
estoque. As frutas disponíveis mudam rapidamente, por isso os clientes não podem
escolher a fruta nem sequer ver qual receberão.

<Listing number="7-9" file-name="src/lib.rs" caption="Uma struct com alguns campos públicos e outros privados">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-09/src/lib.rs}}
```

</Listing>

Como o campo `toast` da struct `back_of_house::Breakfast` é público, em
`eat_at_restaurant` podemos escrever no campo `toast` e lê-lo usando a notação
de ponto. Observe que não podemos usar o campo `seasonal_fruit` em
`eat_at_restaurant` porque `seasonal_fruit` é privado. Experimente remover o
marcador de comentário da linha que modifica o valor do campo `seasonal_fruit`
para ver qual erro você recebe!

Observe também que, como `back_of_house::Breakfast` tem um campo privado, a
struct precisa oferecer uma função associada pública que construa uma instância
de `Breakfast` (aqui, demos a ela o nome `summer`). Se `Breakfast` não tivesse
essa função, não poderíamos criar uma instância de `Breakfast` em
`eat_at_restaurant`, pois não poderíamos definir o valor do campo privado
`seasonal_fruit` em `eat_at_restaurant`.

Em contrapartida, se tornarmos um enum público, todas as suas variantes serão
públicas. Basta colocar `pub` antes da palavra-chave `enum`, como mostra a
Listagem 7-10.

<Listing number="7-10" file-name="src/lib.rs" caption="Designar um enum como público torna públicas todas as suas variantes.">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-10/src/lib.rs}}
```

</Listing>

Como tornamos público o enum `Appetizer`, podemos usar as variantes `Soup` e
`Salad` em `eat_at_restaurant`.

Os enums não são muito úteis a menos que suas variantes sejam públicas. Seria
incômodo ter de anotar todas as variantes de enum com `pub` em todos os casos,
por isso as variantes de enum são públicas por padrão. As structs muitas vezes
são úteis sem que seus campos sejam públicos, portanto os campos de structs
seguem a regra geral de que tudo é privado por padrão, a menos que seja anotado
com `pub`.

Há mais uma situação envolvendo `pub` que ainda não abordamos e que diz respeito
ao último recurso do sistema de módulos: a palavra-chave `use`. Abordaremos
primeiro `use` isoladamente e depois mostraremos como combinar `pub` e `use`.

[pub]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#exposing-paths-with-the-pub-keyword
[api-guidelines]: https://rust-lang.github.io/api-guidelines/
[ch12]: ch12-00-an-io-project.html
