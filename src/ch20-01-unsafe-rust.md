## Rust inseguro

Em todo o código que discutimos até agora, as garantias de segurança de memória
do Rust foram impostas em tempo de compilação. No entanto, o Rust tem uma
segunda linguagem oculta dentro dele que não impõe essas garantias de segurança
de memória. Ela se chama _Rust inseguro_ e funciona exatamente como o Rust
normal, mas nos dá superpoderes extras.

O Rust inseguro existe porque, por natureza, a análise estática é conservadora.
Quando o compilador tenta determinar se o código respeita ou não as garantias, é
melhor que rejeite alguns programas válidos do que aceite alguns programas
inválidos. Embora o código _possa_ estar correto, se o compilador do Rust não
tiver informações suficientes para ter certeza, ele rejeitará o código. Nesses
casos, você pode usar código inseguro para dizer ao compilador “Confie em mim,
sei o que estou fazendo”. Esteja ciente, porém, de que você usa o Rust inseguro
por sua conta e risco. Se usar código inseguro incorretamente, podem ocorrer
problemas decorrentes da falta de segurança de memória, como a desreferenciação
de ponteiros nulos.

Outro motivo para o Rust ter um alter ego inseguro é que o hardware subjacente
do computador é inerentemente inseguro. Se o Rust não permitisse que você
realizasse operações inseguras, você não poderia realizar certas tarefas. O Rust
precisa permitir que você faça programação de sistemas de baixo nível, como
interagir diretamente com o sistema operacional ou até escrever seu próprio
sistema operacional. Trabalhar com programação de sistemas de baixo nível é um
dos objetivos da linguagem. Vamos explorar o que podemos fazer com o Rust
inseguro e como fazê-lo.

<!-- Old headings. Do not remove or links may break. -->

<a id="unsafe-superpowers"></a>

### Uso dos superpoderes de código inseguro

Para passar a usar o Rust inseguro, use a palavra-chave `unsafe` e então inicie
um novo bloco que contenha o código inseguro. No Rust inseguro, você pode
realizar cinco ações que não pode realizar no Rust seguro, que chamamos de
_superpoderes inseguros_. Esses superpoderes incluem a capacidade de:

1. Desreferenciar um ponteiro bruto.
1. Chamar uma função ou método inseguro.
1. Acessar ou modificar uma variável estática mutável.
1. Implementar uma trait insegura.
1. Acessar campos de `union`s.

É importante entender que `unsafe` não desliga o verificador de empréstimos nem
desativa nenhuma das outras verificações de segurança do Rust. Se você usar uma
referência em código inseguro, ela ainda será verificada. A palavra-chave
`unsafe` apenas lhe dá acesso a esses cinco recursos, cuja segurança de memória
o compilador então não verifica. Você ainda terá certo grau de segurança dentro
de um bloco inseguro.

Além disso, `unsafe` não significa que o código dentro do bloco seja
necessariamente perigoso ou que com certeza terá problemas de segurança de
memória. A intenção é que você, como programador, garanta que o código dentro de
um bloco `unsafe` acesse a memória de maneira válida.

As pessoas são falíveis e erros acontecerão, mas, ao exigir que essas cinco
operações inseguras estejam dentro de blocos anotados com `unsafe`, você saberá
que quaisquer erros relacionados à segurança de memória devem estar dentro de um
bloco `unsafe`. Mantenha os blocos `unsafe` pequenos. Você agradecerá mais
tarde, quando investigar bugs de memória.

Para isolar o código inseguro o máximo possível, o ideal é envolver esse código
em uma abstração segura e fornecer uma API segura, o que discutiremos mais
adiante neste capítulo quando examinarmos funções e métodos inseguros. Partes da
biblioteca padrão são implementadas como abstrações seguras sobre código
inseguro que foi auditado. Envolver código inseguro em uma abstração segura
impede que os usos de `unsafe` se espalhem para todos os lugares em que você ou
seus usuários possam querer usar a funcionalidade implementada com código
`unsafe`, pois usar uma abstração segura é seguro.

Vamos examinar cada um dos cinco superpoderes inseguros por vez. Também
examinaremos algumas abstrações que fornecem uma interface segura para código
inseguro.

### Desreferenciação de um ponteiro bruto

