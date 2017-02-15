# Geração automática do PDF ao editar o arquivo texto

O modelo oficial possui permite a geração automática do PDF ao alterar (salvar) um arquivo.

Para isso é necessário instalar o guard:

    sudo gem install guard
    sudo gem install guard-shell

Em seguida execute o `guard` (ignore os erros):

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

A configuração da geração automática é realizada no arquivo [Guardfile](https://github.com/abntex/trabalho-academico-limarka/blob/master/Guardfile). Caso deseje compreender seu funcionamento consulte:

- https://github.com/guard/guard-shell#readme
- https://github.com/guard/guard#readme

