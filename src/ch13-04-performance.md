<!-- Old headings. Do not remove or links may break. -->

<a id="comparing-performance-loops-vs-iterators"></a>

## Desempenho de laços e iteradores

Para decidir se deve usar laços ou iteradores, você precisa saber qual
implementação é mais rápida: a versão da função `search` com um laço `for`
explícito ou a versão com iteradores.

Executamos um benchmark carregando todo o conteúdo de _The Adventures of
Sherlock Holmes_, de Sir Arthur Conan Doyle, em uma `String` e procurando a
palavra _the_ no conteúdo. Veja os resultados do benchmark para a versão de
`search` que usa o laço `for` e para a versão que usa iteradores:

```text
test bench_search_for  ... bench:  19,620,300 ns/iter (+/- 915,700)
test bench_search_iter ... bench:  19,234,900 ns/iter (+/- 657,200)
```

As duas implementações têm desempenho semelhante! Não explicaremos o código do
benchmark aqui porque o objetivo não é provar que as duas versões são
equivalentes, mas ter uma ideia geral de como essas duas implementações se
comparam em termos de desempenho.

Para um benchmark mais abrangente, você deve fazer verificações usando vários
textos de tamanhos diferentes como `contents`, palavras diferentes e de
comprimentos diferentes como `query` e todo tipo de outras variações. A questão
é que os iteradores, embora sejam uma abstração de alto nível, são compilados
para praticamente o mesmo código que seria gerado se você mesmo tivesse escrito
o código de nível mais baixo. Os iteradores são uma das _abstrações de custo
zero_ do Rust, o que significa que o uso da abstração não impõe nenhum custo
adicional em tempo de execução. Isso é análogo à maneira como Bjarne Stroustrup,
criador e implementador original de C++, define o custo adicional zero em sua
palestra principal “Foundations of C++” na ETAPS de 2012:

> Em geral, as implementações de C++ obedecem ao princípio do custo adicional
> zero: você não paga pelo que não usa. E mais: o que você usa, não conseguiria
> programar melhor à mão.

Em muitos casos, o código Rust que usa iteradores é compilado para o mesmo
código assembly que você escreveria à mão. Otimizações como o desenrolamento de
laços e a eliminação da verificação de limites no acesso a arrays são aplicadas
e tornam o código resultante extremamente eficiente. Agora que você sabe disso,
pode usar iteradores e closures sem medo! Eles fazem o código parecer de nível
mais alto sem impor uma penalidade de desempenho em tempo de execução por isso.

## Resumo

Closures e iteradores são recursos do Rust inspirados em ideias das linguagens
de programação funcional. Contribuem para a capacidade do Rust de expressar com
clareza ideias de alto nível com o desempenho de código de baixo nível. As
implementações de closures e iteradores são tais que o desempenho em tempo de
execução não é afetado. Isso faz parte do objetivo do Rust de buscar oferecer
abstrações de custo zero.

Agora que melhoramos a expressividade do nosso projeto de E/S, vamos examinar
mais alguns recursos de `cargo` que nos ajudarão a compartilhar o projeto com o
mundo.
