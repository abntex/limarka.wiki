Esta página contém soluções **fora da ABNT**.

## Imagens sem fonte {#sem-fonte}

A ABNT exige a especificação das fontes das ilustrações, mesmo quando elas são elaboradas pelo autor.

Para criar imagens, com legenda no topo e sem fonte:

No arquivo `latexcustomizacao.sty`:

```tex
\usepackage{floatrow}
\floatsetup[table]{capposition=top}
\floatsetup[figure]{capposition=top}
```

No arquivo `trabalho-academico.md`:

```markdown
![Pássaro com as cores da bandeira do Brasil](imagens/passaro.jpg){#passaro width=40%}

```

Perceba a ausência do termo `Fonte:` abaixo da figura.

Como ela será apresentadas:

![legenda-no-top](https://user-images.githubusercontent.com/3603111/27974493-8e6a3bd2-6334-11e7-93bb-8802f7bfaf0e.png)

