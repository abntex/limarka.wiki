* [Linux](#linux)
* [OS X](#osx)
* [Windows](#windows)

# Linux

O método de instalação a seguir foi testado em [uma máquina virtual com o Ubuntu 16.04 Xenial (Final Version), 64 bits](http://www.osboxes.org/ubuntu/).

- [Existe um vídeo apresentado a instalação](https://www.youtube.com/watch?v=loDwpKsT6Do&list=PLTnAY6TvPRKK6OgGYy3UA0oFdfCfRZesY&index=1)

## Instalação das dependências

O Limarka possui as seguintes dependências:

- ruby (`ruby-full`)
- texlive (`texlive`)
- abntex2 (`texlive-publishers texlive-lang-portuguese texlive-latex-extra texlive-fonts-recommended`)
- xelatex (`texlive-xetex`)
- latexmk (`latexmk`)
- pandoc (`pandoc`)
- pdftk (`pdftk`)
- pdftotext (`poppler-utils`)
- xclip (`xclip`)

**OBS**: A instalação do texlive (completo ou essencial) costuma demorar vários minutos, ou até horas, dependendo da sua conexão com a internet.

Para instalar as dependências do limarka com o texlive completo (recomendado) execute no terminal:

    sudo apt-get install ruby-full pandoc pdftk poppler-utils xclip texlive-full

Para instalar as dependências do limarka com o texlive essencial execute:

    sudo apt-get install ruby-full pandoc pdftk poppler-utils xclip texlive texlive-publishers texlive-lang-portuguese texlive-latex-extra texlive-fonts-recommended texlive-xetex latexmk

# Instalação do limarka

O limarka é distribuído através de rubygem, para instalação execute:

    sudo gem install limarka

# Ferramentas adicionais

## JabRef: editor de referências

O limarka utiliza as referências no formato bibtex, recomendamos a utilização do [JabRef](https://help.ubuntu.com/community/JabRef) para editá-las:

    sudo apt-get install jabref

## Ferramenta utilizada no experimento para gravação da tela

Caso deseje participar [do experimento](https://github.com/abntex/limarka/wiki/Experimentos), instale também uma ferramenta para captura da tela do computador:

    sudo apt-get install recordmydesktop

# OSX

Acredito que a ferramenta seja fácil de executar no OSX. Agradeço se alguém testar e atualizar essas instruções com os passos para instalação nesse sistema.

**Ainda não foi testada no OS X**.

Segue alguns dicas para quem desejar testar:

- [Baixar e instalar o Homebrew](http://brew.sh/index_pt-br.html)
- [Baixar e instalar o Mactex](https://tug.org/mactex/mactex-download.html) - o abnTeX2 [já vem incluso nele](https://github.com/abntex/abntex2/wiki/InstalacaoMac).
- [Baixar e instalar o pdftk para o Mac](https://www.pdflabs.com/tools/pdftk-server/) ([link direto](https://www.pdflabs.com/tools/pdftk-the-pdf-toolkit/pdftk_server-2.02-mac_osx-10.6-setup.pkg))

- Instalar o poppler: `brew install poppler`
- Instalar o limarka: `sudo gem install limarka`
   

# Windows

Passos para instalação no Windows:

* [Baixar e instalar o MiKTeX](https://tug.org/mactex/mactex-download.html) - o abnTeX2 [será baixado e instalado automaticamente na primeira utilização](https://github.com/abntex/abntex2/wiki/InstalacaoWindows).
* [Baixar e instalar perl](http://www.activestate.com/activeperl/downloads) - necessário para execução do latexmk
* [Baixar e instalar o pdftk](https://www.pdflabs.com/tools/pdftk-server/)
* [Baixar e instalar o pandoc para Windows](https://github.com/jgm/pandoc/releases/latest)
* [Baixar e instalar o JabRef](https://www.fosshub.com/JabRef.html) ou outro editor de referências
* Baixar e instalar um editor de texto:
    * [Notepad++](https://notepad-plus-plus.org/download/).
    * Adicione um corretor ortográfico. Notepadd++: [plugin DSpellCheck](https://github.com/Predelnik/DSpellCheck/wiki/Manual)
    * Adicione um complemento para reconhecer a sintaxe do Markdown. Notepadd++: [markdown_npp_zenburn](https://github.com/Edditoria/markdown_npp_zenburn).
* [Baixar e instalar um leitor de PDF que permita a e salvar formulários](https://www.tracker-software.com/product/pdf-xchange-viewer) - o pdf-xchange-viewer é um leitor free recomendado.
* [Baixar e instalar o ruby](https://rubyinstaller.org/downloads/)
* Instalar o limarka digitando no Prompt de Comando: `gem install limarka`

**Vídeos**: [Instalação do limarka no Windows](https://www.youtube.com/playlist?list=PLG64XPQY_pWMjaXGZl7fRNV9RSpUDuIrY)

## Demora na primeira execução no Windows

No Windows a primeira compilação do latex com o MiKTeX baixará o abnTeX e todas suas dependências, o que irá demorar alguns minutos. O limarka não irá apresentar nenhuma informação disso, apenas parecerá que não responde.

Caso deseje ver o progresso dos conteúdos sendo baixados, será necessário compilar o código latex manualmente:

1. Invoque `limarka exec --no-compila-tex`
2. Invoque `latexmk --quiet --xelatex -f xxx*.tex`

**OBS**: O tempo de download será o mesmo, a diferença é apenas que o progresso será apresentado na compilação manual.

## Instalando uma Máquina Virtual com Linux e o limarka

Outra alternativa é utilizar uma máquina virtual com Linux:

Sugestões:

* Assistir o vídeo em velocidade avançada
* Este [vídeo demonstra a instalação do virtualbox](https://youtu.be/N15tJmGGBZk), seguir as instruções apenas até 2:07.
* Em seguida, em vez de criar uma máquina virtual do zero instalando um sistema do início, [recomendo baixar uma máquina com a instalação já efetuada](http://www.osboxes.org/ubuntu):
    * [Ubuntu 16.04 Xenial (Final Version) - VirtualBox (VDI) 32bit Size: 1.0GB](https://drive.google.com/file/d/0B_HAFnYs6Ur-cWV4WWdTMkIzWDA/view?usp=sharing)
    * [Ubuntu 16.04 Xenial (Final Version)- VirtualBox (VDI) 64bit Size: 1.0GB](https://drive.google.com/file/d/0B_HAFnYs6Ur-UDQyU0ZtbHlUblU/view?usp=sharing)
    * O login e a senha são apresentadas [no mesmo site](http://www.osboxes.org/ubuntu).
* Depois de baixado a máquina virtual, abra ela com o Virtual Box. Depois siga as instruções de instalação no linux normalmente.



# Referências

- https://www.ruby-lang.org/pt/documentation/installation/
- http://bundler.io
- https://help.ubuntu.com/community/LaTeX
- https://github.com/abntex/abntex2/wiki/InstalacaoLinux
- https://help.ubuntu.com/community/JabRef