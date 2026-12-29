## Olá, mundo!

Agora que você instalou o Rust, é hora de escrever seu primeiro programa em
Rust. Ao aprender uma nova linguagem, é tradição escrever um pequeno programa
que imprime o texto `Hello, world!` na tela. Vamos fazer o mesmo aqui!

> Note: Este livro pressupõe uma familiaridade básica com a linha de comando. O
> Rust não impõe requisitos específicos quanto à edição, às ferramentas ou ao
> local onde seu código fica armazenado. Portanto, se preferir uma IDE à linha
> de comando, fique à vontade para usar sua IDE favorita. Muitas IDEs já
> oferecem algum grau de suporte ao Rust. Consulte a documentação da IDE para
> saber mais. A equipe do Rust tem se dedicado a viabilizar um excelente suporte
> nas IDEs por meio do `rust-analyzer`. Consulte o [Apêndice
> D][devtools]<!-- ignore --> para obter mais detalhes.

<!-- Old headings. Do not remove or links may break. -->
<a id="creating-a-project-directory"></a>

### Configuração do diretório do projeto

Para começar, crie um diretório para armazenar seu código Rust. Para o Rust, não
importa onde o código fica armazenado, mas, para os exercícios e projetos deste
livro, sugerimos criar um diretório _projects_ em seu diretório pessoal e manter
todos os projetos lá.

Abra um terminal e digite os comandos a seguir para criar um diretório
_projects_ e, dentro do diretório _projects_, um diretório para o projeto
“Hello, world!”.

No Linux, no macOS e no PowerShell do Windows, digite:

```console
$ mkdir ~/projects
$ cd ~/projects
$ mkdir hello_world
$ cd hello_world
```

No CMD do Windows, digite:

```cmd
> mkdir "%USERPROFILE%\projects"
> cd /d "%USERPROFILE%\projects"
> mkdir hello_world
> cd hello_world
```

<!-- Old headings. Do not remove or links may break. -->
<a id="writing-and-running-a-rust-program"></a>

### Rust Program Basics

Em seguida, crie um arquivo-fonte e dê a ele o nome _main.rs_. Os arquivos Rust
sempre terminam com a extensão _.rs_. Se usar mais de uma palavra no nome do
arquivo, a convenção é separá-las com um sublinhado. Por exemplo, use
_hello_world.rs_ em vez de _helloworld.rs_.

Agora abra o arquivo _main.rs_ que acabou de criar e digite o código da Listagem
1-1.

<Listing number="1-1" file-name="main.rs" caption="Um programa que imprime `Hello, world!`">

```rust
fn main() {
    println!("Hello, world!");
}
```

</Listing>

Salve o arquivo e volte à janela do terminal, no diretório
_~/projects/hello_world_. No Linux ou no macOS, digite os comandos a seguir para
compilar e executar o arquivo:

```console
$ rustc main.rs
$ ./main
Hello, world!
```

No Windows, digite o comando `.\main` em vez de `./main`:

```powershell
> rustc main.rs
> .\main
Hello, world!
```

Independentemente do sistema operacional, a string `Hello, world!` deverá
aparecer no terminal. Se não vir essa saída, volte à parte
[“Solução de problemas”][troubleshooting]<!-- ignore --> da seção Instalação para
saber como obter ajuda.

Se `Hello, world!` apareceu, parabéns! Você escreveu oficialmente um programa em
Rust. Agora você faz parte da comunidade de programadores Rust. Boas-vindas!

<!-- Old headings. Do not remove or links may break. -->

<a id="anatomy-of-a-rust-program"></a>

### A anatomia de um programa em Rust

Vamos examinar em detalhes esse programa “Hello, world!”. Aqui está a primeira
peça do quebra-cabeça:

```rust
fn main() {

}
```

Essas linhas definem uma função chamada `main`. A função `main` é especial: ela
é sempre o primeiro trecho de código executado em todo programa Rust executável.
Aqui, a primeira linha declara uma função chamada `main` que não tem parâmetros
nem retorna nada. Se houvesse parâmetros, eles ficariam dentro dos parênteses
(`()`).

O corpo da função fica entre `{}`. O Rust exige chaves ao redor do corpo de
todas as funções. É de bom estilo colocar a chave de abertura na mesma linha da
declaração da função, com um espaço entre elas.

