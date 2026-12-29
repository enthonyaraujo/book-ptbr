# Introdução

> Note: Esta edição do livro é a mesma de [The Rust Programming
> Language][nsprust], disponível em versão impressa e em livro digital pela
> [No Starch Press][nsp].

[nsprust]: https://nostarch.com/rust-programming-language-3rd-edition
[nsp]: https://nostarch.com/

Boas-vindas a _A linguagem de programação Rust_, um livro introdutório sobre
Rust. A linguagem de programação Rust ajuda você a escrever software mais
rápido e confiável. No projeto de linguagens de programação, a ergonomia de
alto nível e o controle de baixo nível muitas vezes entram em conflito. O
Rust desafia essa oposição. Ao equilibrar uma grande capacidade técnica com
uma excelente experiência de desenvolvimento, o Rust dá a você a opção de
controlar detalhes de baixo nível (como o uso de memória) sem todas as
dificuldades tradicionalmente associadas a esse controle.

## Para quem é o Rust

O Rust é ideal para muitas pessoas por diversos motivos. Vamos conhecer alguns
dos grupos mais importantes.

### Equipes de desenvolvimento

O Rust tem se mostrado uma ferramenta produtiva para a colaboração em grandes
equipes de desenvolvedores com diferentes níveis de conhecimento de programação
de sistemas. O código de baixo nível está sujeito a vários erros sutis que, na
maioria das outras linguagens, só podem ser detectados por meio de testes
extensivos e de uma revisão cuidadosa do código por desenvolvedores experientes.
Em Rust, o compilador atua como um guardião ao se recusar a compilar código com
esses erros difíceis de detectar, inclusive erros de concorrência. Ao trabalhar
em conjunto com o compilador, a equipe pode dedicar seu tempo à lógica do
programa em vez de procurar erros.

O Rust também traz ferramentas modernas de desenvolvimento para o mundo da
programação de sistemas:

- O Cargo, gerenciador de dependências e ferramenta de compilação que acompanha
  o Rust, torna a adição, a compilação e o gerenciamento de dependências simples
  e consistentes em todo o ecossistema Rust.
- A ferramenta de formatação `rustfmt` garante que os desenvolvedores adotem
  um estilo de código consistente.
- O Rust Language Server viabiliza a integração com ambientes de desenvolvimento
  integrados (IDEs) para oferecer preenchimento automático de código e mensagens
  de erro na própria linha.

Com essas e outras ferramentas do ecossistema Rust, os desenvolvedores podem
ser produtivos ao escrever código de sistemas.

### Estudantes

O Rust é para estudantes e pessoas interessadas em aprender conceitos de
sistemas. Usando Rust, muitas pessoas aprenderam sobre temas como o
desenvolvimento de sistemas operacionais. A comunidade é muito acolhedora e
tem prazer em responder às perguntas dos estudantes. Com iniciativas como este
livro, as equipes do Rust querem tornar os conceitos de sistemas mais
acessíveis a mais pessoas, sobretudo a quem está começando a programar.

### Empresas

Centenas de empresas, grandes e pequenas, usam Rust em produção para diversas
tarefas, entre elas ferramentas de linha de comando, serviços web, ferramentas
de DevOps, dispositivos embarcados, análise e transcodificação de áudio e
vídeo, criptomoedas, bioinformática, mecanismos de busca, aplicações de
Internet das Coisas, aprendizado de máquina e até mesmo partes importantes do
navegador Firefox.

### Desenvolvedores de código aberto

O Rust é para quem quer construir a linguagem de programação Rust, sua
comunidade, suas ferramentas de desenvolvimento e suas bibliotecas. Adoraríamos
contar com sua contribuição para a linguagem Rust.

### Pessoas que valorizam velocidade e estabilidade

