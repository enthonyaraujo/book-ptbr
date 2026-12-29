## References and Borrowing

O problema do código com a tupla na Listagem 4-5 é que precisamos devolver a
`String` à função chamadora para ainda podermos usar a `String` depois da
chamada a `calculate_length`, pois a `String` foi movida para
`calculate_length`. Em vez disso, podemos fornecer uma referência ao valor de
`String`. Uma referência se assemelha a um ponteiro por ser um endereço que
podemos seguir para acessar os dados armazenados nesse endereço. Esses dados
pertencem a outra variável. Ao contrário de um ponteiro, uma referência tem a
garantia de apontar para um valor válido de um tipo específico durante toda a
existência dessa referência.

Veja como definir e usar uma função `calculate_length` que recebe como parâmetro
uma referência a um objeto em vez de assumir o ownership do valor:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-07-reference/src/main.rs:all}}
```

</Listing>

Primeiro, observe que todo o código da tupla na declaração da variável e no
valor de retorno da função desapareceu. Segundo, observe que passamos `&s1` para
`calculate_length` e, na definição da função, recebemos `&String` em vez de
`String`. Esses símbolos de E comercial representam referências e permitem que
você faça referência a um valor sem assumir seu ownership. A Figura 4-6 ilustra
esse conceito.

<img alt="Três tabelas: a tabela de s contém apenas um ponteiro para a tabela de s1. A
tabela de s1 contém os dados de s1 na pilha e aponta para os dados da string no
heap." src="img/trpl04-06.svg" class="center" />

<span class="caption">Figura 4-6: Diagrama de uma referência do tipo `&String` chamada `s` apontando
para uma `String` chamada `s1`</span>

> Note: O oposto de criar uma referência com `&` é a _desreferenciação_, feita
> com o operador de desreferenciação, `*`. Veremos alguns usos desse
> operador no Capítulo 8 e discutiremos os detalhes da desreferenciação no
> Capítulo 15.

Vamos examinar mais de perto a chamada da função:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-07-reference/src/main.rs:here}}
```

A sintaxe `&s1` permite criar uma referência que _se refere_ ao valor de `s1`,
mas não é proprietária dele. Como a referência não é proprietária do valor, o
valor para o qual ela aponta não será descartado quando a referência deixar de
ser usada.

Da mesma forma, a assinatura da função usa `&` para indicar que o tipo do
parâmetro `s` é uma referência. Vamos acrescentar algumas anotações
explicativas:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-08-reference-with-annotations/src/main.rs:here}}
```

O escopo em que a variável `s` é válida é igual ao de qualquer parâmetro de
função, mas o valor para o qual a referência aponta não é descartado quando `s`
deixa de ser usada, porque `s` não tem o ownership desse valor. Quando as
funções têm como parâmetros referências em vez dos valores em si, não precisamos
retornar os valores para devolver o ownership, pois nunca o tivemos.

Chamamos a ação de criar uma referência de _empréstimo_. Como na vida real, se
uma pessoa é dona de algo, você pode pedir esse algo emprestado a ela. Quando
terminar de usá-lo, terá de devolvê-lo. Ele não pertence a você.

Então, o que acontece se tentarmos modificar algo que tomamos emprestado?
Experimente o código da Listagem 4-6. Já adiantamos: não funciona!

<Listing number="4-6" file-name="src/main.rs" caption="Tentativa de modificar um valor emprestado">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-06/src/main.rs}}
```

</Listing>

Veja o erro:

```console
{{#include ../listings/ch04-understanding-ownership/listing-04-06/output.txt}}
```

Assim como as variáveis, as referências são imutáveis por padrão. Não podemos
modificar algo para o qual temos uma referência.

### Referências mutáveis

Podemos corrigir o código da Listagem 4-6 para permitir a modificação de um
valor emprestado com apenas alguns pequenos ajustes para usar, em seu lugar, uma
_referência mutável_:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-09-fixes-listing-04-06/src/main.rs}}
```

</Listing>

Primeiro, alteramos `s` para que seja `mut`. Depois, criamos uma referência
mutável com `&mut s` onde chamamos a função `change` e atualizamos a assinatura
da função para aceitar uma referência mutável com `some_string: &mut String`.
Isso deixa bem claro que a função `change` modificará o valor que tomar
emprestado.

As referências mutáveis têm uma grande restrição: se você tiver uma referência
mutável a um valor, não poderá ter nenhuma outra referência a esse valor. Este
código que tenta criar duas referências mutáveis a `s` falhará:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-10-multiple-mut-not-allowed/src/main.rs:here}}
```

</Listing>

