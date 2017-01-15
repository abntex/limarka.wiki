# Acessando ao conteúdo do wiki off-line

Os wikis no github utilizando o [gollum](https://github.com/gollum/gollum).

O wiki pode ser baixado (clonado) para ser acessado off-line.

Clonando o wiki:

    git clone git@github.com:abntex/limarka.wiki.git wiki

Para isso, primeiro instalse os seguintes conteúdos:

    sudo apt-get install cmake
    sudo gem install gollum-rugged_adapter

Depois, execute:

    gollum --adapter rugged

Um servidor WEB será executado e você poderá acessar o wiki.
