Nesses arquivos podemos encontrar diversos exemplos de como referências são cadastradas em no arquivo referencias.bib: 

- [abntex2-doc.bib](https://github.com/abntex/abntex2/blob/master/doc/latex/abntex2/abntex2-doc.bib)
- [abntex2-doc-abnt-6023.bib](https://github.com/abntex/abntex2/blob/master/doc/latex/abntex2/abntex2-doc-abnt-6023.bib)
- [abntex2-doc-abnt-10520.bib](https://github.com/abntex/abntex2/blob/master/doc/latex/abntex2/abntex2-doc-abnt-10520.bib)

# Livro

A adição de um livro é feita através de uma entrada @book no arquivo `referencias.bib`. Copie o seguinte conteúdo para o arquivo e atualize-o conforme os dados da sua fonte:

    @book{sobrenomeANO,
     author  ={Sobrenome, N. and Sobrenome2, N2.},
     title   ={Título da Obra},
     organization={Revista Brasileira de Geografia},
     address ={Cidade da Editora},
     publisher={Nome da editora},
     pages   =137,
     series  ={Série do livro},
     number  =15,
     note    ={Bibliografia: p. 131--132},
     isbn ={XX-XXX-XXXX-X},
     issn ={XXXX-XXXX},
     year ={1998}
    }

Para citar essa referência utilize no texto: `\cite{sobrenomeANO}`.

# Capítulo de livro

A adição de um livro é feita através de uma entrada @inbook no arquivo `referencias.bib`. Copie o seguinte conteúdo para o arquivo e atualize-o conforme os dados da sua fonte:

    @inbook{secretaria1999,
     abnt-6023-2000-section = {7.3.2-3},
     organization={São Paulo {(Estado). Secretaria do Meio Ambiente}},
     title   ={Tratados e organizações ambientais em matéria de meio ambiente},
     booktitle={Entendendo o meio ambiente},
     address ={São Paulo},
     volume  =1,
     url     ={http://www.bdt.org.br/sma/entendendo/atual.htm},
     urlaccessdate={8 mar. 2017},
     year =1999
    }

Para citar essa referência utilize no texto: `\cite{secretaria1999}`.
    
# Artigo

A adição de um artigo é feita através de uma entrada @article no arquivo `referencias.bib`. Copie o seguinte conteúdo para o arquivo e atualize-o conforme os dados da sua fonte:

```
@article{chave,
 author  ={Fulano AND Cicrano},
 title   ={titulo},
 journal ={},
 section ={},
 address ={endereço},
 pages   ={páginas},
 number  ={},
 volume  ={},
 issn    ={},
 url     ={},
 urlaccessdate={8 jan. fev. mar. abr. mai. jun. jul. ago. set. out. nov. dez. 2017},
 year    ={}
}
```

Veja um exemplo dos valores preenchidos:

    @article{costa1998,
     author  ={V. R. Costa},
     title   ={À Margem da lei: o Programa Comunidade Solidária},
     journal ={Em Pauta},
     section ={Revista da Faculdade de Serviço Social da UERJ},
     address ={Rio de Janeiro},
     pages   ={131-148},
     number  =12,
     volume  =3,
     pages   ={15-21},
     issn    ={0034-723X},
     url     ={http://www.brazilnet.com.br/contexts/brasilrevistas.htm},
     urlaccessdate={28 nov. 2017},
     year    =1998
    }

Para citar essa referência utilize no texto: `\cite{costa1998}`.

# Site

A adição de um site é feita através de uma entrada @misc no arquivo `referencias.bib`. Copie o seguinte conteúdo para o arquivo e atualize-o conforme os dados da sua fonte:

    @misc{birds1998,
     title   ={Escreva seu trabalho de conclusão de curso com as normas da ABNT em Markdown},
     url     ={https://github.com/abntex/limarka},
     organization={AbnTeX},
     urlaccessdate={27 nov. 2016}
    }

Para citar essa referência utilize no texto: `\cite{birds1998}`.


[![Próxima página](imagens/proxima-pagina.png)](Citando-as-referências)