O Rust é para quem busca velocidade e estabilidade em uma linguagem. Por
velocidade, entendemos tanto a rapidez com que o código Rust pode ser executado
quanto a rapidez com que o Rust permite que você escreva programas. As
verificações do compilador do Rust garantem estabilidade ao adicionar recursos
e refatorar o código. Isso contrasta com a fragilidade do código legado em
linguagens sem essas verificações, que os desenvolvedores muitas vezes receiam
modificar. Ao buscar abstrações de custo zero — recursos de alto nível que,
quando compilados, geram código de baixo nível tão rápido quanto o escrito à
mão —, o Rust procura fazer com que o código seguro também seja rápido.

A linguagem Rust espera atender também a muitos outros usuários. Os grupos
mencionados aqui são apenas alguns dos maiores interessados. De modo geral, a
maior ambição do Rust é eliminar as concessões que os programadores vêm
aceitando há décadas, oferecendo segurança _e_ produtividade, velocidade _e_
ergonomia. Experimente o Rust e veja se as escolhas da linguagem funcionam
para você.

## Para quem é este livro

Este livro pressupõe que você já tenha escrito código em outra linguagem de
programação, seja ela qual for. Procuramos tornar o material acessível a
pessoas com as mais diversas experiências em programação. Dedicamos pouco
tempo a discutir o que _é_ programação ou como pensar a respeito dela. Se você
nunca programou, será mais proveitoso ler um livro voltado especificamente
para a introdução à programação.

## Como usar este livro

De modo geral, este livro pressupõe que você o esteja lendo em sequência, do
início ao fim. Os capítulos posteriores se apoiam nos conceitos dos capítulos
anteriores, e os capítulos iniciais podem deixar de explorar em detalhe um
assunto que será retomado em um capítulo posterior.

Você encontrará dois tipos de capítulos neste livro: capítulos conceituais e
capítulos de projeto. Nos capítulos conceituais, você aprenderá sobre um
aspecto do Rust. Nos capítulos de projeto, construiremos pequenos programas
juntos, aplicando o que você aprendeu até então. Os capítulos 2, 12 e 21 são
capítulos de projeto. Os demais são conceituais.

O **Capítulo 1** explica como instalar o Rust, como escrever um programa
“Hello, world!” e como usar o Cargo, gerenciador de pacotes e ferramenta de
compilação do Rust. O **Capítulo 2** é uma introdução prática à escrita de um
programa em Rust, em que você desenvolverá um jogo de adivinhação de números.
Aqui, apresentamos uma visão geral dos conceitos, e os capítulos posteriores
trarão mais detalhes. Se quiser colocar a mão na massa logo de início, o
Capítulo 2 é o lugar certo. Se você é uma pessoa particularmente meticulosa
e prefere aprender cada detalhe antes de passar para o próximo, talvez queira
pular o Capítulo 2 e ir direto ao **Capítulo 3**, que aborda recursos do Rust
semelhantes aos de outras linguagens de programação. Depois, poderá voltar ao
Capítulo 2 quando quiser trabalhar em um projeto que aplique os detalhes que
aprendeu.

No **Capítulo 4**, você conhecerá o sistema de ownership do Rust. O
**Capítulo 5** trata de structs e métodos. O **Capítulo 6** aborda enums,
expressões `match` e as construções de controle de fluxo `if let` e
`let...else`. Você usará structs e enums para criar tipos personalizados.

No **Capítulo 7**, você conhecerá o sistema de módulos do Rust e as regras de
privacidade para organizar seu código e sua interface pública de programação
de aplicações (API). O **Capítulo 8** trata de algumas estruturas de dados
comuns para coleções fornecidas pela biblioteca padrão: vetores, strings e
hash maps. O **Capítulo 9** explora a filosofia e as técnicas de tratamento
de erros do Rust.

O **Capítulo 10** se aprofunda em genéricos, traits e lifetimes, que permitem
definir código aplicável a vários tipos. O **Capítulo 11** é inteiramente
dedicado aos testes, que, mesmo com as garantias de segurança do Rust, são
necessários para assegurar que a lógica do programa esteja correta. No
**Capítulo 12**, construiremos nossa própria implementação de um subconjunto
das funcionalidades da ferramenta de linha de comando `grep`, que busca texto
em arquivos. Para isso, usaremos muitos dos conceitos discutidos nos capítulos
anteriores.

