## Apêndice G - Como o Rust é feito e o “Rust nightly”

Este apêndice trata de como o Rust é feito e de como isso afeta você como
desenvolvedor Rust.

### Estabilidade sem estagnação

Como linguagem, o Rust dá _muita_ importância à estabilidade de seu código.
Queremos que o Rust seja uma base sólida sobre a qual você possa construir, e,
se as coisas mudassem constantemente, isso seria impossível. Ao mesmo tempo, se
não pudermos experimentar novos recursos, talvez só descubramos falhas
importantes depois de seu lançamento, quando já não pudermos mudar as coisas.

Nossa solução para esse problema é o que chamamos de “estabilidade sem
estagnação”, e o princípio que nos orienta é que você nunca deve precisar ter
receio de atualizar para uma nova versão do Rust estável. Cada atualização deve
ser tranquila, mas também deve trazer novos recursos, menos bugs e tempos de
compilação mais curtos.

### Piuí, piuí! Canais de lançamento e viagens de trem

O desenvolvimento do Rust segue um _cronograma de trens_. Ou seja, todo o
desenvolvimento é feito na branch principal do repositório do Rust. Os
lançamentos seguem um modelo de trens de lançamento de software, que tem sido
usado pelo Cisco IOS e por outros projetos de software. Há três _canais de
lançamento_ do Rust:

- Nightly
- Beta
- Stable

A maioria dos desenvolvedores Rust usa principalmente o canal stable, mas quem
deseja experimentar novos recursos experimentais pode usar o nightly ou o beta.

Veja um exemplo de como funciona o processo de desenvolvimento e lançamento.
Vamos supor que a equipe do Rust esteja trabalhando no lançamento do Rust 1.5.
Esse lançamento ocorreu em dezembro de 2015, mas nos fornecerá números de versão
realistas. Um novo recurso é adicionado ao Rust, com a incorporação de um novo
commit à branch principal. Toda noite, é produzida uma nova versão nightly do
Rust. Todo dia é dia de lançamento, e essas versões são criadas automaticamente
por nossa infraestrutura de lançamento. Assim, à medida que o tempo passa,
nossos lançamentos ficam assim, um por noite:

```text
nightly: * - - * - - *
```

A cada seis semanas, é hora de preparar um novo lançamento! A branch `beta` do
repositório do Rust é criada a partir da branch principal usada pelo nightly.
Agora há duas versões:

```text
nightly: * - - * - - *
                     |
beta:                *
```

A maioria dos usuários do Rust não usa ativamente as versões beta, mas faz
testes com a beta em seu sistema de CI para ajudar o Rust a descobrir possíveis
regressões. Enquanto isso, ainda há um lançamento nightly toda noite:

```text
nightly: * - - * - - * - - * - - *
                     |
beta:                *
```

Digamos que uma regressão seja encontrada. Ainda bem que tivemos algum tempo
para testar a versão beta antes que a regressão passasse despercebida para uma
versão estável! A correção é aplicada à branch principal para corrigir o nightly
e depois é portada para a branch `beta`, e uma nova versão beta é produzida:

```text
nightly: * - - * - - * - - * - - * - - *
                     |
beta:                * - - - - - - - - *
```

Seis semanas depois da criação da primeira beta, é hora de uma versão estável! A
branch `stable` é produzida a partir da branch `beta`:

```text
nightly: * - - * - - * - - * - - * - - * - * - *
                     |
beta:                * - - - - - - - - *
                                       |
stable:                                *
```

Viva! O Rust 1.5 está pronto! No entanto, esquecemos uma coisa. Como as seis
semanas se passaram, também precisamos de uma nova beta da _próxima_ versão do
Rust, a 1.6. Assim, depois que `stable` se ramifica a partir de `beta`, a
próxima versão de `beta` se ramifica novamente a partir de `nightly`:

```text
nightly: * - - * - - * - - * - - * - - * - * - *
                     |                         |
beta:                * - - - - - - - - *       *
                                       |
stable:                                *
```

Isso é chamado de “modelo de trens” porque, a cada seis semanas, uma versão “sai
da estação”, mas ainda precisa fazer uma viagem pelo canal beta antes de chegar
como versão estável.

O Rust lança uma versão a cada seis semanas, com a precisão de um relógio. Se
você sabe a data de um lançamento do Rust, pode saber a data do próximo, seis
semanas depois. Um aspecto interessante de ter lançamentos programados a cada
seis semanas é que o próximo trem já está chegando. Se por acaso um recurso
ficar de fora de um determinado lançamento, não há motivo para preocupação, pois
outro acontecerá em pouco tempo! Isso ajuda a reduzir a pressão para encaixar
recursos possivelmente inacabados perto do prazo de lançamento.

Graças a esse processo, você sempre pode experimentar a próxima compilação do
Rust e verificar por si mesmo se é fácil atualizar para ela. Se uma versão beta
não funcionar como esperado, você pode informar a equipe e conseguir que o
problema seja corrigido antes do próximo lançamento estável! É relativamente
raro que algo deixe de funcionar em uma versão beta, mas `rustc` ainda é um
software, e bugs existem.