No Capítulo 4, na seção [“Referências
pendentes”][dangling-references]<!-- ignore
-->, mencionamos que o compilador garante que as referências sejam sempre
válidas. O Rust inseguro tem dois tipos novos chamados _ponteiros brutos_ que
são semelhantes a referências. Assim como as referências, os ponteiros brutos
podem ser imutáveis ou mutáveis e são escritos como `*const T` e `*mut T`,
respectivamente. O asterisco não é o operador de desreferenciação, ele faz parte
do nome do tipo. No contexto de ponteiros brutos, _imutável_ significa que não
se pode fazer uma atribuição direta ao ponteiro depois de desreferenciá-lo.

Diferentemente das referências e dos ponteiros inteligentes, os ponteiros
brutos:

- Podem ignorar as regras de empréstimo, permitindo que haja tanto ponteiros
  imutáveis quanto mutáveis ou vários ponteiros mutáveis para o mesmo local
- Não têm garantia de apontar para memória válida
- Podem ser nulos
- Não implementam nenhuma limpeza automática

Ao optar por dispensar a imposição dessas garantias pelo Rust, você pode abrir
mão da segurança garantida em troca de maior desempenho ou da capacidade de
interagir com outra linguagem ou com hardware em que as garantias do Rust não se
aplicam.

A Listagem 20-1 mostra como criar um ponteiro bruto imutável e um mutável.

<Listing number="20-1" caption="Criação de ponteiros brutos com os operadores de empréstimo bruto">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-01/src/main.rs:here}}
```

</Listing>

Observe que não incluímos a palavra-chave `unsafe` nesse código. Podemos criar
ponteiros brutos em código seguro, só não podemos desreferenciá-los fora de um
bloco inseguro, como você verá em breve.

Criamos ponteiros brutos usando os operadores de empréstimo bruto. A expressão
`&raw const num` cria um ponteiro bruto imutável `*const i32`, e `&raw mut num`
cria um ponteiro bruto mutável `*mut
i32`. Como os criamos diretamente a partir de uma variável local, sabemos que
esses ponteiros brutos específicos são válidos, mas não podemos fazer essa
suposição a respeito de qualquer ponteiro bruto.

Para demonstrar isso, a seguir criaremos um ponteiro bruto de cuja validade não
podemos ter tanta certeza, usando a palavra-chave `as` para converter um valor
em vez de usar o operador de empréstimo bruto. A Listagem 20-2 mostra como criar
um ponteiro bruto para um local arbitrário na memória. Tentar usar memória
arbitrária tem comportamento indefinido. Pode haver dados naquele endereço ou
não, o compilador pode otimizar o código de modo que não haja acesso à memória
ou o programa pode terminar com uma falha de segmentação. Em geral, não há um
bom motivo para escrever código assim, especialmente nos casos em que se pode
usar um operador de empréstimo bruto em seu lugar, mas é possível.

<Listing number="20-2" caption="Criação de um ponteiro bruto para um endereço de memória arbitrário">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-02/src/main.rs:here}}
```

</Listing>

Lembre-se de que podemos criar ponteiros brutos em código seguro, mas não
podemos desreferenciá-los e ler os dados para os quais apontam. Na Listagem
20-3, usamos o operador de desreferenciação `*` em um ponteiro bruto, o que
exige um bloco `unsafe`.

<Listing number="20-3" caption="Desreferenciação de ponteiros brutos dentro de um bloco `unsafe`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-03/src/main.rs:here}}
```

</Listing>

Criar um ponteiro não causa nenhum dano. É só quando tentamos acessar o valor
para o qual ele aponta que podemos acabar lidando com um valor inválido.

Observe também que, nas Listagens 20-1 e 20-3, criamos ponteiros brutos
`*const i32` e `*mut
i32` que apontavam ambos para o mesmo local de memória, onde `num` está
armazenado. Se, em vez disso, tentássemos criar uma referência imutável e uma
mutável a `num`, o código não teria compilado porque as regras de ownership do
Rust não permitem uma referência mutável ao mesmo tempo que quaisquer
referências imutáveis. Com ponteiros brutos, podemos criar um ponteiro mutável e
um ponteiro imutável para o mesmo local e alterar dados por meio do ponteiro
mutável, potencialmente criando uma condição de corrida de dados. Tenha cuidado!

Com todos esses perigos, por que você usaria ponteiros brutos? Um caso de uso
importante é a interação com código C, como você verá na próxima seção. Outro
caso é a construção de abstrações seguras que o verificador de empréstimos não
entende. Apresentaremos as funções inseguras e depois examinaremos um exemplo de
abstração segura que usa código inseguro.

### Chamada de uma função ou de um método inseguro

O segundo tipo de operação que você pode realizar em um bloco inseguro é chamar
funções inseguras. Funções e métodos inseguros têm exatamente a mesma aparência
de funções e métodos normais, mas têm um `unsafe` extra antes do restante da
definição. A palavra-chave `unsafe` nesse contexto indica que a função tem
requisitos que precisamos cumprir ao chamá-la, pois o Rust não pode garantir que
atendemos a esses requisitos. Ao chamar uma função insegura dentro de um bloco
`unsafe`, estamos dizendo que lemos a documentação dessa função e assumimos a
responsabilidade de cumprir os contratos dela.

Aqui está uma função insegura chamada `dangerous` que não faz nada em seu corpo:

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-01-unsafe-fn/src/main.rs:here}}
```

