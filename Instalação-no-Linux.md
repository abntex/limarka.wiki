[Existe um vídeo apresentado a instalação no Linux](https://www.youtube.com/watch?v=loDwpKsT6Do&list=PLTnAY6TvPRKK6OgGYy3UA0oFdfCfRZesY&index=1), recomendo assistir em velocidade rápida.

As instruções apresentadas aqui são para o Linux Ubuntu, a instalação em outros sistemas ocorre de forma similar.

# Instalação utilizando container Docker

O [docker](https://www.docker.com) é uma ferramenta que permite executar um aplicativo dentro de um container, similar a uma máquina virtual, mas de forma 

O método de instalação utilizando um Docker é o mais recomendado, uma vez que não afeta o seu sistema. A solução consiste em baixar e utilizar uma imagem Docker com o limarka e todas as dependências, inclusive o LatexLive 2017 completo.

- [Instalação do Docker](https://docs.docker.com/engine/installation/)
- Baixando imagem do limarka com TexLive 2017 completo (4 GB):

```
docker pull edusantana/limarka
```

- Verificando instalação:

```
$ docker run edusantana/limarka
Commands:
  limarka configuracao help  # Exporta e atualiza configurações
  limarka cronograma         # Imprime código para facilitar elaboração de Cr...
  limarka exec               # Executa o sistema para geração do documento la...
  limarka fig ARQUIVO        # Imprime códigos para inclusão de imagens em co...
  limarka help [COMMAND]     # Describe available commands or one specific co...
  limarka importa ARQUIVO    # Cria um arquivo trabalho-academico.md com o co...
  limarka menu               # Inicia um menu interativo, aceita TAB para aut...
  limarka ref                # Adiciona ou referencia bibliografia
  limarka tab                # Imprime códigos para inclusão de tabelas em co...
```

# Dependências (instalação no sistema)

Caso não deseje utilizar o docker (altamente recomendado, siga as instruções a seguir para instalar o limarka no sistema).

**OBS**: Recomenda-se [instalar a última versão do pandoc manualmente](http://pandoc.org/installing.html#linux). A partir da versão `v0.7.1` o limarka requer pandoc >= `v1.19.1`.

**OBS**: A instalação do texlive (completo ou essencial) costuma demorar vários minutos, ou até horas, dependendo da sua conexão com a internet.

Para instalar as dependências do limarka com o texlive completo (recomendado) abra um terminal e execute nele:

    sudo apt-get install ruby-full pandoc pdftk poppler-utils xclip latexmk texlive-full make gcc

Para instalar as dependências do limarka com o texlive essencial abra um terminal e execute nele:

    sudo apt-get install ruby-full pandoc pdftk poppler-utils xclip latexmk texlive texlive-publishers texlive-lang-portuguese texlive-latex-extra texlive-fonts-recommended texlive-xetex make gcc

## Arch Linux

No arch linux o processo é um pouco diferente. É preciso duas etapas: uma com pacotes no repositório oficial e outra com o repositório da comunidade (AUR).

1. Instalando pacotes do repositório oficial:

    <code>sudo pacman -S ruby pandoc poppler xclip texlive-core texlive-bin texlive-latexextra</code>

2. Instalando pacotes do AUR (repositório da comunidade):

    <code>yaourt -S pdftk-bin abntex2</code>

**OBS:** Utilizamos o gerenciador de pacotes *yaourt* apenas como um exemplo. Sobre pacotes **AUR**, [leia a documentação](https://wiki.archlinux.org/index.php/Arch_User_Repository) do Arch Linux.

**OBS:** Recomenda-se utilizar o pacote <code>pdftk-bin</code> ao invés do <code>pdftk</code>, pois tem a compilação mais rápida e atende às necessidades do Limarka.

# Limarka

## Checando dependências

Antes de prosseguir, certifique-se que todas as dependências estão instaladas:

```
pandoc --version
xelatex --version 
atexmk --version
pdftk --version 
ruby --version

```

**OBS**: Atenção especial deve ser dada a versão do pandoc, que deve ser superior ou igual a **1.19.1**.


## Instalando o limarka

Para instalar o limarka digite em um terminal:

    sudo gem install limarka
    
Esse é o mesmo comando para atualizar o limarka, caso possua uma versão anterior instalada.

## Verificando instalação

```
$ limarka --version
limarka 0.8.0
pandoc 1.19.2.1
Compiled with pandoc-types 1.17.0.4, texmath 0.9, skylighting 0.1.1.4
Default user data directory: /home/eduardo/.pandoc
Copyright (C) 2006-2016 John MacFarlane
Web:  http://pandoc.org
This is free software; see the source for copying conditions.
There is no warranty, not even for merchantability or fitness
for a particular purpose.
ruby 2.4.0p0 (2016-12-24 revision 57164) [x86_64-linux]

pdftk 2.02 a Handy Tool for Manipulating PDF Documents
Copyright (c) 2003-13 Steward and Lee, LLC - Please Visit: www.pdftk.com
This is free software; see the source code for copying conditions. There is
NO warranty, not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

Latexmk, John Collins, 1 January 2015. Version 4.41
XeTeX 3.14159265-2.6-0.99992 (TeX Live 2015/Debian)
kpathsea version 6.2.1
Copyright 2015 SIL International, Jonathan Kew and Khaled Hosny.
There is NO warranty.  Redistribution of this software is
covered by the terms of both the XeTeX copyright and
the Lesser GNU General Public License.
For more information about these matters, see the file
named COPYING and the XeTeX source.
Primary author of XeTeX: Jonathan Kew.
Compiled with ICU version 55.1; using 55.1
Compiled with zlib version 1.2.8; using 1.2.8
Compiled with FreeType2 version 2.5.5; using 2.5.5
Compiled with Graphite2 version 1.3.6; using 1.3.6
Compiled with HarfBuzz version 1.0.1; using 1.0.1
Compiled with libpng version 1.6.17; using 1.6.17
Compiled with poppler version 0.41.0
Compiled with fontconfig version 2.11.1; using 2.11.94
```

As versões mostradas provavelmente serão diferentes das suas, mas certifique-se que elas atendem as configurações mínimas.

# Editores de texto

O linux possui vários editores de texto que podem ser utilizados:

- gedit (vá vem instalado no Ubuntu, fácil utilização)
- emacs, com [markdown-mode](http://jblevins.org/projects/markdown-mode/) e flyspell é fantástico.
- vim
- sublime
- [atom](https://atom.io) (excelente para edição de código, porém **não recomendado** porque não possui corretor ortográfico para português)

# Editores de referências

Escolha apenas um desses:

- [JabRef](https://github.com/abntex/abntex2/wiki/JabRef), siga as instruções dessa página para instalar e configurar o JabRef para utilização com o limarka (em conjunto com o abnTeX2).

        sudo apt-get install jabref

- [Mendeley](https://www.mendeley.com/): não é um editor, mas é capaz de exportar as referências para o formato bibtex, utilizado pelo limarka.

- [Docear](http://www.docear.org/): é um *suite* de pesquisa, recomendado apenas para usuários com bastante afinidade com informática. Ele possui um JabRef incorporado dentro dele.

# Leitores de PDF

O Evince, leitor de PDF padrão do Ubuntu, pode ser utilizado. Na realidade o limarka é intensivamente testado com ele.

Um leitor mais completo é o [pdf-xchange-viewer](https://www.tracker-software.com/product/pdf-xchange-viewer), que pode ser instalado no Linux através do wine. É o leitor recomendado caso tenha optado por gerir as referências com o Docear.

[![Próxima página](imagens/proxima-pagina.png)](Baixando-um-modelo-de-projeto)