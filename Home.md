Welcome to the limarka wiki!

# Informações técnicas

- Escreva o texto utilizando a linguagem Markdown
- O texto será convertido em Latex, através da ferramenta pandoc e templates baseados no abntex2
- O código Latex é compilado e gerado o PDF

# Utilização

1. Baixar esqueleto do trabalho
2. Compilar o trabalho

## Baixando um esqueleto de projeto

Escolha uma das opções abaixo para baixar o [esqueleto de trabalho acadêmico](https://github.com/edusantana/trabalho-academico-modelo).

### Baixando esqueleto com o git

    git archive --depth=1 git@github.com:edusantana/trabalho-academico-modelo.git
	
### Baixando esqueleto com o wget
    
	wget https://github.com/edusantana/trabalho-academico-modelo/archive/master.zip -O master.zip; unzip master.zip; rm master.zip

## Compilar o trabalho

    limarka exec


# Detalhes de implementação

*Informações desatualizadas*!

- O arquivo [trabalho-academico.md](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/trabalho-academico.md) contém o texto do trabalho.
- Os arquivos no diretório [templates](https://github.com/abntex/trabalho-academico-pandoc-abntex2/tree/master/templates) são utilizados para gerar código  Latex para ser inserido no modelo do pandoc. 
- Diversas informações são redigidas no arquivo [metadados.yaml](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/metadados.yaml)
- Algumas seções do trabalho são redigidas em arquivos separados: [anexos.md](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/anexos.md), [apendices.md](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/apendices.md) e [referencias.md](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/referencias.md).
- Tudo isso é automatizado através de tarefas `rake`, definidas no arquivo [Rakefile](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/Rakefile).
- Os diversos arquivos `.md` são utilizados na geração do PDF.