Precisamos chamar a função `dangerous` dentro de um bloco `unsafe` separado. Se
tentarmos chamar `dangerous` sem o bloco `unsafe`, obteremos um erro:

```console
{{#include ../listings/ch20-advanced-features/output-only-01-missing-unsafe/output.txt}}
```

Com o bloco `unsafe`, estamos afirmando ao Rust que lemos a documentação da
função, entendemos como usá-la corretamente e verificamos que estamos cumprindo
o contrato da função.

Para realizar operações inseguras no corpo de uma função `unsafe`, você ainda
precisa usar um bloco `unsafe`, assim como em uma função normal, e o compilador
avisará se você se esquecer. Isso nos ajuda a manter os blocos `unsafe` tão
pequenos quanto possível, pois as operações inseguras podem não ser necessárias
em todo o corpo da função.

#### Criação de uma abstração segura sobre código inseguro

O simples fato de uma função conter código inseguro não significa que precisamos
marcar a função inteira como insegura. Na verdade, envolver código inseguro em
uma função segura é uma abstração comum. Como exemplo, vamos estudar a função
`split_at_mut` da biblioteca padrão, que exige um pouco de código inseguro.
Exploraremos como poderíamos implementá-la. Esse método seguro é definido em
slices mutáveis. Ele recebe um slice e o transforma em dois, dividindo o slice
no índice fornecido como argumento. A Listagem 20-4 mostra como usar
`split_at_mut`.

<Listing number="20-4" caption="Uso da função segura `split_at_mut`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-04/src/main.rs:here}}
```

</Listing>

Não podemos implementar essa função usando apenas Rust seguro. Uma tentativa
poderia se parecer com a Listagem 20-5, que não compilará. Por simplicidade,
implementaremos `split_at_mut` como uma função em vez de um método e apenas para
slices de valores `i32` em vez de para um tipo genérico `T`.

<Listing number="20-5" caption="Uma tentativa de implementação de `split_at_mut` usando apenas Rust seguro">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-05/src/main.rs:here}}
```

</Listing>

Essa função primeiro obtém o comprimento total do slice. Em seguida, faz uma
asserção de que o índice fornecido como parâmetro está dentro do slice,
verificando se é menor ou igual ao comprimento. A asserção significa que, se
passarmos um índice maior que o comprimento como ponto de divisão do slice, a
função entrará em pânico antes de tentar usar esse índice.

Em seguida, retornamos dois slices mutáveis em uma tupla, um do início do slice
original até o índice `mid` e outro de `mid` até o fim do slice.

Quando tentarmos compilar o código da Listagem 20-5, obteremos um erro:

```console
{{#include ../listings/ch20-advanced-features/listing-20-05/output.txt}}
```

O verificador de empréstimos do Rust não consegue entender que estamos tomando
emprestadas partes diferentes do slice. Ele só sabe que estamos tomando
emprestado do mesmo slice duas vezes. Em princípio, não há problema em tomar
emprestadas partes diferentes de um slice porque os dois slices não se
sobrepõem, mas o Rust não é inteligente o suficiente para saber disso. Quando
sabemos que o código está correto, mas o Rust não sabe, é hora de recorrer a
código inseguro.

A Listagem 20-6 mostra como usar um bloco `unsafe`, um ponteiro bruto e algumas
chamadas a funções inseguras para fazer a implementação de `split_at_mut`
funcionar.

