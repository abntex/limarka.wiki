[Existe um vídeo apresentado a instalação no Linux](https://www.youtube.com/watch?v=loDwpKsT6Do&list=PLTnAY6TvPRKK6OgGYy3UA0oFdfCfRZesY&index=1), recomendo assistir em velocidade rápida.

As instruções apresentadas aqui são para o Linux Ubuntu, a instalação em outros sistemas ocorre de forma similar.

# Dependências

**OBS**: Recomenda-se [instalar a última versão do pandoc manualmente](http://pandoc.org/installing.html#linux). A partir da versão `v0.7.1` o limarka requer pandoc >= `v1.19.1`.

**OBS**: A instalação do texlive (completo ou essencial) costuma demorar vários minutos, ou até horas, dependendo da sua conexão com a internet.

Para instalar as dependências do limarka com o texlive completo (recomendado) abra um terminal e execute nele:

    sudo apt-get install ruby-full pandoc pdftk poppler-utils xclip latexmk texlive-full

Para instalar as dependências do limarka com o texlive essencial abra um terminal e execute nele:

    sudo apt-get install ruby-full pandoc pdftk poppler-utils xclip latexmk texlive texlive-publishers texlive-lang-portuguese texlive-latex-extra texlive-fonts-recommended texlive-xetex 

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