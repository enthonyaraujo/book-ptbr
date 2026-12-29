# Concorrência sem medo

Lidar com a programação concorrente de forma segura e eficiente é outro dos
grandes objetivos do Rust. A _programação concorrente_, em que diferentes partes
de um programa são executadas de forma independente, e a _programação paralela_,
em que diferentes partes de um programa são executadas ao mesmo tempo, tornam-se
cada vez mais importantes à medida que mais computadores tiram proveito de seus
múltiplos processadores. Historicamente, programar nesses contextos tem sido
difícil e propenso a erros. O Rust espera mudar isso.

Inicialmente, a equipe do Rust pensava que garantir a segurança da memória e
evitar problemas de concorrência eram dois desafios distintos a serem resolvidos
com métodos diferentes. Com o tempo, a equipe descobriu que os sistemas de
ownership e de tipos são um conjunto poderoso de ferramentas para ajudar a lidar
com problemas de segurança da memória _e_ de concorrência! Graças ao ownership e
à verificação de tipos, muitos erros de concorrência em Rust são erros em tempo
de compilação em vez de erros em tempo de execução. Assim, em vez de você passar
muito tempo tentando reproduzir as circunstâncias exatas em que um bug de
concorrência ocorre em tempo de execução, o código incorreto se recusará a
compilar e apresentará um erro que explica o problema. Como resultado, você pode
corrigir o código enquanto trabalha nele em vez de, possivelmente, só depois de
colocá-lo em produção. Apelidamos esse aspecto do Rust de _concorrência sem
medo_. A concorrência sem medo permite escrever código livre de bugs sutis e
fácil de refatorar sem introduzir novos bugs.

> Note: Para simplificar, vamos nos referir a muitos dos problemas como
> _concorrentes_ em vez de usar a expressão mais precisa _concorrentes
> e/ou paralelos_. Neste capítulo, faça mentalmente a substituição por
> _concorrente e/ou paralelo_ sempre que usarmos _concorrente_. No próximo
> capítulo, em que a distinção é mais importante, seremos mais
> específicos.

Muitas linguagens são dogmáticas quanto às soluções que oferecem para lidar com
problemas de concorrência. Por exemplo, Erlang tem recursos elegantes para a
concorrência por passagem de mensagens, mas só oferece maneiras obscuras de
compartilhar estado entre threads. Dar suporte a apenas um subconjunto das
soluções possíveis é uma estratégia razoável para linguagens de nível mais alto,
porque uma linguagem de nível mais alto promete benefícios ao se abrir mão de
parte do controle para ganhar abstrações. No entanto, espera-se que as
linguagens de nível mais baixo ofereçam a solução de melhor desempenho em
qualquer situação e tenham menos abstrações sobre o hardware. Por isso, o Rust
oferece várias ferramentas para modelar problemas da maneira mais apropriada à
sua situação e aos seus requisitos.

Estes são os assuntos que abordaremos neste capítulo:

- Como criar threads para executar vários trechos de código ao mesmo tempo
- Concorrência por _passagem de mensagens_, em que canais enviam mensagens entre
  threads
- Concorrência com _estado compartilhado_, em que várias threads têm acesso a
  determinados dados
- As traits `Sync` e `Send`, que estendem as garantias de concorrência do Rust
  tanto aos tipos definidos pelo usuário quanto aos tipos fornecidos pela
  biblioteca padrão
