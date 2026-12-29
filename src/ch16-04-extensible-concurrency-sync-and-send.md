<!-- Old headings. Do not remove or links may break. -->

<a id="extensible-concurrency-with-the-sync-and-send-traits"></a>
<a id="extensible-concurrency-with-the-send-and-sync-traits"></a>

## Concorrência extensível com `Send` e `Sync`

Curiosamente, quase todos os recursos de concorrência de que falamos até agora
neste capítulo fazem parte da biblioteca padrão, e não da linguagem. Suas opções
para lidar com a concorrência não se limitam à linguagem ou à biblioteca padrão.
Você pode escrever seus próprios recursos de concorrência ou usar os que outras
pessoas escreveram.

No entanto, entre os principais conceitos de concorrência incorporados à
linguagem em vez de à biblioteca padrão estão as traits de `std::marker`
chamadas `Send` e `Sync`.

<!-- Old headings. Do not remove or links may break. -->

<a id="allowing-transference-of-ownership-between-threads-with-send"></a>

### Transferência de ownership entre threads

A trait marcadora `Send` indica que o ownership dos valores do tipo que
implementa `Send` pode ser transferido entre threads. Quase todo tipo do Rust
implementa `Send`, mas há algumas exceções, entre elas `Rc<T>`. Esse tipo não
pode implementar `Send` porque, se você clonasse um valor de `Rc<T>` e tentasse
transferir o ownership do clone para outra thread, ambas as threads poderiam
atualizar a contagem de referências ao mesmo tempo. Por esse motivo, `Rc<T>` é
implementado para uso em situações com uma única thread em que você não quer
pagar o custo de desempenho da segurança no uso de várias threads.

Portanto, o sistema de tipos e os limites de traits do Rust garantem que você
nunca envie acidentalmente um valor de `Rc<T>` entre threads de forma insegura.
Quando tentamos fazer isso na Listagem 16-14, recebemos o erro
`` the trait `Send` is not implemented
for `Rc<Mutex<i32>>` ``. Quando trocamos para `Arc<T>`, que de fato implementa
`Send`, o código compilou.

Qualquer tipo composto inteiramente de tipos `Send` também é marcado
automaticamente como `Send`. Quase todos os tipos primitivos são `Send`, exceto
os ponteiros brutos, que discutiremos no Capítulo 20.

<!-- Old headings. Do not remove or links may break. -->

<a id="allowing-access-from-multiple-threads-with-sync"></a>

### Acesso a partir de várias threads

A trait marcadora `Sync` indica que é seguro fazer referência ao tipo que
implementa `Sync` a partir de várias threads. Em outras palavras, qualquer tipo
`T` implementa `Sync` se `&T` (uma referência imutável a `T`) implementar
`Send`, o que significa que a referência pode ser enviada com segurança para
outra thread. De forma semelhante ao que ocorre com `Send`, todos os tipos
primitivos implementam `Sync`, e os tipos compostos inteiramente de tipos que
implementam `Sync` também implementam `Sync`.

O ponteiro inteligente `Rc<T>` também não implementa `Sync` pelos mesmos motivos
pelos quais não implementa `Send`. O tipo `RefCell<T>` (de que falamos no
Capítulo 15) e a família de tipos `Cell<T>` relacionados não implementam `Sync`.
A implementação da verificação de empréstimos que `RefCell<T>` faz em tempo de
execução não é segura para uso com várias threads. O ponteiro inteligente
`Mutex<T>` implementa `Sync` e pode ser usado para compartilhar o acesso com
várias threads, como vimos em [“Acesso compartilhado a
`Mutex<T>`”][shared-access]<!-- ignore -->.

### Implementar `Send` e `Sync` manualmente é inseguro

Como tipos compostos inteiramente de outros tipos que implementam as traits
`Send` e `Sync` também implementam automaticamente `Send` e `Sync`, não
precisamos implementar essas traits manualmente. Como são traits marcadoras,
elas nem sequer têm métodos para implementar. Sua utilidade é apenas impor
invariantes relacionados à concorrência.

Implementar essas traits manualmente envolve escrever código Rust inseguro.
Falaremos sobre o uso de código Rust inseguro no Capítulo 20. Por enquanto, a
informação importante é que construir novos tipos concorrentes que não sejam
compostos de partes `Send` e `Sync` exige reflexão cuidadosa para manter as
garantias de segurança. [“The Rustonomicon”][nomicon] traz mais informações
sobre essas garantias e como mantê-las.

## Resumo

Essa não é a última vez que você verá concorrência neste livro. O próximo
capítulo se concentra na programação assíncrona, e o projeto do Capítulo 21
usará os conceitos deste capítulo em uma situação mais realista do que os
exemplos menores discutidos aqui.

Como mencionamos antes, uma vez que muito pouco da maneira como o Rust lida com
a concorrência faz parte da linguagem, muitas soluções de concorrência são
implementadas como crates. Eles evoluem mais rapidamente do que a biblioteca
padrão, por isso não deixe de pesquisar na internet os crates mais atuais e
avançados para usar em situações com várias threads.

A biblioteca padrão do Rust fornece canais para passagem de mensagens e tipos de
ponteiros inteligentes, como `Mutex<T>` e `Arc<T>`, seguros para uso em
contextos de concorrência. O sistema de tipos e o verificador de empréstimos
garantem que o código que usa essas soluções não acabe com condições de corrida
de dados nem referências inválidas. Assim que conseguir compilar seu código,
você pode ficar tranquilo, pois ele será executado sem problemas em várias
threads, sem os tipos de bugs difíceis de localizar que são comuns em outras
linguagens. A programação concorrente já não é um conceito a temer. Vá em frente
e torne seus programas concorrentes, sem medo!

[shared-access]: ch16-03-shared-state.html#shared-access-to-mutext
[nomicon]: ../nomicon/index.html
