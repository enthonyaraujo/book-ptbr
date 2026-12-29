## Armazenamento de listas de valores em vetores

O primeiro tipo de coleção que veremos é `Vec<T>`, também conhecido como vetor.
Os vetores permitem armazenar mais de um valor em uma única estrutura de dados
que coloca todos os valores lado a lado na memória. Os vetores só podem
armazenar valores do mesmo tipo. São úteis quando você tem uma lista de itens,
como as linhas de texto de um arquivo ou os preços dos itens de um carrinho de
compras.

### Criação de um vetor

Para criar um novo vetor vazio, chamamos a função `Vec::new`, como mostra a
Listagem 8-1.

<Listing number="8-1" caption="Criação de um novo vetor vazio para armazenar valores do tipo `i32`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-01/src/main.rs:here}}
```

</Listing>

Observe que adicionamos uma anotação de tipo aqui. Como não estamos inserindo
nenhum valor nesse vetor, Rust não sabe que tipo de elemento pretendemos
armazenar. Esse é um ponto importante. Os vetores são implementados usando
genéricos. No Capítulo 10, veremos como usar genéricos com seus próprios tipos.
Por enquanto, saiba que o tipo `Vec<T>` fornecido pela biblioteca padrão pode
conter qualquer tipo. Quando criamos um vetor para armazenar valores de um tipo
específico, podemos especificar o tipo entre sinais de menor e maior. Na
Listagem 8-1, informamos a Rust que o `Vec<T>` em `v` conterá elementos do tipo
`i32`.

O mais comum é criar um `Vec<T>` com valores iniciais, e Rust inferirá o tipo de
valor que você quer armazenar, de modo que raramente será preciso fazer essa
anotação de tipo. Para facilitar, Rust fornece a macro `vec!`, que cria um novo
vetor contendo os valores que você lhe passa. A Listagem 8-2 cria um novo
`Vec<i32>` que contém os valores `1`, `2` e `3`. O tipo dos inteiros é `i32`
porque esse é o tipo inteiro padrão, como discutimos na seção [“Tipos de
dados”][data-types]<!-- ignore --> do Capítulo 3.

<Listing number="8-2" caption="Criação de um novo vetor contendo valores">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-02/src/main.rs:here}}
```

</Listing>

Como fornecemos valores iniciais do tipo `i32`, Rust pode inferir que o tipo de
`v` é `Vec<i32>`, e a anotação de tipo é desnecessária. A seguir, veremos como
modificar um vetor.

### Atualização de um vetor

Para criar um vetor e depois adicionar elementos a ele, podemos usar o método
`push`, como mostra a Listagem 8-3.

<Listing number="8-3" caption="Uso do método `push` para adicionar valores a um vetor">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-03/src/main.rs:here}}
```

</Listing>

Assim como acontece com qualquer variável, se quisermos poder alterar seu valor,
precisamos torná-la mutável usando a palavra-chave `mut`, como discutimos no
Capítulo 3. Os números que colocamos no vetor são todos do tipo `i32`, e Rust
infere isso a partir dos dados, de modo que não precisamos da anotação
`Vec<i32>`.

### Leitura de elementos de vetores

Há duas maneiras de fazer referência a um valor armazenado em um vetor, por
indexação ou pelo método `get`. Nos exemplos a seguir, anotamos os tipos dos
valores retornados por essas funções para maior clareza.

A Listagem 8-4 mostra as duas maneiras de acessar um valor em um vetor, com a
sintaxe de indexação e com o método `get`.

<Listing number="8-4" caption="Uso da sintaxe de indexação e do método `get` para acessar um item em um vetor">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-04/src/main.rs:here}}
```

</Listing>

Observe alguns detalhes aqui. Usamos o índice `2` para obter o terceiro elemento
porque os vetores são indexados por números a partir de zero. O uso de `&` e
`[]` nos dá uma referência ao elemento no índice indicado. Quando usamos o
método `get` passando o índice como argumento, obtemos um `Option<&T>` que
podemos usar com `match`.