<Listing number="20-6" caption="Uso de código inseguro na implementação da função `split_at_mut`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-06/src/main.rs:here}}
```

</Listing>

Lembre-se de que, como vimos na seção [“O tipo
slice”][the-slice-type]<!-- ignore --> do Capítulo 4, um slice é um ponteiro
para alguns dados e o comprimento do slice. Usamos o método `len` para obter o
comprimento de um slice e o método `as_mut_ptr` para acessar o ponteiro bruto de
um slice. Neste caso, como temos um slice mutável de valores `i32`, `as_mut_ptr`
retorna um ponteiro bruto do tipo `*mut i32`, que armazenamos na variável `ptr`.

Mantemos a asserção de que o índice `mid` está dentro do slice. Em seguida,
chegamos ao código inseguro. A função `slice::from_raw_parts_mut` recebe um
ponteiro bruto e um comprimento e cria um slice. Usamos essa função para criar
um slice que começa em `ptr` e tem comprimento de `mid` itens. Depois, chamamos
o método `add` em `ptr` com `mid` como argumento para obter um ponteiro bruto
que começa em `mid` e criamos um slice usando esse ponteiro e o número de itens
restantes depois de `mid` como comprimento.

A função `slice::from_raw_parts_mut` é insegura porque recebe um ponteiro bruto
e precisa confiar que esse ponteiro seja válido. O método `add` em ponteiros
brutos também é inseguro porque precisa confiar que a posição resultante do
deslocamento também seja um ponteiro válido. Portanto, tivemos de colocar um
bloco `unsafe` em torno das chamadas a `slice::from_raw_parts_mut` e `add` para
podermos fazê-las. Examinando o código e adicionando a asserção de que `mid`
deve ser menor ou igual a `len`, podemos determinar que todos os ponteiros
brutos usados dentro do bloco `unsafe` serão ponteiros válidos para dados dentro
do slice. Esse é um uso aceitável e apropriado de `unsafe`.

Observe que não precisamos marcar a função `split_at_mut` resultante como
`unsafe` e podemos chamar essa função a partir de Rust seguro. Criamos uma
abstração segura para o código inseguro com uma implementação da função que usa
código `unsafe` de maneira segura, pois cria apenas ponteiros válidos a partir
dos dados aos quais essa função tem acesso.

Em contrapartida, o uso de `slice::from_raw_parts_mut` na Listagem 20-7
provavelmente provocaria uma falha do programa quando o slice fosse usado. Esse
código pega um local de memória arbitrário e cria um slice com comprimento de
10.000 itens.

<Listing number="20-7" caption="Criação de um slice a partir de um local de memória arbitrário">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-07/src/main.rs:here}}
```

</Listing>

Não temos o ownership da memória nesse local arbitrário, e não há garantia de
que o slice que esse código cria contenha valores `i32` válidos. Tentar usar
`values` como se fosse um slice válido resulta em comportamento indefinido.

#### Uso de funções `extern` para chamar código externo

Às vezes, seu código Rust pode precisar interagir com código escrito em outra
linguagem. Para isso, o Rust tem a palavra-chave `extern`, que facilita a
criação e o uso de uma _interface de funções externas (FFI)_, uma maneira de uma
linguagem de programação definir funções e permitir que uma linguagem de
programação diferente (externa) chame essas funções.

A Listagem 20-8 demonstra como configurar uma integração com a função `abs` da
biblioteca padrão de C. Em geral, é inseguro chamar funções declaradas dentro de
blocos `extern` a partir de código Rust, portanto os blocos `extern` também
devem ser marcados como `unsafe`. O motivo é que as outras linguagens não impõem
as regras e garantias do Rust, e o Rust não pode verificá-las, portanto cabe ao
programador garantir a segurança.

