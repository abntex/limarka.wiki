# Customizações Latex

As customizações devem ser realizadas no arquivo `latexcustomizacao.sty`. Caso você necessite importar pacotes Latex ou sobrescrever comandos, adicione os códigos nesse arquivo.

# Customizando a capa

Um exemplo de customização de uma capa e folha de rosto pode ser vista [nessas linhas](https://github.com/limarka/usp-pps-trabalho-academico-limarka/blob/ca5f8a15d09a7e8b9597e64c63c7e21b9ebbbead/abntex2uspppge.sty#L27-L107). As instruções para compreender a criação de uma customização Latex no abntex2 pode ser consultada [no wiki do abntex2](https://github.com/abntex/abntex2/wiki/ComoCustomizar).

As customizações devem ser realizadas no arquivo `latexcustomizacao.sty`.

# Diminuindo espaçamento entre figura e legenda

Para alterar o espaçamento das legendas, adicionar em `latexcustomizacao.sty`:


```latex
\usepackage{caption}
\captionsetup{aboveskip=-5pt}
```