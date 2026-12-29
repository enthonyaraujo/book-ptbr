## To `panic!` or Not to `panic!`

Então, como decidir quando chamar `panic!` e quando retornar `Result`? Quando o
código entra em pânico, não há como se recuperar. Você poderia chamar `panic!`
para qualquer situação de erro, haja ou não uma forma de recuperação, mas, nesse
caso, estaria decidindo em nome do código que fez a chamada que a situação é
irrecuperável. Ao optar por retornar um valor de `Result`, você dá opções ao
código que faz a chamada. Ele pode optar por tentar se recuperar de uma maneira
adequada à sua situação ou decidir que, nesse caso, um valor `Err` é
irrecuperável e, portanto, chamar `panic!` e transformar seu erro recuperável em
um erro irrecuperável. Assim, retornar `Result` é uma boa escolha padrão ao
definir uma função que pode falhar.

Em situações como exemplos, protótipos e testes, é mais apropriado escrever
código que entre em pânico em vez de retornar um `Result`. Vamos explorar o
motivo e depois discutir situações em que o compilador não consegue perceber que
é impossível ocorrer uma falha, mas você, como ser humano, consegue.
Concluiremos o capítulo com algumas orientações gerais sobre como decidir se
devemos provocar um pânico no código de uma biblioteca.

### Exemplos, código de protótipos e testes

Ao escrever um exemplo para ilustrar algum conceito, incluir também um código
robusto de tratamento de erros pode tornar o exemplo menos claro. Em exemplos,
entende-se que uma chamada a um método como `unwrap`, que pode entrar em pânico,
serve para marcar o lugar em que você trataria os erros da maneira desejada na
sua aplicação, o que pode variar de acordo com o que o restante do código
estiver fazendo.

De modo semelhante, os métodos `unwrap` e `expect` são muito práticos quando
você está criando um protótipo e ainda não está pronto para decidir como tratar
os erros. Eles deixam marcas claras no código para quando você estiver pronto
para tornar o programa mais robusto.

Se uma chamada de método falhar em um teste, você vai querer que o teste inteiro
falhe, mesmo que esse método não seja a funcionalidade em teste. Como é por meio
de `panic!` que se registra a falha de um teste, uma chamada a `unwrap` ou
`expect` é exatamente o que deve acontecer.

<!-- Old headings. Do not remove or links may break. -->

<a id="cases-in-which-you-have-more-information-than-the-compiler"></a>

### Quando você tem mais informações que o compilador

Também seria apropriado chamar `expect` quando houver alguma outra lógica que
garanta que o `Result` terá um valor `Ok`, mas que o compilador não consiga
entender. Você ainda terá um valor de `Result` que precisa tratar. Qualquer que
seja a operação que estiver chamando, ainda haverá a possibilidade de falha no
caso geral, embora isso seja logicamente impossível na sua situação específica.
Se você puder garantir, inspecionando o código manualmente, que nunca terá uma
variante `Err`, é perfeitamente aceitável chamar `expect` e documentar no texto
do argumento o motivo pelo qual acredita que nunca terá uma variante `Err`. Veja
um exemplo:

```rust
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-08-unwrap-that-cant-fail/src/main.rs:here}}
```

Estamos criando uma instância de `IpAddr` analisando uma string fixa no código.
Podemos ver que `127.0.0.1` é um endereço IP válido, portanto é aceitável usar
`expect` aqui. No entanto, ter uma string válida e fixa no código não altera o
tipo de retorno do método `parse`. Ainda recebemos um valor de `Result`, e o
compilador ainda nos obrigará a tratar o `Result` como se a variante `Err` fosse
uma possibilidade, porque o compilador não é inteligente o bastante para
perceber que essa string é sempre um endereço IP válido. Se a string do endereço
IP viesse de um usuário em vez de estar fixa no programa e, portanto, _houvesse_
a possibilidade de falha, certamente iríamos querer tratar o `Result` de forma
mais robusta. Mencionar a premissa de que esse endereço IP está fixo no código
nos lembrará de substituir `expect` por um código de tratamento de erros melhor
se, no futuro, precisarmos obter o endereço IP de outra fonte.

### Guidelines for Error Handling

É aconselhável fazer seu código entrar em pânico quando houver a possibilidade
de ele acabar em um estado inválido. Nesse contexto, um _estado inválido_ ocorre
quando alguma premissa, garantia, contrato ou invariante é violado, como quando
são passados ao código valores inválidos, contraditórios ou ausentes, e também
se verifica uma ou mais das condições a seguir:

- O estado inválido é algo inesperado, em vez de algo que provavelmente ocorrerá
  de vez em quando, como um usuário inserir dados no formato errado.