Veja o erro:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-10-multiple-mut-not-allowed/output.txt}}
```

Esse erro diz que o código é inválido porque não podemos tomar `s` emprestada de
forma mutável mais de uma vez ao mesmo tempo. O primeiro empréstimo mutável está
em `r1` e precisa durar até seu uso em `println!`, mas, entre a criação dessa
referência mutável e seu uso, tentamos criar em `r2` outra referência mutável
que toma emprestados os mesmos dados que `r1`.

A restrição que impede várias referências mutáveis aos mesmos dados ao mesmo
tempo permite a mutação, mas de forma muito controlada. É algo que causa
dificuldades aos novos Rustaceans porque a maioria das linguagens permite fazer
alterações sempre que você quiser. A vantagem dessa restrição é que o Rust pode
impedir corridas de dados em tempo de compilação. Uma _corrida de dados_ é
semelhante a uma condição de corrida e acontece quando ocorrem estes três
comportamentos:

- Dois ou mais ponteiros acessam os mesmos dados ao mesmo tempo.
- Pelo menos um dos ponteiros é usado para escrever nos dados.
- Nenhum mecanismo está sendo usado para sincronizar o acesso aos dados.

Corridas de dados causam comportamento indefinido e podem ser difíceis de
diagnosticar e corrigir quando se tenta rastreá-las em tempo de execução. O Rust
evita esse problema recusando-se a compilar código com corridas de dados!

Como sempre, podemos usar chaves para criar um novo escopo, permitindo várias
referências mutáveis, desde que não sejam _simultâneas_:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-11-muts-in-separate-scopes/src/main.rs:here}}
```

O Rust impõe uma regra semelhante para a combinação de referências mutáveis e
imutáveis. Este código resulta em um erro:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-12-immutable-and-mutable-not-allowed/src/main.rs:here}}
```

Veja o erro:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-12-immutable-and-mutable-not-allowed/output.txt}}
```

Ufa! _Também_ não podemos ter uma referência mutável enquanto tivermos uma
referência imutável ao mesmo valor.

Quem usa uma referência imutável não espera que o valor mude de repente enquanto
a utiliza! No entanto, são permitidas várias referências imutáveis porque quem
está apenas lendo os dados não tem como afetar a leitura desses dados por outra
pessoa.

Observe que o escopo de uma referência começa no ponto em que ela é introduzida
e se estende até a última vez em que é usada. Por exemplo, este código compilará
porque o último uso das referências imutáveis ocorre em `println!`, antes da
introdução da referência mutável:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-13-reference-scope-ends/src/main.rs:here}}
```

Os escopos das referências imutáveis `r1` e `r2` terminam após o `println!` em
que elas são usadas pela última vez, antes da criação da referência mutável
`r3`. Esses escopos não se sobrepõem, por isso esse código é permitido: o
compilador consegue identificar que a referência deixa de ser usada em um ponto
anterior ao fim do escopo.

Embora os erros de empréstimo possam ser frustrantes às vezes, lembre-se de que
o compilador do Rust está apontando um possível erro logo no início (em tempo de
compilação em vez de em tempo de execução) e mostrando exatamente onde está o
problema. Assim, você não precisa investigar por que seus dados não são o que
imaginava.

### Dangling References

Em linguagens com ponteiros, é fácil criar por engano um _ponteiro pendente_ —
um ponteiro que faz referência a um local da memória que pode ter sido atribuído
a outra pessoa — ao liberar uma área da memória e manter um ponteiro para ela.
Em Rust, por outro lado, o compilador garante que as referências nunca estarão
pendentes: se você tiver uma referência a certos dados, o compilador garantirá
que os dados não saiam de escopo antes da referência a eles.

Vamos tentar criar uma referência pendente para ver como o Rust impede sua
criação com um erro em tempo de compilação:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-14-dangling-reference/src/main.rs}}
```

</Listing>

Veja o erro:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-14-dangling-reference/output.txt}}
```

Essa mensagem de erro se refere a um recurso que ainda não abordamos: os
lifetimes. Discutiremos os lifetimes em detalhes no Capítulo 10. Mas, se você
desconsiderar os trechos sobre lifetimes, a mensagem contém a chave para
entender por que esse código é problemático:

```text
this function's return type contains a borrowed value, but there is no value
for it to be borrowed from
```

Vamos examinar mais de perto o que acontece exatamente em cada etapa do código
de `dangle`:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-15-dangling-reference-annotated/src/main.rs:here}}
```

</Listing>

Como `s` é criada dentro de `dangle`, quando o código de `dangle` terminar, a
memória de `s` será liberada. Mas tentamos retornar uma referência a ela. Isso
significa que a referência apontaria para uma `String` inválida. Isso não é nada
bom! O Rust não nos deixará fazer isso.

A solução aqui é retornar a `String` diretamente:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-16-no-dangle/src/main.rs:here}}
```

Isso funciona sem problemas. O ownership é transferido para fora da função e
nenhuma memória é liberada.

### As regras das referências

Vamos recapitular o que discutimos sobre referências:

- A qualquer momento, você pode ter _ou_ uma referência mutável _ou_ qualquer
  número de referências imutáveis.
- As referências devem ser sempre válidas.

A seguir, examinaremos outro tipo de referência: os slices.
