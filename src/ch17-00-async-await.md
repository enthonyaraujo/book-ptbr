# Fundamentos da programação assíncrona: async, await, futures e streams

Muitas operações que pedimos ao computador que realize podem demorar um pouco
para terminar. Seria bom podermos fazer outra coisa enquanto esperamos a
conclusão desses processos demorados. Os computadores modernos oferecem duas
técnicas para trabalhar em mais de uma operação por vez, o paralelismo e a
concorrência. No entanto, escrevemos a lógica de nossos programas de forma
predominantemente linear. Gostaríamos de poder especificar as operações que um
programa deve realizar e os pontos em que uma função poderia fazer uma pausa e
outra parte do programa poderia ser executada em seu lugar, sem precisarmos
especificar de antemão a ordem e a maneira exatas de executar cada trecho de
código. A _programação assíncrona_ é uma abstração que nos permite expressar
nosso código em termos de possíveis pontos de pausa e resultados futuros e que
cuida dos detalhes da coordenação para nós.

Este capítulo dá continuidade ao uso de threads para paralelismo e concorrência
do Capítulo 16, apresentando uma abordagem alternativa para escrever código.
Veremos os futures, os streams e a sintaxe de `async` e `await` do Rust, que nos
permitem expressar como as operações podem ser assíncronas, e os crates de
terceiros que implementam runtimes assíncronos, ou seja, código que gerencia e
coordena a execução de operações assíncronas.

Vejamos um exemplo. Digamos que você esteja exportando um vídeo que fez de uma
comemoração em família, uma operação que pode levar de minutos a horas. A
exportação do vídeo usará toda a capacidade de processamento da CPU e da GPU que
puder. Se você tivesse apenas um núcleo de CPU e seu sistema operacional não
fizesse nenhuma pausa nessa exportação até que ela terminasse, ou seja, se
executasse a exportação _de forma síncrona_, você não poderia fazer mais nada no
computador enquanto essa tarefa estivesse em execução. Seria uma experiência
bastante frustrante. Felizmente, o sistema operacional do computador pode
interromper a exportação de forma imperceptível com frequência suficiente para
que você faça outros trabalhos simultaneamente, e é isso que ele faz.

Agora digamos que você esteja baixando um vídeo compartilhado por outra pessoa,
o que também pode demorar um pouco, mas não consome tanto tempo de CPU. Nesse
caso, a CPU precisa esperar que os dados cheguem pela rede. Embora você possa
começar a ler os dados assim que eles começam a chegar, pode levar algum tempo
até que todos cheguem. Mesmo depois de todos os dados estarem disponíveis, se o
vídeo for muito grande, pode levar pelo menos um ou dois segundos para
carregá-lo por inteiro. Pode parecer pouco, mas é muito tempo para um
processador moderno, capaz de realizar bilhões de operações por segundo. Mais
uma vez, o sistema operacional interromperá seu programa de forma imperceptível
para permitir que a CPU faça outro trabalho enquanto espera a conclusão da
chamada de rede.

A exportação do vídeo é um exemplo de operação _limitada pela CPU_ ou _limitada
pela capacidade de computação_. Ela é limitada pela velocidade com que o
computador é capaz de processar dados na CPU ou na GPU e pela parcela dessa
capacidade que pode dedicar à operação. O download do vídeo é um exemplo de
operação _I/O-bound_, pois é limitado pela velocidade de _entrada e saída_ do
computador. Ele só pode avançar na velocidade em que os dados podem ser enviados
pela rede.

Nos dois exemplos, as interrupções imperceptíveis do sistema operacional
proporcionam uma forma de concorrência. Essa concorrência, porém, só ocorre no
nível do programa como um todo. O sistema operacional interrompe um programa
para permitir que outros realizem seu trabalho. Em muitos casos, como entendemos
nossos programas em um nível muito mais detalhado do que o sistema operacional,
conseguimos identificar oportunidades de concorrência que ele não consegue ver.

Por exemplo, se estivermos criando uma ferramenta para gerenciar downloads de
arquivos, devemos poder escrever nosso programa de modo que iniciar um download
não trave a interface do usuário, e os usuários devem poder iniciar vários
downloads ao mesmo tempo. No entanto, muitas APIs do sistema operacional para
interação com a rede são _bloqueantes_, ou seja, bloqueiam o avanço do programa
até que os dados que estão processando estejam totalmente prontos.

> Note: Se você pensar bem, é assim que funciona a _maioria_ das chamadas de
> função. No entanto, o termo _bloqueante_ costuma ser reservado às
> chamadas de função que interagem com arquivos, com a rede ou com outros
> recursos do computador, pois são esses os casos em que um programa
> individual se beneficiaria de uma operação _não_ bloqueante.

Poderíamos evitar o bloqueio da thread principal criando uma thread dedicada
para baixar cada arquivo. No entanto, o custo adicional dos recursos do sistema
usados por essas threads acabaria se tornando um problema. Seria preferível que
a chamada já fosse não bloqueante e que pudéssemos definir uma série de tarefas
que gostaríamos que nosso programa concluísse e deixar que o runtime escolhesse
a melhor ordem e a melhor maneira de executá-las.

É exatamente isso que nos oferece a abstração _async_ (abreviação de
_asynchronous_, assíncrono em inglês) do Rust. Neste capítulo, você aprenderá
tudo sobre async à medida que abordarmos os seguintes tópicos:

- Como usar a sintaxe de `async` e `await` do Rust e executar funções
  assíncronas com um runtime
- Como usar o modelo assíncrono para resolver alguns dos mesmos desafios que
  examinamos no Capítulo 16
