# Instalação

## Dependências

O Limarka possui as seguintes dependências:

- ruby (`ruby-full`)
- texlive (`texlive`)
- abntex2 (`texlive-publishers texlive-lang-portuguese texlive-latex-extra texlive-fonts-recommended`)
- xelatex (`texlive-xetex`)
- latexmk (`latexmk`)
- pandoc (`pandoc`)
- pdftk (`pdftk`)
- pdftotext (`poppler-utils`)

Para instalar as dependências do limarka execute:

    sudo apt-get install ruby-full texlive texlive-xetex texlive-publishers latexmk pandoc pdftk poppler-utils
texlive-lang-portuguese texlive-latex-extra texlive-fonts-recommended texlive-xetex latexmk

    sudo gem install limarka

## Dependências de desenvolvimento

As dependências de desenvolvimento são:

- bundler
- libreoffice (para execução de alguns testes)

    sudo gem install bundler

# Instalação a partir do ubuntu 16.04

O método de instalação foi testado em [uma máquina virtual com o Ubuntu 16.04 Xenial (Final Version)](http://www.osboxes.org/ubuntu/).

# Referências

- https://www.ruby-lang.org/pt/documentation/installation/
- http://bundler.io

## Latex, Abntex, Xelatex, latexmk

     sudo apt-get install texlive-publishers texlive-lang-portuguese texlive-latex-extra texlive-fonts-recommended texlive-xetex latexmk

   sudo apt-get install texlive-full

Fontes: https://help.ubuntu.com/community/LaTeX, https://github.com/abntex/abntex2/wiki/InstalacaoLinux

## Ferramentas diversas

    sudo apt-get install ruby-full texlive texlive-xetex texlive-publishers latexmk pandoc pdftk poppler-utils

    sudo gem install bundler limarka