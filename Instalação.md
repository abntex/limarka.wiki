# Instalação

Or install it yourself as:

    $ gem install limarka

## Instalando Dependências 

- ruby
- bundle

É nessário que o ruby e o bundle estejam instalados no sistema previamente para instalação do limarka.

- pandoc
- texlive (contém o abnTeX2)
- pdftk
- pdftotext (poppler-utils)

    sudo apt-get install pandoc texlive pdftk pdftotext

## Dependências de desenvolvimento

- libreoffice (para execução de alguns testes)

# Instalação a partir do ubuntu 16.04

Para detalhar o método de instalação, [um máquina virtual com o Ubuntu 16.04 Xenial (Final Version)](http://www.osboxes.org/ubuntu/) foi escolhida para instalação, segue os passos de instalação:

## ruby

Fonte: https://www.ruby-lang.org/pt/documentation/installation/

```bash
$ sudo apt-get install ruby-full
```
## bundle

    $ sudo gem install bundler

Fonte: http://bundler.io

## Latex, Abntex, Xelatex, latexmk

     sudo apt-get install texlive-publishers texlive-lang-portuguese texlive-latex-extra texlive-fonts-recommended texlive-xetex latexmk

   sudo apt-get install texlive-full

Fontes: https://help.ubuntu.com/community/LaTeX, https://github.com/abntex/abntex2/wiki/InstalacaoLinux

## Ferramentas diversas

    sudo apt-get install ruby-full texlive texlive-xetex texlive-publishers latexmk pandoc pdftk poppler-utils

    sudo gem install bundler limarka