> Note: Se quiser manter um estilo padrão em todos os projetos Rust, você pode
> usar uma ferramenta de formatação automática chamada `rustfmt` para formatar o
> código em um estilo específico (mais informações sobre o `rustfmt` no
> [Apêndice D][devtools]<!-- ignore -->). A equipe do Rust incluiu essa
> ferramenta na distribuição padrão do Rust, assim como o `rustc`, portanto ela
> já deve estar instalada no seu computador!

O corpo da função `main` contém o seguinte código:

```rust
println!("Hello, world!");
```

Essa linha faz todo o trabalho neste pequeno programa: imprime texto na tela. Há
três detalhes importantes a observar aqui.

Primeiro, `println!` chama uma macro do Rust. Se fosse uma chamada de função,
escreveríamos `println` (sem o `!`). As macros do Rust são uma maneira de
escrever código que gera código para estender a sintaxe do Rust, e vamos
discuti-las em mais detalhes no [Capítulo 20][ch20-macros]<!-- ignore -->. Por
enquanto, basta saber que usar um `!` significa que você está chamando uma macro
em vez de uma função comum e que as macros nem sempre seguem as mesmas regras
das funções.

Segundo, você vê a string `"Hello, world!"`. Passamos essa string como argumento
para `println!`, e a string é impressa na tela.

Terceiro, encerramos a linha com um ponto e vírgula (`;`), que indica que essa
expressão terminou e a próxima já pode começar. A maioria das linhas de código
Rust termina com um ponto e vírgula.

<!-- Old headings. Do not remove or links may break. -->
<a id="compiling-and-running-are-separate-steps"></a>

### Compilação e execução

Você acabou de executar um programa recém-criado. Vamos examinar cada passo do
processo.

Antes de executar um programa em Rust, é preciso compilá-lo usando o compilador
do Rust. Para isso, digite o comando `rustc` e passe a ele o nome do
arquivo-fonte, assim:

```console
$ rustc main.rs
```

Se você tem experiência com C ou C++, perceberá que isso é semelhante a usar
`gcc` ou `clang`. Após uma compilação bem-sucedida, o Rust gera um binário
executável.

No Linux, no macOS e no PowerShell do Windows, você pode ver o executável
digitando o comando `ls` no shell:

```console
$ ls
main  main.rs
```

No Linux e no macOS, você verá dois arquivos. No PowerShell do Windows, verá os
mesmos três arquivos que veria usando o CMD. No CMD do Windows, você digitaria o
seguinte:

```cmd
> dir /B %= the /B option says to only show the file names =%
main.exe
main.pdb
main.rs
```

Isso mostra o arquivo de código-fonte com a extensão _.rs_, o arquivo executável
(_main.exe_ no Windows e _main_ em todas as outras plataformas) e, no Windows,
um arquivo com informações de depuração e extensão _.pdb_. A partir daí, execute
o arquivo _main_ ou _main.exe_ assim:

```console
$ ./main # or .\main on Windows
```

Se o arquivo _main.rs_ contiver seu programa “Hello, world!”, essa linha
imprimirá `Hello,
world!` no terminal.

Se tiver mais familiaridade com uma linguagem dinâmica, como Ruby, Python ou
JavaScript, talvez você não tenha o hábito de compilar e executar um programa em
etapas separadas. O Rust é uma linguagem _compilada antecipadamente_, o que
significa que você pode compilar um programa e entregar o executável a outra
pessoa, que poderá executá-lo mesmo sem ter o Rust instalado. Se você entregar a
alguém um arquivo _.rb_, _.py_ ou _.js_, essa pessoa precisará ter uma
implementação de Ruby, Python ou JavaScript instalada, respectivamente. Mas,
nessas linguagens, basta um comando para compilar e executar o programa. Tudo
envolve concessões no projeto de linguagens.

Para programas simples, basta compilar com o `rustc`, mas, à medida que o
projeto crescer, você vai querer gerenciar todas as opções e facilitar o
compartilhamento do código. A seguir, apresentaremos a ferramenta Cargo, que
ajudará você a escrever programas em Rust para situações reais.

[troubleshooting]: ch01-01-installation.html#troubleshooting
[devtools]: appendix-04-useful-development-tools.html
[ch20-macros]: ch20-05-macros.html