Rust oferece essas duas maneiras de fazer referência a um elemento para que você
possa escolher como o programa se comportará quando tentar usar um índice fora
do intervalo de elementos existentes. Como exemplo, vamos ver o que acontece
quando temos um vetor de cinco elementos e tentamos acessar um elemento no
índice 100 com cada técnica, como mostra a Listagem 8-5.

<Listing number="8-5" caption="Tentativa de acessar o elemento no índice 100 em um vetor com cinco elementos">

```rust,should_panic,panics
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-05/src/main.rs:here}}
```

</Listing>

Quando executarmos esse código, o primeiro método, `[]`, fará o programa entrar
em pânico porque faz referência a um elemento inexistente. Esse método é mais
indicado quando você quer que o programa seja encerrado abruptamente caso haja
uma tentativa de acessar um elemento além do fim do vetor.

Quando o método `get` recebe um índice fora dos limites do vetor, retorna `None`
sem entrar em pânico. Você usaria esse método se, em circunstâncias normais,
pudesse ocorrer ocasionalmente um acesso a um elemento fora dos limites do
vetor. Seu código teria então uma lógica para lidar tanto com `Some(&element)`
quanto com `None`, como discutimos no Capítulo 6. Por exemplo, o índice poderia
vir de um número digitado por uma pessoa. Se ela digitasse por engano um número
grande demais e o programa recebesse um valor `None`, você poderia informar ao
usuário quantos itens há no vetor atual e dar a ele outra oportunidade de
inserir um valor válido. Isso seria mais amigável para o usuário do que encerrar
o programa abruptamente por causa de um erro de digitação!

Quando o programa tem uma referência válida, o verificador de empréstimos impõe
as regras de ownership e empréstimo (vistas no Capítulo 4) para garantir que
essa referência e quaisquer outras referências ao conteúdo do vetor permaneçam
válidas. Lembre-se da regra segundo a qual não se pode ter referências mutáveis
e imutáveis no mesmo escopo. Essa regra se aplica à Listagem 8-6, em que
mantemos uma referência imutável ao primeiro elemento de um vetor e tentamos
adicionar um elemento ao final. Esse programa não funcionará se também tentarmos
fazer referência àquele primeiro elemento mais adiante na função.