- A partir desse ponto, seu código precisa poder contar com a ausência desse
  estado inválido, em vez de verificar a cada passo se o problema existe.
- Não há uma boa forma de codificar essa informação nos tipos que você usa.
  Veremos um exemplo do que queremos dizer em [“Codificação de estados e
  comportamento como tipos”][encoding]<!-- ignore --> no Capítulo 18.

Se alguém chamar seu código e passar valores que não fazem sentido, o melhor é
retornar um erro, se possível, para que o usuário da biblioteca possa decidir o
que fazer nesse caso. No entanto, nos casos em que continuar poderia ser
inseguro ou prejudicial, a melhor opção talvez seja chamar `panic!` e alertar a
pessoa que está usando sua biblioteca sobre o bug no código dela para que possa
corrigi-lo durante o desenvolvimento. Da mesma forma, `panic!` costuma ser
apropriado se você estiver chamando código externo que está fora do seu controle
e retorna um estado inválido que você não tem como corrigir.

No entanto, quando a falha é esperada, é mais apropriado retornar um `Result` do
que fazer uma chamada a `panic!`. Alguns exemplos são um analisador que recebe
dados malformados ou uma requisição HTTP que retorna um status indicando que
você atingiu um limite de requisições por intervalo de tempo. Nesses casos,
retornar um `Result` indica que a falha é uma possibilidade prevista e que o
código que fez a chamada precisa decidir como tratá-la.

Quando seu código realiza uma operação que poderia colocar um usuário em risco
se fosse chamada com valores inválidos, ele deve primeiro verificar se os
valores são válidos e entrar em pânico se não forem. Isso se deve principalmente
a questões de segurança. Tentar operar sobre dados inválidos pode expor o código
a vulnerabilidades. Esse é o principal motivo pelo qual a biblioteca padrão
chama `panic!` se você tenta acessar a memória fora dos limites. Tentar acessar
memória que não pertence à estrutura de dados atual é um problema de segurança
comum. Muitas vezes, as funções têm _contratos_. Seu comportamento só é
garantido se as entradas atenderem a determinados requisitos. Entrar em pânico
quando o contrato é violado faz sentido porque uma violação de contrato sempre
indica um bug no código que faz a chamada, e esse não é um tipo de erro que você
queira obrigar esse código a tratar explicitamente. Na verdade, não há uma
maneira razoável de o código que faz a chamada se recuperar. Os _programadores_
que fazem a chamada precisam corrigir o código. Os contratos de uma função,
especialmente quando uma violação causa um pânico, devem ser explicados na
documentação da API da função.

No entanto, ter muitas verificações de erros em todas as funções seria verboso e
incômodo. Felizmente, você pode usar o sistema de tipos de Rust (e, portanto, a
verificação de tipos feita pelo compilador) para fazer muitas das verificações
por você. Se sua função tem como parâmetro um tipo específico, você pode
prosseguir com a lógica do código sabendo que o compilador já garantiu que o
valor é válido. Por exemplo, se você tem um tipo em vez de um `Option`, o
programa espera ter _algo_ em vez de _nada_. Assim, seu código não precisa
tratar dois casos para as variantes `Some` e `None`. Haverá apenas um caso, em
que é certo que há um valor. Um código que tente não passar nada para a função
nem sequer compilará, portanto a função não precisa verificar esse caso em tempo
de execução. Outro exemplo é o uso de um tipo inteiro sem sinal como `u32`, que
garante que o parâmetro nunca seja negativo.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-custom-types-for-validation"></a>

### Tipos personalizados para validação

Vamos levar um pouco mais adiante a ideia de usar o sistema de tipos de Rust
para garantir que temos um valor válido e examinar a criação de um tipo
personalizado para validação. Lembre-se do jogo de adivinhação do Capítulo 2, em
que nosso código pedia ao usuário que adivinhasse um número entre 1 e 100. Nunca
verificamos se o palpite do usuário estava entre esses números antes de
compará-lo com nosso número secreto. Só verificamos se o palpite era positivo.
Nesse caso, as consequências não eram muito graves. Nossa saída “Too high” ou
“Too low” ainda estaria correta. Mas seria uma melhoria útil orientar o usuário
a dar palpites válidos e ter comportamentos diferentes para quando ele desse um
palpite fora do intervalo e quando digitasse, por exemplo, letras.

