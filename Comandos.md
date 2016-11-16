# Comandos

- exec
- fig

# fig

O comando `fig` gera código latex para inclusão de Figuras no texto:

## Ajuda do comando fig

```
$ limarka help fig
Usage:
  limarka fig ARQUIVO

Options:
  -i, [--interativo], [--no-interativo]  # Solicita os parâmetros de forma interativa.
  -c, [--clipboard], [--no-clipboard]    # Utiliza o conteúdo da área de transferência como o nome do arquivo.
  -l, [--legenda=LEGENDA]                # Legenda da figura.
                                         # Default: Legenda da figura.
  -f, [--fonte=FONTE]                    # Fonte da imagem.
                                         # Default: Autor.
  -r, [--rotulo=ROTULO]                  # Rótulo para ser utilizado na referenciação da figura, caso não especificado um será proposto.
  -d, [--dimensoes=one two three]        # Dimensões percentuais para redimencionar a figura. Se mais de uma dimensão for especificada será apresentado um código para inclusão da imagem para cada dimensão. Útil quando deseja experimentar diversas dimensões para a Figura. Ex: 80 90 100
                                         # Default: [100]

Description:
  Esse comando imprime (1) o código para inclusão de uma figura (2) e como referenciá-la no texto. Para as figuras serem apresentadas, em 
  conformidade com as Normas da ABNT, elas precisam serem incluídas como código Latex (abnTeX2).

```