<Listing number="8-6" caption="Tentativa de adicionar um elemento a um vetor enquanto se mantém uma referência a um item">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-06/src/main.rs:here}}
```

</Listing>

A compilação desse código resultará neste erro:

```console
{{#include ../listings/ch08-common-collections/listing-08-06/output.txt}}
```

O código da Listagem 8-6 pode dar a impressão de que deveria funcionar. Por que
mudanças no fim do vetor afetariam uma referência ao primeiro elemento? Esse
erro se deve ao modo como os vetores funcionam. Como os vetores colocam os
valores lado a lado na memória, adicionar um novo elemento ao fim do vetor pode
exigir a alocação de mais memória e a cópia dos elementos antigos para o novo
espaço, caso não haja espaço suficiente para colocar todos os elementos lado a
lado no local em que o vetor está armazenado. Nesse caso, a referência ao
primeiro elemento apontaria para memória desalocada. As regras de empréstimo
impedem que os programas acabem nessa situação.

> Note: Para saber mais sobre os detalhes da implementação do tipo `Vec<T>`,
> consulte [“The Rustonomicon”][nomicon].

### Iteração sobre os valores de um vetor

Para acessar cada elemento de um vetor por sua vez, podemos iterar sobre todos
os elementos em vez de usar índices para acessar um de cada vez. A Listagem 8-7
mostra como usar um laço `for` para obter referências imutáveis a cada elemento
de um vetor de valores `i32` e imprimi-los.

<Listing number="8-7" caption="Impressão de cada elemento de um vetor por meio da iteração sobre os elementos com um laço `for`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-07/src/main.rs:here}}
```

</Listing>

Também podemos iterar sobre referências mutáveis a cada elemento de um vetor
mutável para alterar todos os elementos. O laço `for` da Listagem 8-8 adicionará
`50` a cada elemento.

<Listing number="8-8" caption="Iteração sobre referências mutáveis aos elementos de um vetor">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-08/src/main.rs:here}}
```

</Listing>

Para alterar o valor ao qual a referência mutável se refere, temos que usar o
operador de desreferenciação `*` para chegar ao valor em `i` antes de podermos
usar o operador `+=`. Falaremos mais sobre o operador de desreferenciação na
seção [“Como seguir a referência até o valor”][deref]<!-- ignore --> do Capítulo 15.

A iteração sobre um vetor, seja de forma imutável ou mutável, é segura graças às
regras do verificador de empréstimos. Se tentássemos inserir ou remover itens no
corpo dos laços `for` das Listagens 8-7 e 8-8, obteríamos um erro do compilador
semelhante ao que obtivemos com o código da Listagem 8-6. A referência ao vetor
que o laço `for` mantém impede a modificação simultânea do vetor como um todo.

### Uso de um enum para armazenar vários tipos

Os vetores só podem armazenar valores do mesmo tipo. Isso pode ser
inconveniente, pois certamente há casos em que precisamos armazenar uma lista de
itens de tipos diferentes. Felizmente, as variantes de um enum são definidas sob
o mesmo tipo de enum, de modo que, quando precisamos de um tipo para representar
elementos de tipos diferentes, podemos definir e usar um enum!

Por exemplo, digamos que queiramos obter os valores de uma linha de uma planilha
em que algumas colunas da linha contenham inteiros, outras, números de ponto
flutuante e outras, strings. Podemos definir um enum cujas variantes conterão os
diferentes tipos de valores, e todas as variantes do enum serão consideradas do
mesmo tipo, o do enum. Podemos então criar um vetor para armazenar esse enum e
assim, em última análise, armazenar tipos diferentes. Demonstramos isso na
Listagem 8-9.

<Listing number="8-9" caption="Definição de um enum para armazenar valores de tipos diferentes em um único vetor">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-09/src/main.rs:here}}
```

</Listing>

Rust precisa conhecer os tipos que estarão no vetor em tempo de compilação para
saber exatamente quanta memória será necessária no heap para armazenar cada
elemento. Também precisamos indicar explicitamente quais tipos são permitidos
nesse vetor. Se Rust permitisse que um vetor contivesse qualquer tipo, haveria a
possibilidade de um ou mais tipos causarem erros nas operações realizadas sobre
os elementos do vetor. Ao usarmos um enum em conjunto com uma expressão `match`,
Rust garantirá em tempo de compilação que todos os casos possíveis sejam
tratados, como discutimos no Capítulo 6.

Se você não conhecer o conjunto completo de tipos que o programa receberá em
tempo de execução para armazenar em um vetor, a técnica do enum não funcionará.
Nesse caso, você pode usar um objeto de trait, que veremos no Capítulo 18.

Agora que discutimos algumas das maneiras mais comuns de usar vetores, não deixe
de consultar [a documentação da API][vec-api]<!-- ignore --> para conhecer todos
os muitos métodos úteis que a biblioteca padrão define em `Vec<T>`. Por exemplo,
além de `push`, há um método `pop` que remove e retorna o último elemento.

### O descarte de um vetor descarta seus elementos

Como qualquer outra `struct`, um vetor é liberado quando sai de escopo, como
indicado na Listagem 8-10.

<Listing number="8-10" caption="Indicação do ponto em que o vetor e seus elementos são descartados">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-10/src/main.rs:here}}
```

</Listing>

Quando o vetor é descartado, todo o seu conteúdo também é descartado, o que
significa que os inteiros que ele contém serão liberados. O verificador de
empréstimos garante que quaisquer referências ao conteúdo de um vetor só sejam
usadas enquanto o próprio vetor for válido.

Vamos passar ao próximo tipo de coleção, `String`!

[data-types]: ch03-02-data-types.html#data-types
[nomicon]: ../nomicon/vec/vec.html
[vec-api]: ../std/vec/struct.Vec.html
[deref]: ch15-02-deref.html#following-the-pointer-to-the-value-with-the-dereference-operator
