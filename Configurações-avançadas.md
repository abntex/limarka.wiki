## Notas de rodapé

Para utilizar [notas de rodapé contínuas](http://tex.stackexchange.com/questions/10448/continuous-footnote-numbering) (sem reiniciar por capítulo) adicione o seguinte código Latex em `templates/trabalho-academico.latex`:

```tex
\usepackage{chngcntr}
\counterwithout{footnote}{chapter}
```