O **Capítulo 13** explora closures e iteradores, recursos do Rust que vêm das
linguagens de programação funcional. No **Capítulo 14**, examinaremos o Cargo
com mais profundidade e falaremos sobre as boas práticas para compartilhar
suas bibliotecas com outras pessoas. O **Capítulo 15** trata dos ponteiros
inteligentes que a biblioteca padrão fornece e das traits que viabilizam seu
funcionamento.

No **Capítulo 16**, percorreremos diferentes modelos de programação concorrente
e falaremos sobre como o Rust ajuda você a programar com várias threads sem
medo. No **Capítulo 17**, avançaremos nessa discussão explorando a sintaxe
async e await do Rust, juntamente com tarefas, futures e streams, e o modelo
leve de concorrência que esses recursos possibilitam.

O **Capítulo 18** examina como as expressões idiomáticas do Rust se comparam
aos princípios de programação orientada a objetos que você talvez já conheça.
O **Capítulo 19** é uma referência sobre padrões e correspondência de padrões,
formas poderosas de expressar ideias em programas Rust. O **Capítulo 20**
traz uma variedade de tópicos avançados de interesse, entre eles Rust inseguro,
macros e mais informações sobre lifetimes, traits, tipos, funções e closures.

No **Capítulo 21**, concluiremos um projeto em que implementaremos um servidor
web de baixo nível com várias threads!

Por fim, alguns apêndices contêm informações úteis sobre a linguagem em um
formato mais próximo ao de um material de referência. O **Apêndice A** aborda
as palavras-chave do Rust, o **Apêndice B** trata dos operadores e símbolos do
Rust, o **Apêndice C** apresenta as traits deriváveis fornecidas pela biblioteca
padrão, o **Apêndice D** trata de algumas ferramentas úteis de desenvolvimento
e o **Apêndice E** explica as edições do Rust. No **Apêndice F**, você
encontrará traduções do livro e, no **Apêndice G**, abordaremos como o Rust é
feito e o que é o Rust nightly.

Não há uma maneira errada de ler este livro: se quiser pular algumas partes,
vá em frente! Talvez você precise voltar a capítulos anteriores se tiver
alguma dúvida. Mas faça o que funcionar melhor para você.

<span id="ferris"></span>

Uma parte importante do processo de aprendizagem do Rust é aprender a ler as
mensagens de erro que o compilador exibe: elas guiarão você até chegar a um
código que funcione. Por isso, forneceremos muitos exemplos que não compilam,
juntamente com a mensagem de erro que o compilador exibirá em cada situação.
Saiba que, se digitar e executar um exemplo ao acaso, talvez ele não compile!
Leia o texto ao redor para saber se é esperado que o exemplo que você está
tentando executar gere um erro. Na maioria dos casos, guiaremos você até a
versão correta de qualquer código que não compile. Ferris também ajudará você
a distinguir o código que não deve funcionar:

| Ferris                                                                                                           | Significado                                      |
| ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| <img src="img/ferris/does_not_compile.svg" class="ferris-explain" alt="Ferris com um ponto de interrogação"/>            | Este código não compila!                      |
| <img src="img/ferris/panics.svg" class="ferris-explain" alt="Ferris erguendo as mãos"/>                   | Este código entra em pânico!                                |
| <img src="img/ferris/not_desired_behavior.svg" class="ferris-explain" alt="Ferris com uma pinça levantada, dando de ombros"/> | Este código não produz o comportamento desejado. |

Na maioria dos casos, guiaremos você até a versão correta de qualquer código
que não compile.

## Código-fonte

Os arquivos-fonte a partir dos quais este livro é gerado estão disponíveis no
[GitHub][book].

[book]: https://github.com/rust-lang/book/tree/main/src
