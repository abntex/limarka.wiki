
# Geração automática do PDF ao editar o arquivo texto

O modelo oficial possui permite a geração automática do PDF ao salvar as alterações dos arquivos.

Requer que a ferramenta `pdfgrep` esteja instalada. 

A [partir da versão 0.8.0](https://github.com/abntex/limarka/issues/141) a instalação do limarka instala as dependência dos gems `guard` e `guard-shell`. Para iniciá-los execute o comando `guard` (ignore os erros):

```
$ guard 
Expected string default value for '--listen-on'; got false (boolean)
WARN: Unresolved specs during Gem::Specification.reset:
      ffi (>= 0.5.0)
WARN: Clearing out unresolved specs.
Please report a bug if this causes problems.
10:12:45 - INFO - Guard is now watching at '/home/eduardo/w/abnt/trabalho-academico-modelo'
[1] guard(main)> 

```

Agora edite e salve as alterações de qualquer arquivo `*.md` (pode ser `trabalho-academico.md`) e **aguarde** a geração do PDF que será iniciada automaticamente. O mesmo ocorre se o arquivo `configuracao.pdf` for alterado.

As regras da geração também exibem alguns possíveis erros encontrados no pdf após geração, como por exemplo a citação de referências não cadastradas no arquivo bib.

A configuração da geração automática é realizada no arquivo [Guardfile](https://github.com/abntex/trabalho-academico-limarka/blob/master/Guardfile). Caso deseje compreender seu funcionamento consulte:

- https://github.com/guard/guard-shell#readme
- https://github.com/guard/guard#readme

<!--
# Compilação automática com o Docker

Com o Docker, a compilação automática é acionada através do seguinte comando:

```
$ docker run -it --mount src=`pwd`,target=/trabalho,type=bind --entrypoint guard edusantana/limarka
18:37:32 - INFO - Guard is now watching at '/trabalho'
[1] guard(main)> 
```

Caso você altera algum arquivo, a compilação é iniciada automaticamente:

```
$ docker run -it --mount src=`pwd`,target=/trabalho,type=bind --entrypoint guard edusantana/limarka
18:37:32 - INFO - Guard is now watching at '/trabalho'
18:39:52 trabalho-academico.md foi alterado. Iniciando geracao do PDF
18:40:11 trabalho-academico.md compilacao terminou.
[1] guard(main)> 

```

-->

# Em caso de erro

Em caso de erro o comando `pdfgrep` é utilizado para tentar imprimir os principais erros.