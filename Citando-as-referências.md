Para citar uma referência ela [[necessita está cadastrada no arquivo referencias.bib|Adicionando-referências]].

A citação de referências utiliza o mecanismo do Latex. Quando uma referência está cadastrada, utilizamos o primeiro elemento (a chave) com o comando \cite.

Para detalhes sobre como realizar citações consulte as seguintes documentações:

- `texdoc abntex2cite` [manual abntex2cite.pdf](http://linorg.usp.br/CTAN/macros/latex/contrib/abntex2/doc/abntex2cite.pdf)
- `texdoc abntex2cite-alf` [manual abntex2cite-alf.pdf](http://linorg.usp.br/CTAN/macros/latex/contrib/abntex2/doc/abntex2cite-alf.pdf)

# Citação direta com três linhas ou menos:

- `"texto" \cite[p. PÁG]{chave}`. **Exemplo**:


```
Para realizar uma citação direta (com três ou menos linhas), 
"basta colocar o texto entre aspas dentro do texto, mas é necessário
indicar a página ou seção de onde o texto foi retirado no documento"
\cite[p. 7]{chave_da_referencia}.
```

# Citação direta com mais de três linhas

- `\cite[p. PÁG]{chave}`. **Exemplo**: `\cite[p. 15]{sobrenomeANO}`.


```
> Para realizar uma citação direta (com mais de três linhas), 
basta iniciar a linha com o símbolo '>'. Este parágrafo seria apresentado
com o espaçamento à esquerda \cite[p. 7]{chave_da_referencia}.
```

# Citação indireta

Você irá citar sem as aspas:

```
Uma citação indireta pode ser realizada apenas indicado a referência, \cite{chave_da_referencia}.
```
