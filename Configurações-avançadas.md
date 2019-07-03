## Alterar a fonte do texto

O AbnTeX2 utiliza a fonte padrão do Latex. Para alterar a fonte, basta incluir o pacote da fonte deseja. Por exemplo, para utilizar Times new roman adicione o seguinte código Latex em `templates/trabalho-academico.latex`:

```tex
\usepackage{times}
```

## Notas de rodapé

Para utilizar [notas de rodapé contínuas](http://tex.stackexchange.com/questions/10448/continuous-footnote-numbering) (sem reiniciar por capítulo) adicione o seguinte código Latex em `templates/trabalho-academico.latex`:

```tex
\usepackage{chngcntr}
\counterwithout{footnote}{chapter}
```

## Escrevendo texto em grego

Adicionar em `latexcustomizacao.sty`:

```tex
\usepackage{ucs}
```

Inclua o idioma grego (`greek`) no template. Edite `templates/trabalho-academico.latex`:

```tex
  % -- opções do pacote babel --
  greek,     % adicionando suporte ao idioma grego
  english,			% idioma adicional para hifenização
  french,				% idioma adicional para hifenização
  spanish,			% idioma adicional para hifenização
  brazil				% o último idioma é o principal do documento
  ]{abntex2}
```

No arquivo de texto:  

```
# Testando grego

Escrevendo em grego: \textgreek{Texto legal} aqui.
```

![texto em grego](https://files.gitter.im/abntex/limarka/SN6t/Captura-de-tela-de-2017-06-28-20-16-10.png)

Para mais detalhes consulte a [documentação oficial](ftp://ftp.dante.de/tex-archive/language/greek/doc/usage.pdf).

# Filtros pandoc

**Versão**: A partir da versão **v19.7**

Agora é possível utilizar filtros pandoc:

```
limarka exec --filtros filtro1 filtro2 filtron
limarka exec --filtros-lua filtro1.lua filtro2.lua filtroN.lua
```