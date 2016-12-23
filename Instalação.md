* [Linux](#linux)
* [OS X](#osx)
* [Windows](#windows)

# Linux

O método de instalação a seguir foi testado em [uma máquina virtual com o Ubuntu 16.04 Xenial (Final Version), 64 bits](http://www.osboxes.org/ubuntu/).



# Instalação do limarka

O limarka é distribuído através de rubygem, para instalação execute:

    sudo gem install limarka

# Ferramentas adicionais

## JabRef: editor de referências

O limarka utiliza as referências no formato bibtex, recomendamos a utilização do [JabRef](https://help.ubuntu.com/community/JabRef) para editá-las:

    sudo apt-get install jabref



## Demora na primeira execução no Windows

No Windows a primeira compilação do latex com o MiKTeX baixará o abnTeX e todas suas dependências, o que irá demorar alguns minutos. O limarka não irá apresentar nenhuma informação disso, apenas parecerá que não responde.

Caso deseje ver o progresso dos conteúdos sendo baixados, será necessário compilar o código latex manualmente:

1. Invoque `limarka exec --no-compila-tex`
2. Invoque `latexmk --quiet --xelatex -f xxx*.tex`

**OBS**: O tempo de download será o mesmo, a diferença é apenas que o progresso será apresentado na compilação manual.




# Referências

- https://www.ruby-lang.org/pt/documentation/installation/
- http://bundler.io
- https://help.ubuntu.com/community/LaTeX
- https://github.com/abntex/abntex2/wiki/InstalacaoLinux
- https://help.ubuntu.com/community/JabRef
