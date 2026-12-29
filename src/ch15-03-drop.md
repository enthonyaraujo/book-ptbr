## Execução de código na liberação de recursos com a trait `Drop`

A segunda trait importante para o padrão de ponteiro inteligente é `Drop`, que
permite personalizar o que acontece quando um valor está prestes a sair de
escopo. Você pode fornecer uma implementação da trait `Drop` para qualquer tipo
e usar esse código para liberar recursos como arquivos ou conexões de rede.

Estamos apresentando `Drop` no contexto dos ponteiros inteligentes porque a
funcionalidade da trait `Drop` quase sempre é usada ao implementar um ponteiro
inteligente. Por exemplo, quando um `Box<T>` é descartado, ele desaloca o espaço
no heap para o qual o box aponta.

Em algumas linguagens, para certos tipos, o programador precisa chamar código
para liberar memória ou recursos toda vez que termina de usar uma instância
desses tipos. Exemplos incluem identificadores de arquivos, sockets e locks. Se
o programador se esquecer, o sistema pode ficar sobrecarregado e parar de
funcionar. Em Rust, você pode especificar que determinado trecho de código seja
executado sempre que um valor sair de escopo, e o compilador inserirá esse
código automaticamente. Assim, você não precisa ter o cuidado de colocar código
de liberação de recursos em todos os lugares do programa em que se termina de
usar uma instância de determinado tipo e, ainda assim, não haverá vazamento de
recursos!

Para especificar o código a executar quando um valor sai de escopo, você
implementa a trait `Drop`. A trait `Drop` exige a implementação de um método
chamado `drop` que recebe uma referência mutável a `self`. Para ver quando o
Rust chama `drop`, por enquanto vamos implementar `drop` com instruções
`println!`.

A Listagem 15-14 mostra uma struct `CustomSmartPointer` cuja única
funcionalidade personalizada é imprimir `Dropping CustomSmartPointer!` quando a
instância sai de escopo, para mostrar quando o Rust executa o método `drop`.

<Listing number="15-14" file-name="src/main.rs" caption="Uma struct `CustomSmartPointer` que implementa a trait `Drop`, na qual colocaríamos nosso código de liberação de recursos">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-14/src/main.rs}}
```

</Listing>

A trait `Drop` está incluída no prelúdio, por isso não precisamos trazê-la para
o escopo. Implementamos a trait `Drop` em `CustomSmartPointer` e fornecemos uma
implementação do método `drop` que chama `println!`. O corpo do método `drop` é
onde você colocaria qualquer lógica que quisesse executar quando uma instância
do seu tipo saísse de escopo. Aqui, imprimimos um texto para demonstrar
visualmente quando o Rust chamará `drop`.

Em `main`, criamos duas instâncias de `CustomSmartPointer` e depois imprimimos
`CustomSmartPointers created`. No fim de `main`, nossas instâncias de
`CustomSmartPointer` sairão de escopo e o Rust chamará o código que colocamos no
método `drop`, imprimindo nossa mensagem final. Observe que não precisamos
chamar o método `drop` explicitamente.

Quando executarmos esse programa, veremos a seguinte saída:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-14/output.txt}}
```

O Rust chamou `drop` automaticamente por nós quando as instâncias saíram de
escopo, chamando o código que especificamos. As variáveis são descartadas na
ordem inversa à de sua criação, por isso `d` foi descartada antes de `c`. O
objetivo desse exemplo é dar a você uma indicação visual de como funciona o
método `drop`. Normalmente, você especificaria o código de liberação de recursos
que seu tipo precisa executar em vez de uma mensagem para imprimir.

<!-- Old headings. Do not remove or links may break. -->

<a id="dropping-a-value-early-with-std-mem-drop"></a>

Infelizmente, não é simples desabilitar a funcionalidade automática de `drop`.
Em geral, não é necessário desabilitar `drop`. A razão de ser da trait `Drop` é
justamente que tudo seja feito automaticamente. Às vezes, porém, você pode
querer liberar um valor antecipadamente. Um exemplo é o uso de ponteiros
inteligentes que gerenciam locks. Talvez você queira forçar a execução do método
`drop` que libera o lock para que outro código no mesmo escopo possa adquiri-lo.
O Rust não permite chamar manualmente o método da trait `Drop` chamado `drop`.
Em vez disso, você precisa chamar a função `std::mem::drop` fornecida pela
biblioteca padrão se quiser forçar o descarte de um valor antes do fim de seu
escopo.

Tentar chamar manualmente o método da trait `Drop` chamado `drop` modificando a
função `main` da Listagem 15-14 não funcionará, como mostra a Listagem 15-15.

<Listing number="15-15" file-name="src/main.rs" caption="Tentativa de chamar manualmente o método `drop` da trait `Drop` para liberar recursos antecipadamente">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-15/src/main.rs:here}}
```

</Listing>

Quando tentarmos compilar esse código, receberemos este erro:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-15/output.txt}}
```

Essa mensagem de erro diz que não podemos chamar `drop` explicitamente. A
mensagem de erro usa o termo _destrutor_, que é o termo geral em programação
para uma função que libera os recursos de uma instância. Um _destrutor_ é
análogo a um _construtor_, que cria uma instância. A função `drop` em Rust é um
destrutor específico.

O Rust não nos deixa chamar `drop` explicitamente porque ainda chamaria `drop`
automaticamente no valor ao fim de `main`. Isso causaria um erro de dupla
liberação porque o Rust estaria tentando liberar o mesmo valor duas vezes.

Não podemos desabilitar a inserção automática de `drop` quando um valor sai de
escopo e não podemos chamar o método `drop` explicitamente. Portanto, se
precisarmos forçar a liberação antecipada de um valor, usamos a função
`std::mem::drop`.

A função `std::mem::drop` é diferente do método `drop` da trait `Drop`. Nós a
chamamos passando como argumento o valor cujo descarte queremos forçar. A função
está no prelúdio, por isso podemos modificar `main` na Listagem 15-15 para
chamar a função `drop`, como mostra a Listagem 15-16.

<Listing number="15-16" file-name="src/main.rs" caption="Chamada a `std::mem::drop` para descartar explicitamente um valor antes que ele saia de escopo">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-16/src/main.rs:here}}
```

</Listing>

A execução desse código imprimirá o seguinte:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-16/output.txt}}
```

O texto ``Dropping CustomSmartPointer with data `some data`!`` é impresso entre
os textos `CustomSmartPointer created` e `CustomSmartPointer dropped before
the end of main`, mostrando que o código do método `drop` é chamado para
descartar `c` nesse ponto.

Você pode usar o código especificado em uma implementação da trait `Drop` de
muitas maneiras para tornar a liberação de recursos conveniente e segura. Por
exemplo, poderia usá-lo para criar seu próprio alocador de memória! Com a trait
`Drop` e o sistema de ownership do Rust, você não precisa se lembrar de liberar
os recursos, porque o Rust faz isso automaticamente.

Você também não precisa se preocupar com problemas decorrentes da liberação
acidental de valores ainda em uso. O sistema de ownership que garante que as
referências sejam sempre válidas também garante que `drop` seja chamado uma
única vez quando o valor já não estiver sendo usado.

Agora que examinamos `Box<T>` e algumas das características dos ponteiros
inteligentes, vamos ver outros ponteiros inteligentes definidos na biblioteca
padrão.
