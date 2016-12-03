# Instalação

O método de instalação a seguir foi testado em [uma máquina virtual com o Ubuntu 16.04 Xenial (Final Version), 64 bits](http://www.osboxes.org/ubuntu/).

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

Para instalar as dependências do limarka com o texlive completo (recomendado) execute:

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

## Alias `lm`

Você também pode criar uma *alias* para executar o limarka digitando apenas `lm` em vez de `limarka`. Para isso adicione a seguinte linha ao seu arquivo `.bashrc` ou `.bash_aliases` (recomendado se existir):

    alias lm=limarka



# Referências

- https://www.ruby-lang.org/pt/documentation/installation/
- http://bundler.io
- https://help.ubuntu.com/community/LaTeX
- https://github.com/abntex/abntex2/wiki/InstalacaoLinux
- https://help.ubuntu.com/community/JabRef