Uma maneira de fazer isso seria interpretar o palpite como um `i32` em vez de
apenas um `u32` para admitir números potencialmente negativos e depois adicionar
uma verificação para saber se o número está no intervalo, assim:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-09-guess-out-of-range/src/main.rs:here}}
```

</Listing>

A expressão `if` verifica se nosso valor está fora do intervalo, informa o
usuário sobre o problema e chama `continue` para iniciar a próxima iteração do
laço e pedir outro palpite. Depois da expressão `if`, podemos prosseguir com as
comparações entre `guess` e o número secreto sabendo que `guess` está entre 1 e 100.

No entanto, essa solução não é ideal. Se fosse absolutamente essencial que o
programa operasse apenas sobre valores entre 1 e 100 e houvesse muitas funções
com esse requisito, ter uma verificação como essa em todas as funções seria
tedioso (e poderia afetar o desempenho).

Em vez disso, podemos criar um novo tipo em um módulo dedicado e colocar as
validações em uma função que crie uma instância do tipo, em vez de repetir as
validações por toda parte. Dessa forma, as funções podem usar o novo tipo em
suas assinaturas com segurança e confiar nos valores que recebem. A Listagem
9-13 mostra uma maneira de definir um tipo `Guess` que só criará uma instância
de `Guess` se a função `new` receber um valor entre 1 e 100.

<Listing number="9-13" caption="Um tipo `Guess` que só permite prosseguir com valores entre 1 e 100" file-name="src/guessing_game.rs">

```rust
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-13/src/guessing_game.rs}}
```

</Listing>

Observe que esse código em *src/guessing_game.rs* depende da adição de uma
declaração de módulo `mod guessing_game;` em *src/lib.rs* que não mostramos
aqui. No arquivo desse novo módulo, definimos uma struct chamada `Guess` que tem
um campo chamado `value` que contém um `i32`. É ali que o número será
armazenado.

Em seguida, implementamos uma função associada chamada `new` em `Guess` que cria
instâncias de valores de `Guess`. A função `new` é definida com um parâmetro
chamado `value` do tipo `i32` e retorna um `Guess`. O código no corpo da função
`new` testa `value` para garantir que esteja entre 1 e 100. Se `value` não
passar nesse teste, fazemos uma chamada a `panic!`, que alertará o programador
que está escrevendo o código que faz a chamada de que há um bug que ele precisa
corrigir, porque criar um `Guess` com um `value` fora desse intervalo violaria o
contrato em que `Guess::new` se baseia. As condições em que `Guess::new` pode
entrar em pânico devem ser discutidas na documentação de sua API pública. No
Capítulo 14, veremos as convenções para indicar a possibilidade de um `panic!`
na documentação da API que você criar. Se `value` passar no teste, criaremos um
novo `Guess` com o campo `value` definido como o parâmetro `value` e
retornaremos o `Guess`.

Em seguida, implementamos um método chamado `value` que toma `self` emprestado,
não tem outros parâmetros e retorna um `i32`. Às vezes, esse tipo de método é
chamado de _getter_ porque sua finalidade é obter algum dado de seus campos e
retorná-lo. Esse método público é necessário porque o campo `value` da struct
`Guess` é privado. É importante que o campo `value` seja privado para que o
código que usa a struct `Guess` não possa definir `value` diretamente. O código
fora do módulo `guessing_game` _deve_ usar a função `Guess::new` para criar uma
instância de `Guess`, garantindo assim que não haja como um `Guess` ter um
`value` que não tenha sido verificado pelas condições da função `Guess::new`.

Uma função que tenha um parâmetro restrito a números entre 1 e 100 ou retorne
apenas números nesse intervalo poderia então declarar na assinatura que recebe
ou retorna um `Guess` em vez de um `i32` e não precisaria fazer nenhuma
verificação adicional no corpo.

## Resumo

Os recursos de tratamento de erros de Rust foram projetados para ajudar você a
escrever código mais robusto. A macro `panic!` sinaliza que seu programa está em
um estado com o qual não consegue lidar e permite instruir o processo a parar em
vez de tentar prosseguir com valores inválidos ou incorretos. O enum `Result`
usa o sistema de tipos de Rust para indicar que as operações podem falhar de uma
forma da qual seu código pode se recuperar. Você pode usar `Result` para
informar ao código que chama o seu que ele também precisa lidar com a
possibilidade de sucesso ou falha. Usar `panic!` e `Result` nas situações
apropriadas tornará seu código mais confiável diante dos problemas inevitáveis.

Agora que você viu maneiras úteis pelas quais a biblioteca padrão usa genéricos
com os enums `Option` e `Result`, vamos falar de como os genéricos funcionam e
como você pode usá-los no seu código.

[encoding]: ch18-03-oo-design-patterns.html#encoding-states-and-behavior-as-types