- Como o uso de múltiplas threads e a programação assíncrona oferecem soluções
  complementares que você pode combinar em muitos casos

Antes de vermos como a programação assíncrona funciona na prática, porém,
precisamos fazer uma breve digressão para discutir as diferenças entre
paralelismo e concorrência.

## Paralelismo e concorrência

Até aqui, tratamos paralelismo e concorrência como termos em grande parte
intercambiáveis. Agora precisamos distingui-los com mais precisão, pois as
diferenças ficarão evidentes quando começarmos a trabalhar.

Considere as diversas maneiras pelas quais uma equipe poderia dividir o trabalho
em um projeto de software. Você poderia atribuir várias tarefas a um único
integrante, atribuir uma tarefa a cada integrante ou combinar as duas
abordagens.

Quando uma pessoa trabalha em várias tarefas diferentes antes de concluir
qualquer uma delas, temos _concorrência_. Uma forma de implementar a
concorrência é semelhante a ter cópias de trabalho de dois projetos diferentes
no computador e, quando você se entedia ou fica sem saber como avançar em um
deles, passa para o outro. Você é uma só pessoa, portanto não consegue avançar
nas duas tarefas exatamente ao mesmo tempo, mas pode trabalhar em várias
tarefas, avançando em uma por vez ao alternar entre elas (veja a Figura 17-1).

<figure>

<img src="img/trpl17-01.svg" class="center" alt="Diagrama com caixas empilhadas identificadas como Tarefa A e Tarefa B, com losangos dentro delas representando subtarefas. Setas apontam de A1 para B1, de B1 para A2, de A2 para B2, de B2 para A3, de A3 para A4 e de A4 para B3. As setas entre as subtarefas passam de uma caixa para a outra entre a Tarefa A e a Tarefa B." />

<figcaption>Figura 17-1: Um fluxo de trabalho concorrente, alternando entre a Tarefa A e a Tarefa B</figcaption>

</figure>

Quando a equipe divide um conjunto de tarefas de modo que cada integrante assuma
uma tarefa e trabalhe nela sozinho, temos _paralelismo_. Cada pessoa da equipe
pode avançar exatamente ao mesmo tempo que as demais (veja a Figura 17-2).

<figure>

<img src="img/trpl17-02.svg" class="center" alt="Diagrama com caixas empilhadas identificadas como Tarefa A e Tarefa B, com losangos dentro delas representando subtarefas. Setas apontam de A1 para A2, de A2 para A3, de A3 para A4, de B1 para B2 e de B2 para B3. Nenhuma seta passa de uma caixa para a outra entre a Tarefa A e a Tarefa B." />

<figcaption>Figura 17-2: Um fluxo de trabalho paralelo, em que o trabalho na Tarefa A e na Tarefa B ocorre de forma independente</figcaption>

</figure>

Nos dois fluxos de trabalho, talvez seja necessário coordenar tarefas
diferentes. Talvez você achasse que a tarefa atribuída a uma pessoa fosse
totalmente independente do trabalho das demais, mas, na verdade, ela exige que
outra pessoa da equipe conclua sua tarefa primeiro. Parte do trabalho podia ser
feita em paralelo, mas outra parte era, na verdade, _serial_, ou seja, só podia
ser feita em série, uma tarefa após a outra, como na Figura 17-3.

<figure>

<img src="img/trpl17-03.svg" class="center" alt="Diagrama com caixas empilhadas identificadas como Tarefa A e Tarefa B, com losangos dentro delas representando subtarefas. Na Tarefa A, setas apontam de A1 para A2, de A2 para um par de linhas verticais grossas como um símbolo de “pausa” e desse símbolo para A3. Na tarefa B, setas apontam de B1 para B2, de B2 para B3, de B3 para A3 e de B3 para B4." />

<figcaption>Figura 17-3: Um fluxo de trabalho parcialmente paralelo, em que o trabalho na Tarefa A e na Tarefa B ocorre de forma independente até que a Tarefa A3 fique bloqueada à espera dos resultados da Tarefa B3.</figcaption>

</figure>

Da mesma forma, você pode perceber que uma de suas próprias tarefas depende de
outra tarefa sua. Agora seu trabalho concorrente também se tornou serial.

O paralelismo e a concorrência também podem se cruzar. Se descobrir que um
colega está impedido de avançar até que você termine uma de suas tarefas,
provavelmente você concentrará todos os esforços nessa tarefa para “desbloquear”
o colega. Você e seu colega já não conseguem trabalhar em paralelo, e você
também já não consegue trabalhar de forma concorrente em suas próprias tarefas.

A mesma dinâmica básica se aplica a software e hardware. Em uma máquina com um
único núcleo de CPU, a CPU só pode realizar uma operação por vez, mas ainda
assim pode trabalhar de forma concorrente. Usando ferramentas como threads,
processos e programação assíncrona, o computador pode pausar uma atividade e
passar a outras até, por fim, voltar à primeira atividade. Em uma máquina com
vários núcleos de CPU, ele também pode trabalhar em paralelo. Um núcleo pode
estar executando uma tarefa enquanto outro executa uma tarefa sem relação alguma
com a primeira, e essas operações de fato ocorrem ao mesmo tempo.

A execução de código assíncrono em Rust geralmente ocorre de forma concorrente.
Dependendo do hardware, do sistema operacional e do runtime assíncrono que
estivermos usando (veremos mais sobre runtimes assíncronos em breve), essa
concorrência também pode usar paralelismo internamente.

Agora, vamos nos aprofundar em como a programação assíncrona em Rust realmente
funciona.