<Listing number="20-8" file-name="src/main.rs" caption="Declaração e chamada de uma função `extern` definida em outra linguagem">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-08/src/main.rs}}
```

</Listing>

Dentro do bloco `unsafe extern "C"`, listamos os nomes e as assinaturas das
funções externas de outra linguagem que queremos chamar. A parte `"C"` define
qual _interface binária de aplicação (ABI)_ a função externa usa. A ABI define
como chamar a função no nível da linguagem assembly. A ABI `"C"` é a mais comum
e segue a ABI da linguagem de programação C. Há informações sobre todas as ABIs
às quais o Rust dá suporte na [Rust Reference][ABI].

Todo item declarado dentro de um bloco `unsafe extern` é implicitamente
inseguro. No entanto, algumas funções de FFI *são* seguras de chamar. Por
exemplo, a função `abs` da biblioteca padrão de C não apresenta nenhuma questão
de segurança de memória e sabemos que pode ser chamada com qualquer `i32`. Em
casos como esse, podemos usar a palavra-chave `safe` para dizer que é seguro
chamar essa função específica mesmo que ela esteja em um bloco `unsafe extern`.
Depois dessa alteração, chamá-la já não exige um bloco `unsafe`, como mostra a
Listagem 20-9.

<Listing number="20-9" file-name="src/main.rs" caption="Marcação explícita de uma função como `safe` dentro de um bloco `unsafe extern` e chamada segura dessa função">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-09/src/main.rs}}
```

</Listing>

Marcar uma função como `safe` não a torna inerentemente segura! É como uma
promessa que você faz ao Rust de que ela é segura. Continua sendo sua
responsabilidade garantir o cumprimento dessa promessa!

#### Chamada de funções Rust a partir de outras linguagens

Também podemos usar `extern` para criar uma interface que permita a outras
linguagens chamar funções Rust. Em vez de criar um bloco `extern` inteiro,
adicionamos a palavra-chave `extern` e especificamos a ABI a usar logo antes da
palavra-chave `fn` da função em questão. Também precisamos adicionar uma
anotação `#[unsafe(no_mangle)]` para dizer ao compilador do Rust que não altere
o nome dessa função. O _mangling_ ocorre quando um compilador troca o nome que
demos a uma função por outro que contém mais informações para uso em outras
partes do processo de compilação, mas é menos legível para as pessoas. O
compilador de cada linguagem de programação transforma os nomes de maneira
ligeiramente diferente, portanto, para que outras linguagens possam se referir a
uma função Rust pelo nome, precisamos desativar a transformação de nomes do
compilador do Rust. Isso é inseguro porque pode haver colisões de nomes entre
bibliotecas sem a transformação de nomes integrada, portanto é nossa
responsabilidade garantir que seja seguro exportar o nome que escolhemos sem
transformá-lo.

No exemplo a seguir, tornamos a função `call_from_c` acessível a partir de
código C, depois de compilá-la em uma biblioteca compartilhada e vinculá-la a
partir de C:

```
#[unsafe(no_mangle)]
pub extern "C" fn call_from_c() {
    println!("Just called a Rust function from C!");
}
```

Esse uso de `extern` exige `unsafe` apenas no atributo, e não no bloco `extern`.

### Acesso ou modificação de uma variável estática mutável

Neste livro, ainda não falamos sobre variáveis globais, que o Rust de fato
admite, mas que podem ser problemáticas com as regras de ownership do Rust. Se
duas threads estiverem acessando a mesma variável global mutável, isso pode
causar uma condição de corrida de dados.

Em Rust, as variáveis globais são chamadas de variáveis _estáticas_. A Listagem
20-10 mostra um exemplo de declaração e uso de uma variável estática com um
slice de string como valor.

<Listing number="20-10" file-name="src/main.rs" caption="Definição e uso de uma variável estática imutável">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-10/src/main.rs}}
```

</Listing>

As variáveis estáticas são semelhantes às constantes, que discutimos na seção
[“Declaração de constantes”][constants]<!-- ignore --> do Capítulo 3. Por
convenção, os nomes das variáveis estáticas seguem o formato
`SCREAMING_SNAKE_CASE`. As variáveis estáticas só podem armazenar referências
com o lifetime `'static`, o que significa que o compilador do Rust pode
determinar o lifetime e não precisamos anotá-lo explicitamente. É seguro acessar
uma variável estática imutável.

Uma diferença sutil entre constantes e variáveis estáticas imutáveis é que os
valores em uma variável estática têm um endereço fixo na memória. Usar o valor
sempre acessará os mesmos dados. Já as constantes podem duplicar seus dados
sempre que são usadas. Outra diferença é que variáveis estáticas podem ser
mutáveis. Acessar e modificar variáveis estáticas mutáveis é _inseguro_. A
Listagem 20-11 mostra como declarar, acessar e modificar uma variável estática
mutável chamada `COUNTER`.

