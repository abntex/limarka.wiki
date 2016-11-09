# Sintaxe do Markdown

O limarka utiliza o Markdown do [pandoc](http://pandoc.org/MANUAL.html), com a extensão `raw_tex`, para possibilitar inclusão de código latex no texto.

# Capítulos e Seções

```markdown
# Título do Capítulo
## Título da seção
### Título da subseção
#### Título da subsubseção
##### Título da seção quinária
```

Segue exemplo de capítulos e seções reais:

```markdown
# Introdução
## Motivação
## Objetivos
### Objetivo geral
### Objetivos específicos
# Fundamentação teórica
```

# Listas não ordenadas

```markdown
- Objetivo 1;
- Objetivo 2;
- Objetivo 3.
```

Ou também:

```markdown
* Objetivo 1;
* Objetivo 2;
* Objetivo 3.
```


# Listas ordenadas com números

```markdown
1. Primeiro item da lista;
2. Segundo item da lista;
3. Terceiro item da lista.
```

# Listas ordenadas com letras

```markdown
a. Primeiro item da lista;
b. Segundo item da lista;
c. Terceiro item da lista.
```

Ou também:

```markdown
a) Primeiro item da lista;
b) Segundo item da lista;
c) Terceiro item da lista.
```

# Referências

As referências são utilizadas com código Latex.

Consulte:

- [Rerefências](https://github.com/abntex/limarka/wiki/Refer%C3%AAncias)
- Manual do abntex2cite (`texdoc abntex2cite`)

# Limitações do Markdown para contemplar as Normas da ABNT

As normas da ABNT exigem que as Figuras e Tabelas obrigatoriamente possuam legenda, fonte e sejam referenciadas o mais próximo possível.

**IMPORTANTE**: Infelizmente a sintaxe do Markdown não é expressiva suficientemente para atender essas exigências para as Imagens e Tabelas. A solução temporária é incluir e referenciar **as imagens e tabelas através de códigos em Latex**.

As seções seguintes apresentam como inserir Imagens e Tabelas com o abnTeX2 para produzir documentos em conformidade com a ABNT.

# Imagens

As imagens deverão ser salvas no diretório `imagens` e **incluídas** e **referenciadas** com código Latex.

Consulte:

- Manual do abntex, seção 6.4 Rótulos e legendas (`texdoc abntex`)

# Tabelas

As imagens deverão ser **incluídas** e **referenciadas** com código Latex.


Consulte:

- Manual do abntex, seção 6.5 Tabelas em conformidade com padrões do IBGE (`texdoc abntex`)