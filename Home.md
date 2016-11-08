# Passos rápidos para utilização

A seguir são apresentados os passos rápidos para instalação e utilização do limarka.

## Instalação

[A página sobre Instalação no wiki](https://github.com/abntex/limarka/wiki/Instala%C3%A7%C3%A3o) possui detalhes sobre a instalação, os comandos recomendados são apresentados a seguir:

    sudo apt-get install ruby-full texlive-full pandoc pdftk poppler-utils
    sudo gem install limarka

## Baixando um esqueleto

Um [esqueleto](https://github.com/abntex/limarka/wiki/Esqueleto) (*modelo*) contendo os arquivos básicos para iniciar um trabalho pode ser baixado executando:

```bash
wget https://github.com/edusantana/trabalho-academico-modelo/archive/master.zip -O master.zip; unzip master.zip; rm master.zip
cd trabalho-academico-modelo-master
```

## Verificando o conteúdo do trabalho

Inspecione o arquivo `trabalho_academico.md` com seu editor de texto preferido:

    gedit trabalho_academico.md&

## Gerando o PDF (compilação)

    limarka exec

## Abrindo o PDF

    xdg-open trabalho_academico.pdf

# Próximos passos 

## Para usuários

- [Arquivos](https://github.com/abntex/limarka/wiki/Arquivos)
- [Sintaxe](https://github.com/abntex/limarka/wiki/Sintaxe)
- [Editores](https://github.com/abntex/limarka/wiki/Editores)

## Para usuários avançados

- [Configuração YAML](https://github.com/abntex/limarka/wiki/ConfiguracaoYAML)
- [Templates](https://github.com/abntex/limarka/wiki/Templates)

## Para desenvolvedores

- [Desenvolvimento](https://github.com/abntex/limarka/wiki/Desenvolvimento)


# Detalhes de implementação

*Informações desatualizadas*!

- O arquivo [trabalho-academico.md](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/trabalho-academico.md) contém o texto do trabalho.
- Os arquivos no diretório [templates](https://github.com/abntex/trabalho-academico-pandoc-abntex2/tree/master/templates) são utilizados para gerar código  Latex para ser inserido no modelo do pandoc. 
- Diversas informações são redigidas no arquivo [metadados.yaml](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/metadados.yaml)
- Algumas seções do trabalho são redigidas em arquivos separados: [anexos.md](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/anexos.md), [apendices.md](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/apendices.md) e [referencias.md](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/referencias.md).
- Tudo isso é automatizado através de tarefas `rake`, definidas no arquivo [Rakefile](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/Rakefile).
- Os diversos arquivos `.md` são utilizados na geração do PDF.