<Listing number="20-11" file-name="src/main.rs" caption="Ler uma variável estática mutável ou escrever nela é inseguro.">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-11/src/main.rs}}
```

</Listing>

Assim como nas variáveis normais, especificamos a mutabilidade usando a
palavra-chave `mut`. Qualquer código que leia `COUNTER` ou escreva nela deve
estar dentro de um bloco `unsafe`. O código da Listagem 20-11 compila e imprime
`COUNTER: 3` como esperaríamos, pois usa uma única thread. Fazer várias threads
acessarem `COUNTER` provavelmente resultaria em condições de corrida de dados,
portanto é um comportamento indefinido. Assim, precisamos marcar a função
inteira como `unsafe` e documentar a limitação de segurança para que qualquer
pessoa que chamar a função saiba o que pode e o que não pode fazer com
segurança.

Sempre que escrevemos uma função insegura, é idiomático escrever um comentário
que comece com `SAFETY` e explique o que quem chama a função precisa fazer para
chamá-la com segurança. Da mesma forma, sempre que realizamos uma operação
insegura, é idiomático escrever um comentário que comece com `SAFETY` para
explicar como as regras de segurança são respeitadas.

Além disso, por meio de um lint, o compilador rejeitará por padrão qualquer
tentativa de criar referências a uma variável estática mutável. Você precisa
abrir mão explicitamente das proteções desse lint adicionando uma anotação
`#[allow(static_mut_refs)]` ou acessar a variável estática mutável por meio de
um ponteiro bruto criado com um dos operadores de empréstimo bruto. Isso inclui
os casos em que a referência é criada de forma invisível, como quando é usada no
`println!` desta listagem de código. Exigir que as referências a variáveis
estáticas mutáveis sejam criadas por meio de ponteiros brutos ajuda a tornar
mais evidentes os requisitos de segurança para usá-las.

Com dados mutáveis acessíveis globalmente, é difícil garantir que não haja
condições de corrida de dados, e é por isso que o Rust considera as variáveis
estáticas mutáveis inseguras. Sempre que possível, é preferível usar as técnicas
de concorrência e os ponteiros inteligentes seguros para uso entre threads que
discutimos no Capítulo 16 para que o compilador verifique se o acesso aos dados
a partir de threads diferentes é feito com segurança.

### Implementação de uma trait insegura

Podemos usar `unsafe` para implementar uma trait insegura. Uma trait é insegura
quando pelo menos um de seus métodos tem alguma invariante que o compilador não
consegue verificar. Declaramos que uma trait é `unsafe` adicionando a
palavra-chave `unsafe` antes de `trait` e marcando a implementação da trait
também como `unsafe`, como mostra a Listagem 20-12.

