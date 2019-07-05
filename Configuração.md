# Configuração PDF

Para facilitar a configuração da geração do documento pelo usuário, foi optado por utilizar um documento PDF com formulário embutido. Por padrão o limarka irá ler a configuração do arquivo `configuracao.pdf`.

# Configuração YAML

Em vez de utilizar o arquivo `configuracao.pdf`, também é possível utilizar um arquivo com os dados em formato YAML. Para exportar os valores do PDF para YAML, execute:

    limarka help configuracao
    limarka configuracao exporta

Para utilizar `configuracao.yaml` em vez do pdf, execute:

    limarka help exec
    limarka exec -y

    
Um modelo de configuração padrão pode ser encontrado em [configuracao.yaml](https://github.com/abntex/limarka/blob/master/spec/configuracao_padrao/configuracao.yaml).

## Decisão de projeto

O arquivo YAML deve ser o mesmo que será utilizado pelo [pandoc](http://pandoc.org), sem nenhuma alteração.

Essa decisão possui consequências no design das opções:

- O controle de condição utiliza apenas variáveis booleanas (`if (graduacao) then...`).
- Os templates pandoc *não possui comandos de condição baseado em comparação de valores*, exemplo: (`if (nivel_trabalho == "graduacao") then...`). 

## Nível de Educação

O tipo de trabalho é derivado do nível do trabalho:

```yaml
graduacao: true
especializacao: false
mestrado: false
doutorado: false
```


## Siglas

```yaml
siglas:
 - s: ABNT
 d: Associação Brasileira de Normas Técnicas
 - s: abnTeX
 d: ABsurd Norms for TeX
```

Explicação: `s` (sigla). `d` (descrição).

Caso esteja utilizando siglas grandes, [será necessário incluir espaços horizontais manualmente para mantê-las alinhadas](https://github.com/abntex/limarka/issues/139).

## Lista de tabelas

Para habilitar a lista de tabelas:

```yaml
lista_tabelas: true
```

## Folha de aprovação

```yaml
folha_de_aprovacao: true
incluir_folha_de_aprovacao: false
```
### Propósito personalizado


```yaml
proposito: "Propósito do trabalho."
```

## Projeto ou Trabalho Final

Indica se o trabalho ainda está na fase de projeto, ou na fase final.

```yaml
projeto: true
```

## Formato

É possível habilitar [extensões do pandoc](https://pandoc.org/MANUAL.html#non-pandoc-extensions), veja [descrição da funcionalidade aqui](https://github.com/abntex/limarka/blob/master/features/formato.feature):

```yaml
formato: "+autolink_bare_uris"
```


