## Installation

O primeiro passo é instalar o Rust. Vamos baixar o Rust pelo `rustup`, uma
ferramenta de linha de comando para gerenciar versões do Rust e as ferramentas
associadas. Você precisará de uma conexão com a internet para fazer o download.

> Note: Se por algum motivo você preferir não usar o `rustup`, consulte a
> [página sobre outros métodos de instalação do Rust][otherinstall] para
> conhecer mais opções.

Os passos a seguir instalam a versão estável mais recente do compilador do Rust.
As garantias de estabilidade do Rust asseguram que todos os exemplos do livro
que compilam continuarão a compilar com versões mais recentes do Rust. A saída
pode variar um pouco entre as versões porque o Rust aprimora com frequência as
mensagens de erro e os avisos. Em outras palavras, qualquer versão estável mais
recente do Rust que você instalar seguindo esses passos deverá funcionar
conforme o esperado com o conteúdo deste livro.

> ### Notação da linha de comando
>
> Neste capítulo e ao longo do livro, mostraremos alguns comandos usados no
> terminal. Todas as linhas que você deve digitar em um terminal começam com
> `$`. Você não precisa digitar o caractere `$`. Ele é o prompt da linha de
> comando, exibido para indicar o início de cada comando. As linhas que não
> começam com `$` geralmente mostram a saída do comando anterior. Além disso, os
> exemplos específicos do PowerShell usarão `>` em vez de `$`.

### Instalação do `rustup` no Linux ou no macOS

Se estiver usando Linux ou macOS, abra um terminal e digite o seguinte comando:

```console
$ curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```

O comando baixa um script e inicia a instalação da ferramenta `rustup`, que
instala a versão estável mais recente do Rust. Talvez seja necessário informar
sua senha. Se a instalação for bem-sucedida, aparecerá a seguinte linha:

```text
Rust is installed now. Great!
```

Você também precisará de um _linker_, um programa que o Rust usa para reunir os
resultados da compilação em um único arquivo. É provável que você já tenha um.
Se ocorrerem erros de linkedição, instale um compilador C, que geralmente inclui
um linker. Um compilador C também é útil porque alguns pacotes comuns do Rust
dependem de código C e precisarão de um compilador C.

No macOS, você pode obter um compilador C executando:

```console
$ xcode-select --install
```

Em geral, quem usa Linux deve instalar o GCC ou o Clang, de acordo com a
documentação da distribuição. Por exemplo, se você usa Ubuntu, pode instalar o
pacote `build-essential`.

### Instalação do `rustup` no Windows

No Windows, acesse [https://www.rust-lang.org/tools/install][install]<!-- ignore
--> e siga as instruções para instalar o Rust. Em algum momento da instalação,
será solicitado que você instale o Visual Studio. Ele fornece um linker e as
bibliotecas nativas necessárias para compilar programas. Se precisar de mais
ajuda com esse passo, consulte
[https://rust-lang.github.io/rustup/installation/windows-msvc.html][msvc]<!--
ignore -->.

O restante deste livro usa comandos que funcionam tanto no _cmd.exe_ quanto no
PowerShell. Se houver diferenças específicas, explicaremos qual usar.

### Troubleshooting

Para verificar se você instalou o Rust corretamente, abra um shell e digite esta
linha:

```console
$ rustc --version
```

Você deverá ver o número da versão, o hash do commit e a data do commit da
versão estável mais recente já lançada, no seguinte formato:

```text
rustc x.y.z (abcabcabc yyyy-mm-dd)
```

Se vir essas informações, você instalou o Rust com sucesso! Se não as vir,
verifique se o Rust está na variável de sistema `%PATH%`, conforme indicado a
seguir.

No CMD do Windows, use:

```console
> echo %PATH%
```

No PowerShell, use:

```powershell
> echo $env:Path
```

No Linux e no macOS, use:

```console
$ echo $PATH
```

Se tudo estiver correto e o Rust ainda não funcionar, há vários lugares onde
você pode obter ajuda. Descubra como entrar em contato com outros Rustaceans (um
apelido divertido que damos a nós mesmos) na [página da comunidade][community].

### Atualização e desinstalação

Depois de instalar o Rust pelo `rustup`, é fácil atualizar para uma versão
recém-lançada. No shell, execute o seguinte script de atualização:

```console
$ rustup update
```

Para desinstalar o Rust e o `rustup`, execute o seguinte script de desinstalação
no shell:

```console
$ rustup self uninstall
```

<!-- Old headings. Do not remove or links may break. -->
<a id="local-documentation"></a>

### Leitura da documentação local

A instalação do Rust também inclui uma cópia local da documentação para que você
possa lê-la off-line. Execute `rustup doc` para abrir a documentação local no
navegador.

Sempre que a biblioteca padrão fornecer um tipo ou uma função e você não tiver
certeza do que ele ou ela faz ou de como usar esse recurso, consulte a
documentação da interface de programação de aplicações (API) para descobrir!

<!-- Old headings. Do not remove or links may break. -->
<a id="text-editors-and-integrated-development-environments"></a>

### Uso de editores de texto e IDEs

Este livro não faz suposições sobre as ferramentas que você usa para escrever
código Rust. Praticamente qualquer editor de texto serve! No entanto, muitos
editores de texto e ambientes de desenvolvimento integrados (IDEs) oferecem
suporte nativo ao Rust. Você sempre encontrará uma lista razoavelmente
atualizada de muitos editores e IDEs na [página de ferramentas][tools] do site
do Rust.

### Como trabalhar off-line com este livro

Em vários exemplos, usaremos pacotes Rust além da biblioteca padrão. Para
acompanhar esses exemplos, você precisará de uma conexão com a internet ou terá
de baixar essas dependências com antecedência. Para baixar as dependências com
antecedência, você pode executar os comandos a seguir. (Mais adiante,
explicaremos em detalhes o que é o `cargo` e o que cada um desses comandos faz.)

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:

* ch02-00-guessing-game-tutorial.md
* ch07-04-bringing-paths-into-scope-with-the-use-keyword.md
* ch14-03-cargo-workspaces.md
-->

```console
$ cargo new get-dependencies
$ cd get-dependencies
$ cargo add rand@0.10.1 trpl@0.2.0
```

Isso armazenará os downloads desses pacotes em cache, de modo que você não
precisará baixá-los mais tarde. Depois de executar esse comando, não será
necessário manter a pasta `get-dependencies`. Se tiver executado esse comando,
você poderá usar a opção `--offline` com todos os comandos do `cargo` no
restante do livro para usar essas versões em cache em vez de tentar acessar a
rede.

[otherinstall]: https://forge.rust-lang.org/infra/other-installation-methods.html
[install]: https://www.rust-lang.org/tools/install
[msvc]: https://rust-lang.github.io/rustup/installation/windows-msvc.html
[community]: https://www.rust-lang.org/community
[tools]: https://www.rust-lang.org/tools