<Listing number="20-12" caption="Definição e implementação de uma trait insegura">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-12/src/main.rs:here}}
```

</Listing>

Ao usar `unsafe impl`, prometemos manter as invariantes que o compilador não
consegue verificar.

Como exemplo, lembre-se das traits marcadoras `Send` e `Sync` que discutimos na
seção [“Concorrência extensível com `Send` e
`Sync`”][send-and-sync]<!-- ignore --> do Capítulo 16. O compilador implementa
essas traits automaticamente se nossos tipos forem compostos inteiramente de
outros tipos que implementam `Send` e `Sync`. Se implementarmos um tipo que
contenha um tipo que não implementa `Send` ou `Sync`, como ponteiros brutos, e
quisermos marcar esse tipo como `Send` ou `Sync`, precisaremos usar `unsafe`. O
Rust não pode verificar se nosso tipo mantém as garantias de que pode ser
enviado entre threads ou acessado a partir de várias threads com segurança,
portanto precisamos fazer essas verificações manualmente e indicar isso com
`unsafe`.

### Acesso aos campos de uma união

A última ação que funciona apenas com `unsafe` é acessar campos de uma união.
Uma *união* é semelhante a uma `struct`, mas apenas um campo declarado é usado
por vez em determinada instância. As uniões são usadas principalmente para
interagir com uniões em código C. Acessar campos de uma união é inseguro porque
o Rust não pode garantir o tipo dos dados armazenados no momento na instância da
união. Você pode aprender mais sobre uniões na [Rust Reference][unions].

### Uso do Miri para verificar código inseguro

Ao escrever código inseguro, talvez você queira verificar se o que escreveu é de
fato seguro e correto. Uma das melhores maneiras de fazer isso é usar o Miri,
uma ferramenta oficial do Rust para detectar comportamento indefinido. Enquanto
o verificador de empréstimos é uma ferramenta _estática_ que funciona em tempo
de compilação, o Miri é uma ferramenta _dinâmica_ que funciona em tempo de
execução. Ele verifica seu código executando seu programa ou sua suíte de testes
e detectando quando você viola as regras que ele conhece sobre como o Rust deve
funcionar.

Usar o Miri exige uma compilação nightly do Rust (sobre a qual falamos mais no
[Apêndice G: Como o Rust é feito e o “Rust Nightly”][nightly]<!-- ignore -->).
Você pode instalar tanto uma versão nightly do Rust quanto a ferramenta Miri
digitando `rustup
+nightly component add miri`. Isso não muda a versão do Rust que seu projeto
usa, apenas adiciona a ferramenta ao seu sistema para que você possa usá-la
quando quiser. Você pode executar o Miri em um projeto digitando
`cargo +nightly miri run` ou `cargo +nightly miri test`.

Como exemplo de quanto isso pode ser útil, considere o que acontece quando o
executamos na Listagem 20-7.

```console
{{#include ../listings/ch20-advanced-features/listing-20-07/output.txt}}
```

O Miri nos avisa corretamente que estamos convertendo um inteiro em um ponteiro,
o que pode ser um problema, mas não consegue determinar se há um problema porque
não sabe como o ponteiro se originou. Em seguida, o Miri retorna um erro no
ponto em que a Listagem 20-7 tem comportamento indefinido porque temos um
ponteiro pendente. Graças ao Miri, agora sabemos que há risco de comportamento
indefinido e podemos pensar em como tornar o código seguro. Em alguns casos, o
Miri pode até fazer recomendações sobre como corrigir erros.

O Miri não detecta tudo que você pode fazer de errado ao escrever código
inseguro. O Miri é uma ferramenta de análise dinâmica, portanto só detecta
problemas no código que de fato é executado. Isso significa que você precisará
usá-lo em conjunto com boas técnicas de teste para aumentar sua confiança no
código inseguro que escreveu. O Miri também não cobre todas as maneiras
possíveis pelas quais seu código pode violar as garantias de segurança.

Em outras palavras, se o Miri _de fato_ detectar um problema, você sabe que há
um bug, mas o simples fato de o Miri _não_ detectar um bug não significa que não
haja um problema. Ainda assim, ele consegue detectar muita coisa. Experimente
executá-lo nos outros exemplos de código inseguro deste capítulo e veja o que
ele diz!

Você pode aprender mais sobre o Miri em [seu repositório no GitHub][miri].

<!-- Old headings. Do not remove or links may break. -->

<a id="when-to-use-unsafe-code"></a>

### Uso correto de código inseguro

Usar `unsafe` para recorrer a um dos cinco superpoderes que acabamos de discutir
não é errado nem sequer malvisto, mas é mais complicado escrever código `unsafe`
correto porque o compilador não pode ajudar a manter a segurança de memória.
Quando você tem um motivo para usar código `unsafe`, pode fazê-lo, e ter a
anotação explícita `unsafe` facilita localizar a origem dos problemas quando
eles ocorrem. Sempre que escrever código inseguro, você pode usar o Miri para
ter mais confiança de que o código que escreveu respeita as regras do Rust.

Para uma exploração muito mais aprofundada de como trabalhar de forma eficaz com
Rust inseguro, leia o guia oficial do Rust para `unsafe`, [The
Rustonomicon][nomicon].

[dangling-references]: ch04-02-references-and-borrowing.html#dangling-references
[ABI]: ../reference/items/external-blocks.html#abi
[constants]: ch03-01-variables-and-mutability.html#declaring-constants
[send-and-sync]: ch16-04-extensible-concurrency-sync-and-send.html
[the-slice-type]: ch04-03-slices.html#the-slice-type
[unions]: ../reference/items/unions.html
[miri]: https://github.com/rust-lang/miri
[editions]: appendix-05-editions.html
[nightly]: appendix-07-nightly-rust.html
[nomicon]: https://doc.rust-lang.org/nomicon/
