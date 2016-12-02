# Referências

- [referencias.bib](https://github.com/abntex/trabalho-academico-limarka/blob/master/referencias.bib)

Para utilizar o JabRef com o limarka ou o abnTeX2, [é necessário configurá-lo apropriadamente](https://github.com/abntex/abntex2/wiki/JabRef).

# Estudos científicos referenciam pesquisas/trabalhos

Primeiro ponto importante é compreender que pesquisas científicas não referenciam Autores. O princípio é que nós sempre referenciamos TRABALHOS, outras pesquisas. Quando desejamos citar algum trecho de algum trabalho, nós estamos referenciando O TRABALHO.

Em outras palavras:

- De acordo com *Fulano de tal*... (**ERRADO**! Nós temos que referenciar o trabalho publicado pelo Fulano!)
- De acordo com *Fulano de tal*, "algo bem importante que ele falou" (**trabalho X**)... (**OK**, pois especificou o trabalho X)
De acordo com (trabalho X), "algo bem importante que ele falou"  (**OK**. Referenciando o trabalho.)

E nas **Referências**:

Trabalho X: destalhes sobre o trabalho e como localizá-lo.

Uma vez compreendido que referenciamos trabalhos, os detalhes sobre COMO localizar o trabalho são especificados na seção de Referências. As Normas da ABNT regem como podemos CITAR os trabalhos, e como especificar os detalhes sobre o trabalho e como localizá-lo nas Referências. A próxima seção irá comentar sobre isso.

# Sistema de referências Autor-Data vs Numérico

As Normas da ABNT (NBR 10520:2002, item 6), determina que o sistema de citações/referências podem ser de DUAS formas: **Autor-Data** ou **Numérico**. Essa escolha também determina como a seção de referências será organizada (por ordem alfabética ou ordem de citação).

Para auxiliá-lo na escola do método, recomendamos a leitura do [Capítulo 3 da documentação do abntex2cite-alf](http://linorg.usp.br/CTAN/macros/latex/contrib/abntex2/doc/abntex2cite-alf.pdf):

> **Prefira o sistema numérico, se possível**
>
> Se você está usando LaTeX, assumimos que está usando um computador. Nesse
caso, a citação no esquema autor-data é uma coisa tão arcaica e desnecessária
quanto uma régua-de-cálculo. A leitura de um texto com chamadas no sistema
autor-data é desajeitada, especialmente quando muitas referências são chamadas
de uma só vez. Você não tem absolutamente nenhum motivo para usar o sistema
autor-data já que a ABNT ``autorizou'' o uso do sistema citação numérico
por um cochilo qualquer.
>
> Por outro lado, há aqueles que se dão ao trabalho de te dar trabalho, de seguir
regras esdrúxulas na hora de escrever teses. Estes podem estar exigindo que você
use o arcaico sistema autor-data. Também pode acontecer que os examinadores da
banca, seja por que não leram a sua tese ou porque não entenderam nada
realmente (ou ambos), acabem se enroscando em picuinhas.
>
> Aí mandam você colocar todas as suas referências numéricas em formato
autor-data. Comentamos isso porque tudo isso já aconteceu e continua acontecendo 
com outras pessoas. Portanto, *esteja preparado*. 
>
>Antes de começar a escrever recomendamos verificar quais são as regras *de
fato* da sua universidade ou instituição.


**OBS**: O sistema Autor-Data é tão mais utilizado, que algumas pessoas não sabem que o sistema numérico existe!

## Escolhendo o sistema de referências

No arquivo `configuracao.pdf`, na seção "Sistema de Referências", existem duas opções de escolha: "Referências Alfabética" (com citação *Autor-Data*) ou "Referências Numérica"

![Configuração](imagens/sistema-de-referencias.png)

Veja a diferença entre os dois abaixo, na esquerda temos a citação Autor-Data e Referência ordem alfabética, à direita a citação numérica, com as referências numérica na ordem de chamada.

![](imagens/sistema-de-referencias-diferencas.png)

# Manuais do abnTeX2

- `texdoc abntex2cite-alf` [manual abntex2cite-alf.pdf](http://linorg.usp.br/CTAN/macros/latex/contrib/abntex2/doc/abntex2cite-alf.pdf)
- `texdoc abntex2cite` [manual abntex2cite-alf.pdf](http://linorg.usp.br/CTAN/macros/latex/contrib/abntex2/doc/abntex2cite.pdf)