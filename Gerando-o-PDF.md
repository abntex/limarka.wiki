A geração do PDF consiste em invocar o limarka no diretório do projeto. O conteúdo do arquivo [trabalho-academico.md](https://raw.githubusercontent.com/abntex/trabalho-academico-limarka/master/trabalho-academico.md) será utilizado para gerar o PDF.

# Invocando o limarka

Existem duas formas de invocar o limarka: através do menu interativo (mais fácil) ou através da linha de comando, escolha uma das delas.

## Invocando o limarka através do menu interativo

Um menu interativo foi criado para facilitar a execução do limarka. Ao iniciá-lo ele apresenta ao usuário os comandos disponíveis suas descrições:

```
+------------+---------------------------------------------+
|             Menu interativo - limarka v0.6.0             |
|      /home/eduardo/w/abnt/trabalho-academico-modelo      |
+------------+---------------------------------------------+
| Comando    | Descrição                                   |
+------------+---------------------------------------------+
| exec       | Executa o limarka.                          |
| figura     | Imprime código para adição de Figura.       |
| tabela     | Imprime código para adição de Tabela.       |
| cronograma | Imprime código para inclusão de Cronograma. |
| rascunho   | Executa o limarka lendo de rascunho.md      |
| web        | Imprime o endereço da documentação online.  |
| menu       | Imprime esse menu.                          |
| sair       | Termina o menu interativo.                  |
+------------+---------------------------------------------+
? [exec, figura, tabela, cronograma, rascunho, web, menu, sair] 
```

O modelo oficial disponibiliza os seguintes arquivos que podem ser executados para iniciar o menu interativo nos respectivos sistemas operacionais:

- `menu-interativo.bat` - para o Windows.
- `menu-interativo.sh` - para o Linux e OS X.

![menu-interativo-no-windows](https://cloud.githubusercontent.com/assets/3603111/21506375/7dad7818-cc4e-11e6-9877-fb21c6579379.png)

O menu fica aguardando que o usuário digite qual comando deseja executar. Digite `exec` para executar o limarka.

# Invocando o limarka através da linha de comando

Para os usuários que preferem linhas de comando, abra um terminal (*prompt de comando* no Windows) e **dentro do diretório do projeto** e digite o seguinte comando para acessar a ajuda dos comandos:

    limarka help exec

Para gerar o PDF do trabalho (com base no conteúdo do arquivo `trabalho-academico.md`) execute o comando:

    limarka exec

## Utilizando o docker

Caso esteja utilizando o docker, digite:

```bash
docker run --mount src=`pwd`,target=/trabalho,type=bind edusantana/limarka exec
```

> No windows troque `` `pwd` `` pelo direitório atual (sem espaços)

# Abrindo o PDF gerado

Após a execução do limarka o arquivo PDF do seu trabalho deve ter sido gerado, de acordo com as alterações que você realizou na etapa anterior. [Abra o arquivo PDF gerado](https://github.com/abntex/limarka/wiki/Estrutura-de-arquivos#pdf-do-trabalho-gerado) para verificar seu conteúdo.

No Windows clique duas vezes no arquivo PDF gerado na pasta do projeto no Explorer.

## Abrindo o PDF no Ubuntu

Caso você esteja utilizando linhas de comando no Ubuntu, o comando `xdg-open` é útil para abrir o pdf gerado:

    xdg-open x*.pdf

Você também pode abrir no gerenciador de arquivos.

# Compilação automática

- Consulte também: [[Compilação automática]]

[![Próxima página](imagens/proxima-pagina.png)](Chat-do-limarka)
