# Tratamento de erros

Erros fazem parte da realidade do software, por isso Rust tem vários recursos
para lidar com situações em que algo dá errado. Em muitos casos, para que seu
código compile, Rust exige que você reconheça a possibilidade de um erro e tome
alguma providência. Essa exigência torna seu programa mais robusto ao garantir
que você descubra os erros e os trate adequadamente antes de colocar o código em
produção!

Rust agrupa os erros em duas grandes categorias: erros recuperáveis e
irrecuperáveis. No caso de um _erro recuperável_, como um erro de _arquivo não
encontrado_, o mais provável é que queiramos apenas informar o problema ao
usuário e tentar a operação novamente. _Erros irrecuperáveis_ são sempre
sintomas de bugs, como tentar acessar uma posição além do fim de um array, por
isso queremos interromper o programa imediatamente.

A maioria das linguagens não distingue esses dois tipos de erro e trata ambos da
mesma maneira, usando mecanismos como exceções. Rust não tem exceções. Em vez
disso, tem o tipo `Result<T, E>` para erros recuperáveis e a macro `panic!`, que
interrompe a execução quando o programa encontra um erro irrecuperável. Este
capítulo aborda primeiro a chamada a `panic!` e depois trata do retorno de
valores de `Result<T, E>`. Além disso, vamos explorar o que levar em conta ao
decidir se devemos tentar nos recuperar de um erro ou interromper a execução.