### Hora da manutenção

O projeto Rust dá suporte à versão estável mais recente. Quando uma nova versão
estável é lançada, a versão antiga chega ao fim de sua vida útil (EOL). Isso
significa que cada versão recebe suporte por seis semanas.

### Unstable Features

Há mais um detalhe nesse modelo de lançamento, os recursos instáveis. O Rust usa
uma técnica chamada “feature flags” para determinar quais recursos estão
habilitados em uma determinada versão. Se um novo recurso está em
desenvolvimento ativo, ele é incorporado à branch principal e, portanto, ao
nightly, mas protegido por uma _feature flag_. Se você, como usuário, quiser
experimentar o recurso em desenvolvimento, pode fazê-lo, mas precisa estar
usando uma versão nightly do Rust e anotar seu código-fonte com a flag
apropriada para optar por usá-lo.

Se estiver usando uma versão beta ou estável do Rust, você não poderá usar
nenhuma feature flag. Essa é a chave que nos permite usar novos recursos na
prática antes de declará-los estáveis para sempre. Quem deseja optar pelas
últimas novidades pode fazê-lo, e quem quer uma experiência sólida pode
continuar com o canal stable e ter a certeza de que seu código não deixará de
funcionar. Estabilidade sem estagnação.

Este livro só contém informações sobre recursos estáveis, pois os recursos em
desenvolvimento ainda estão mudando e certamente serão diferentes entre o
momento em que este livro foi escrito e aquele em que forem habilitados nas
compilações estáveis. Você pode encontrar on-line a documentação dos recursos
exclusivos do nightly.

### Rustup e o papel do Rust nightly

O Rustup facilita a troca entre diferentes canais de lançamento do Rust, tanto
globalmente quanto por projeto. Por padrão, você terá o Rust estável instalado.
Para instalar o nightly, por exemplo:

```console
$ rustup toolchain install nightly
```

Você também pode ver todas as _toolchains_ (versões do Rust e componentes
associados) que tem instaladas com `rustup`. Veja um exemplo no computador com
Windows de um dos autores:

```powershell
> rustup toolchain list
stable-x86_64-pc-windows-msvc (default)
beta-x86_64-pc-windows-msvc
nightly-x86_64-pc-windows-msvc
```

Como pode ver, a toolchain stable é a padrão. A maioria dos usuários do Rust usa
o canal stable na maior parte do tempo. Talvez você queira usar o stable na
maior parte do tempo, mas usar o nightly em um projeto específico porque um
recurso de ponta é importante para você. Para isso, você pode usar
`rustup override` no diretório desse projeto para definir a toolchain nightly
como a que o `rustup` deve usar quando você estiver nesse diretório:

```console
$ cd ~/projects/needs-nightly
$ rustup override set nightly
```

Agora, toda vez que você chamar `rustc` ou `cargo` dentro de
_~/projects/needs-nightly_, o `rustup` garantirá que esteja usando o Rust
nightly em vez do Rust estável padrão. Isso é útil quando você tem muitos
projetos Rust!

### O processo de RFCs e as equipes

Então, como você fica sabendo desses novos recursos? O modelo de desenvolvimento
do Rust segue um _processo de solicitação de comentários (RFC)_. Se quiser uma
melhoria no Rust, você pode redigir uma proposta, chamada de RFC.

Qualquer pessoa pode escrever RFCs para melhorar o Rust, e as propostas são
revisadas e discutidas pela equipe do Rust, composta de muitas subequipes
temáticas. Há uma lista completa das equipes [no site do
Rust](https://www.rust-lang.org/governance), que inclui equipes para cada área
do projeto, como projeto da linguagem, implementação do compilador,
infraestrutura, documentação e outras. A equipe apropriada lê a proposta e os
comentários, escreve alguns comentários próprios e, por fim, chega-se a um
consenso sobre aceitar ou rejeitar o recurso.

Se o recurso for aceito, abre-se uma issue no repositório do Rust, e alguém pode
implementá-lo. É bem possível que a pessoa que o implemente não seja a que
propôs o recurso originalmente! Quando a implementação fica pronta, ela é
incorporada à branch principal protegida por um mecanismo de habilitação do
recurso, como discutimos na seção [“Recursos
instáveis”](#unstable-features)<!-- ignore -->.

Depois de algum tempo, quando os desenvolvedores Rust que usam as versões
nightly já tiverem tido a oportunidade de experimentar o novo recurso, os
membros da equipe discutirão o recurso e como ele se saiu no nightly e decidirão
se ele deve ou não ser incorporado ao Rust estável. Se a decisão for seguir em
frente, o mecanismo de habilitação do recurso será removido e o recurso passará
a ser considerado estável! Ele seguirá nos trens até uma nova versão estável do
Rust.
