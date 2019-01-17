[Existe um vídeo apresentado a instalação no Linux](https://www.youtube.com/watch?v=loDwpKsT6Do&list=PLTnAY6TvPRKK6OgGYy3UA0oFdfCfRZesY&index=1), recomendo assistir em velocidade rápida.

As instruções apresentadas aqui são para o Linux Ubuntu, a instalação em outros sistemas ocorre de forma similar.

<!--
# Utilizando Docker

Atualmente, a [utilização do limarka através do docker](Limarka-com-Docker) é a alternativa mais recomendada.
-->

# Dependências (instalação no sistema)

**OBS**: A partir de 2019, a versão oficial de latex limarka deixou de ser o texlive (4 GB) e passou a ser **TinyTeX (183 mb)**.

**OBS para usuários do Ubuntu 18.04**: O pacote pdftk está [faltando](https://bugs.launchpad.net/ubuntu/+source/pdftk/+bug/1757314) no repositório oficial. Uma alternativa é adicionar um repositório que contém um fork do pacote: `sudo add-apt-repository ppa:malteworld/ppa`, atualizar as dependências `sudo apt update` e continuar com uma das opções abaixo. [Pretendemos no futuro não precisar mais dele](https://github.com/abntex/limarka/issues/169).

## pandoc

**OBS**: Deve-se instalar a última versão do pandoc [manualmente](http://pandoc.org/installing.html#linux). Não utilize a da sua distribuição.

Vá para [a página de releases do pandoc](https://github.com/jgm/pandoc/releases/latest) e baixe a última versão e instale. Exemplo:

    wget https://github.com/jgm/pandoc/releases/download/2.5/pandoc-2.5-1-amd64.deb
    sudo dpkg -i pandoc-*.deb

## Instalação com o TinyTeX (recomendado e experimental)

Desde 2019 atualizamos os testes para funcionar com o [tinytex](https://yihui.name/tinytex/), que é um distribuição menor do texlive. Para instalar, execute:

    wget -qO- "https://yihui.name/gh/tinytex/tools/install-unx.sh" | sh

Instalação manual dos pacotes latex:

    tlmgr install memoir abntex2 lastpage microtype lipsum pdfpages ifetex textcase enumitem xcolor babel-portuges listings

Instalação das demais dependências:

    sudo apt-get install ruby-full pdftk poppler-utils xclip make gcc

Próximo passo: [verificar instalação](#Limarka)

## Instalação com o texlive

**OBS**: A instalação do texlive (completo ou essencial) costuma demorar vários minutos, ou até horas, dependendo da sua conexão com a internet. Porém você não precisará se preocupar de instalar qualquer outro pacote manualmente.

Para instalar as dependências do limarka com o texlive completo (4 GB) abra um terminal e execute nele:

    sudo apt-get install ruby-full pdftk poppler-utils xclip latexmk texlive-full make gcc

Para instalar as dependências do limarka com o texlive essencial abra um terminal e execute nele:

    sudo apt-get install ruby-full pdftk poppler-utils xclip latexmk texlive texlive-publishers texlive-lang-portuguese texlive-latex-extra texlive-fonts-recommended texlive-xetex make gcc

## Arch Linux

No arch linux o processo é um pouco diferente. É preciso duas etapas: uma com pacotes no repositório oficial e outra com o repositório da comunidade (AUR).

1. Instalando pacotes do repositório oficial:

    <code>sudo pacman -S ruby pandoc poppler xclip texlive-core texlive-bin texlive-latexextra</code>

2. Instalando pacotes do AUR (repositório da comunidade):

    <code>yaourt -S pdftk-bin abntex2</code>

**OBS:** Utilizamos o gerenciador de pacotes *yaourt* apenas como um exemplo. Sobre pacotes **AUR**, [leia a documentação](https://wiki.archlinux.org/index.php/Arch_User_Repository) do Arch Linux.

**OBS:** Recomenda-se utilizar o pacote <code>pdftk-bin</code> ao invés do <code>pdftk</code>, pois tem a compilação mais rápida e atende às necessidades do Limarka.

## Ubuntu 17.10.1

[Foi notificado](https://github.com/abntex/limarka/issues/160) que nesse sistema as bibliotecas `libffi6 libffi-dev` também são necessárias para compilação.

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

## Instalando o limarka

Para instalar o limarka digite em um terminal:

    sudo gem install limarka
    
Esse é o mesmo comando para atualizar o limarka, caso possua uma versão anterior instalada.

## Verificando instalação

```
$ limarka check
OK.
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

### Incompatibilidade do pandoc

```
$ limarka check
Traceback (most recent call last):
	11: from /home/eduardo/.rvm/gems/ruby-2.5.1/bin/ruby_executable_hooks:15:in `<main>'
	10: from /home/eduardo/.rvm/gems/ruby-2.5.1/bin/ruby_executable_hooks:15:in `eval'
	 9: from /home/eduardo/.rvm/gems/ruby-2.5.1/bin/limarka:23:in `<main>'
	 8: from /home/eduardo/.rvm/gems/ruby-2.5.1/bin/limarka:23:in `load'
	 7: from /home/eduardo/.rvm/gems/ruby-2.5.1/gems/limarka-0.8.0/exe/limarka:10:in `<top (required)>'
	 6: from /home/eduardo/.rvm/gems/ruby-2.5.1/gems/thor-0.20.0/lib/thor/base.rb:466:in `start'
	 5: from /home/eduardo/.rvm/gems/ruby-2.5.1/gems/thor-0.20.0/lib/thor.rb:387:in `dispatch'
	 4: from /home/eduardo/.rvm/gems/ruby-2.5.1/gems/thor-0.20.0/lib/thor/invocation.rb:126:in `invoke_command'
	 3: from /home/eduardo/.rvm/gems/ruby-2.5.1/gems/thor-0.20.0/lib/thor/command.rb:27:in `run'
	 2: from /home/eduardo/.rvm/gems/ruby-2.5.1/gems/limarka-0.8.0/lib/limarka/cli.rb:30:in `check'
	 1: from /home/eduardo/.rvm/gems/ruby-2.5.1/gems/limarka-0.8.0/lib/limarka/check.rb:23:in `check'
/home/eduardo/.rvm/gems/ruby-2.5.1/gems/limarka-0.8.0/lib/limarka/check.rb:33:in `verifica_compatibilidade': Versão incompatível do pandoc. Versão compatível: 1.19.1 <= Versão < 2.0.0 (Limarka::VersaoIncompativelError)
```

Caso a versão do pandoc não for compatível, você poderá ver o erro acima. Instale a versão apropriada e tudo funcionará.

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
