Para citar uma referência ela [necessita está cadastrada no arquivo referencias.bib](https://github.com/abntex/limarka/wiki/Adicionando-refer%C3%AAncias).

A citação de referências utiliza o mecanismo do Latex. Quando uma referência está cadastrada, utilizamos o primeiro elemento (a chave) com o comando \cite.

Para detalhes sobre como realizar citações consulte as seguintes documentações:

- `texdoc abntex2cite` [manual abntex2cite.pdf](http://linorg.usp.br/CTAN/macros/latex/contrib/abntex2/doc/abntex2cite.pdf)
- `texdoc abntex2cite-alf` [manual abntex2cite-alf.pdf](http://linorg.usp.br/CTAN/macros/latex/contrib/abntex2/doc/abntex2cite-alf.pdf)

# Resumo

- `\cite[p. PÁG]{chave}`. **Exemplo**: `\cite[p. 15]{sobrenomeANO}`.


```
> Para realizar uma citação direta (com mais de três linhas), 
basta iniciar a linha com o símbolo '>'. Este parágrafo seria apresentado
com o espaçamento à esquerda \cite[p. 7]{chave_da_referencia}.
```
