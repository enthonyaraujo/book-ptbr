# Recursos de linguagens funcionais: iteradores e closures

O projeto do Rust se inspirou em muitas linguagens e técnicas existentes, e uma
influência significativa é a _programação funcional_. Programar em estilo
funcional muitas vezes inclui usar funções como valores, passando-as como
argumentos, retornando-as de outras funções, atribuindo-as a variáveis para
execução posterior e assim por diante.

Neste capítulo, não entraremos no debate sobre o que é ou não programação
funcional. Em vez disso, discutiremos alguns recursos do Rust semelhantes a
recursos encontrados em muitas linguagens frequentemente chamadas de funcionais.

Mais especificamente, abordaremos:

- _Closures_, construções semelhantes a funções que você pode armazenar em uma
  variável
- _Iteradores_, uma maneira de processar uma série de elementos
- Como usar closures e iteradores para melhorar o projeto de E/S do Capítulo 12
- O desempenho de closures e iteradores (já adiantamos que são mais rápidos do
  que você imagina!)

Já abordamos alguns outros recursos do Rust, como a correspondência de padrões e
os enums, que também são influenciados pelo estilo funcional. Como dominar
closures e iteradores é uma parte importante da escrita de código Rust rápido e
idiomático, dedicaremos este capítulo inteiro a eles.
