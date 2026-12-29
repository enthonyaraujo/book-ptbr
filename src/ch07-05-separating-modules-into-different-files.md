## Separação de módulos em arquivos distintos

Até agora, todos os exemplos deste capítulo definiram vários módulos em um único
arquivo. Quando os módulos ficam grandes, talvez você queira mover suas
definições para um arquivo separado para facilitar a navegação pelo código.

Por exemplo, vamos partir do código da Listagem 7-17, que tinha vários módulos
de um restaurante. Vamos extrair os módulos para arquivos em vez de definir
todos os módulos no arquivo raiz do crate. Nesse caso, o arquivo raiz do crate é
_src/lib.rs_, mas esse procedimento também funciona com crates binários cujo
arquivo raiz é _src/main.rs_.

Primeiro, vamos extrair o módulo `front_of_house` para um arquivo próprio.
Remova o código entre as chaves do módulo `front_of_house`, deixando apenas a
declaração `mod front_of_house;`, de modo que _src/lib.rs_ contenha o código
mostrado na Listagem 7-21. Observe que esse código só compilará depois que
criarmos o arquivo _src/front_of_house.rs_ da Listagem 7-22.

<Listing number="7-21" file-name="src/lib.rs" caption="Declaração do módulo `front_of_house`, cujo corpo ficará em *src/front_of_house.rs*">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-21-and-22/src/lib.rs}}
```

</Listing>

Em seguida, coloque o código que estava entre as chaves em um novo arquivo
chamado _src/front_of_house.rs_, como mostra a Listagem 7-22. O compilador sabe
que deve procurar nesse arquivo porque encontrou na raiz do crate a declaração
do módulo com o nome `front_of_house`.

<Listing number="7-22" file-name="src/front_of_house.rs" caption="Definições dentro do módulo `front_of_house` em *src/front_of_house.rs*">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-21-and-22/src/front_of_house.rs}}
```

</Listing>

Observe que só é preciso carregar um arquivo com uma declaração `mod` _uma vez_
na árvore de módulos. Assim que o compilador souber que o arquivo faz parte do
projeto (e souber onde o código se encontra na árvore de módulos pela posição em
que você colocou a instrução `mod`), os outros arquivos do projeto deverão fazer
referência ao código do arquivo carregado usando um caminho até o local em que
ele foi declarado, como vimos na seção [“Caminhos para fazer referência a um
item na árvore de módulos”][paths]<!-- ignore -->. Em outras palavras, `mod`
_não_ é uma operação de “inclusão” como as que você talvez já tenha visto em
outras linguagens de programação.

Em seguida, vamos extrair o módulo `hosting` para um arquivo próprio. O processo
é um pouco diferente porque `hosting` é um módulo filho de `front_of_house`, e
não do módulo raiz. Vamos colocar o arquivo de `hosting` em um novo diretório
cujo nome será determinado pelos ancestrais do módulo na árvore de módulos,
nesse caso, _src/front_of_house_.

Para começar a mover `hosting`, alteramos _src/front_of_house.rs_ para que
contenha apenas a declaração do módulo `hosting`:

<Listing file-name="src/front_of_house.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-02-extracting-hosting/src/front_of_house.rs}}
```

</Listing>

Em seguida, criamos um diretório _src/front_of_house_ e um arquivo _hosting.rs_
para conter as definições feitas no módulo `hosting`:

<Listing file-name="src/front_of_house/hosting.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-02-extracting-hosting/src/front_of_house/hosting.rs}}
```

</Listing>

Se, em vez disso, colocássemos _hosting.rs_ no diretório _src_, o compilador
esperaria que o código de _hosting.rs_ estivesse em um módulo `hosting`
declarado na raiz do crate e não como filho do módulo `front_of_house`. Com as
regras que o compilador usa para determinar em quais arquivos procurar o código
de cada módulo, os diretórios e arquivos refletem mais de perto a árvore de
módulos.

> ### Alternate File Paths
>
> Até agora, vimos os caminhos de arquivo mais idiomáticos que o compilador Rust
> usa, mas Rust também oferece suporte a um estilo mais antigo de caminho de
> arquivo. Para um módulo chamado `front_of_house` declarado na raiz do crate, o
> compilador procurará o código do módulo em:
>
> - _src/front_of_house.rs_ (o que vimos)
> - _src/front_of_house/mod.rs_ (estilo mais antigo, caminho ainda aceito)
>
> Para um módulo chamado `hosting` que seja um submódulo de `front_of_house`, o
> compilador procurará o código do módulo em:
>
> - _src/front_of_house/hosting.rs_ (o que vimos)
> - _src/front_of_house/hosting/mod.rs_ (estilo mais antigo, caminho ainda
>   aceito)
>
> Se você usar os dois estilos para o mesmo módulo, receberá um erro do
> compilador. É permitido misturar os dois estilos para módulos diferentes no
> mesmo projeto, mas isso pode confundir quem navega pelo projeto.
>
> A principal desvantagem do estilo que usa arquivos chamados _mod.rs_ é que seu
> projeto pode acabar com muitos arquivos chamados _mod.rs_, o que pode gerar
> confusão quando todos estiverem abertos no editor ao mesmo tempo.

Movemos o código de cada módulo para um arquivo separado, e a árvore de módulos
continua a mesma. As chamadas de função em `eat_at_restaurant` funcionarão sem
nenhuma modificação, embora as definições estejam em arquivos diferentes. Essa
técnica permite mover os módulos para novos arquivos à medida que aumentam de
tamanho.

Observe que a instrução `pub use crate::front_of_house::hosting` em _src/lib.rs_
também não mudou e que `use` tampouco influencia quais arquivos são compilados
como parte do crate. A palavra-chave `mod` declara módulos, e Rust procura o
código que fará parte de cada módulo em um arquivo com o mesmo nome do módulo.

## Resumo

Rust permite dividir um pacote em vários crates e um crate em módulos para que,
a partir de um módulo, você possa fazer referência a itens definidos em outro.
Para isso, você pode especificar caminhos absolutos ou relativos. É possível
trazer esses caminhos para o escopo com uma instrução `use` para que você possa
usar um caminho mais curto nas várias vezes em que usar o item nesse escopo. O
código dos módulos é privado por padrão, mas você pode tornar públicas as
definições adicionando a palavra-chave `pub`.

No próximo capítulo, veremos algumas estruturas de dados de coleções da
biblioteca padrão que você pode usar em seu código bem organizado.

[paths]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
