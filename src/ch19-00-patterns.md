# Padrões e correspondência

Os padrões são uma sintaxe especial do Rust para verificar a correspondência com
a estrutura de tipos, tanto complexos quanto simples. Usar padrões em conjunto
com expressões `match` e outras construções dá a você mais controle sobre o
fluxo de execução de um programa. Um padrão consiste em alguma combinação dos
seguintes elementos:

- Literais
- Arrays, enums, structs ou tuplas desestruturados
- Variáveis
- Curingas
- Marcadores de posição

Alguns exemplos de padrões são `x`, `(a, 3)` e `Some(Color::Red)`. Nos contextos
em que os padrões são válidos, esses componentes descrevem a forma dos dados.
Nosso programa então verifica se os valores correspondem aos padrões para
determinar se os dados têm a forma correta para continuar executando um
determinado trecho de código.

Para usar um padrão, nós o comparamos com algum valor. Se o padrão corresponder
ao valor, usamos as partes do valor em nosso código. Lembre-se das expressões
`match` do Capítulo 6 que usavam padrões, como no exemplo da máquina de separar
moedas. Se o valor se encaixar na forma do padrão, podemos usar as partes
nomeadas. Caso contrário, o código associado ao padrão não será executado.

Este capítulo é uma referência sobre tudo que se relaciona a padrões.
Abordaremos os lugares válidos para usar padrões, a diferença entre padrões
refutáveis e irrefutáveis e os diferentes tipos de sintaxe de padrões que você
poderá encontrar. Ao fim do capítulo, você saberá usar padrões para expressar
muitos conceitos de forma clara.
