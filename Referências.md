O limarka utiliza o mesmo sistema do Latex para elaborar as referências e citá-las no texto.

# Banco de dados de referências

No limarka as referências deverão ser cadastradas no arquivo [referencias.bib](https://github.com/abntex/trabalho-academico-limarka/blob/master/referencias.bib).

Você poderá utilizar um editor de referências especializado (recomendado) ou editar as referências manualmente.

# Editores de referências

O wiki do abnTeX2 provém informações úteis sobre editores de referências que você pode consultá-la.

- [O JabRef é o editor recomendado, mas é necessário configurá-lo apropriadamente](https://github.com/abntex/abntex2/wiki/JabRef) para utilizá-lo com limarka e o abnTeX2. 

# Algumas palavras sobre as referências e citações

## Estudos científicos referenciam pesquisas/trabalhos

Primeiro ponto importante é compreender que pesquisas científicas não referenciam Autores. Nós referenciamos TRABALHOS, outras pesquisas ou fontes. Quando desejamos citar algum trecho de alguma fonte, nós estamos referenciando O TRABALHO.

Por exemplo:

- De acordo com *Fulano de tal*... (**ERRADO**! Nós temos que referenciar o trabalho publicado pelo Fulano!)
- De acordo com *Fulano de tal*, "algo bem importante que ele falou" (**trabalho X**)... (**OK**, pois especificou o trabalho X)
De acordo com (trabalho X), "algo bem importante que ele falou"  (**OK**. Referenciando o trabalho.)

E nas **Referências**:

Trabalho X: destalhes sobre o trabalho e como localizá-lo.

Uma vez compreendido que referenciamos trabalhos, os detalhes sobre COMO localizar o trabalho são especificados na seção de Referências. As Normas da ABNT rege como produzir a seção de referências e como citar trechos das fontes do texto.

# Sistema de referências Autor-Data vs Numérico

Por que estamos falando sobre isso? As Normas da ABNT (NBR 10520:2002, item 6), determina que o sistema de citações/referências podem ser de DUAS formas: **Autor-Data** ou **Numérico**. Essa escolha também determina como a seção de referências será organizada (por ordem alfabética ou ordem de citação). Você deverá escolher qual dessas formas utilizará em seu trabalho.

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


**OBS**: No entanto, o sistema Autor-Data é tão mais utilizado, que algumas pessoas não sabem que o sistema numérico existe!

# Configurando as referências e citações no limarka

No arquivo `configuracao.pdf`, na seção "Sistema de Referências", existem duas opções de escolha: "Referências Alfabética" (com citação *Autor-Data*) ou "Referências Numérica"

![Configuração](imagens/sistema-de-referencias.png)

Veja a diferença entre os dois abaixo, na esquerda temos a citação Autor-Data e Referência ordem alfabética, à direita a citação numérica, com as referências numérica na ordem de chamada.

![](imagens/sistema-de-referencias-diferencas.png)

# Manuais do abnTeX2

Como o limarka utilizar o abnTeX2, seus manuais são ótimas fontes documentação sobre a elaboração de referências:

- `texdoc abntex2cite-alf` [manual abntex2cite-alf.pdf](http://linorg.usp.br/CTAN/macros/latex/contrib/abntex2/doc/abntex2cite-alf.pdf)
- `texdoc abntex2cite` [manual abntex2cite.pdf](http://linorg.usp.br/CTAN/macros/latex/contrib/abntex2/doc/abntex2cite.pdf)

[![Próxima página](imagens/proxima-pagina.png)](Adicionando-referências)
