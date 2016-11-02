# Arquivo de Configuração em YAML

Um modelo de configuração padrão pode ser encontrado em [configuracao.yaml](https://github.com/abntex/limarka/blob/master/spec/configuracao_padrao/configuracao.yaml).

## Decisão de projeto

O arquivo YAML deve ser o mesmo que será utilizado pelo [pandoc](http://pandoc.org), sem nenhuma alteração.

Todas as chaves do arquivo de configuração são **STRING**.

## Siglas

```yaml
siglas:
 - s: ABNT
 d: Associação Brasileira de Normas Técnicas
 - s: abnTeX
 d: ABsurd Norms for TeX
```

Explicação: `s` (sigla). `d` (descrição).

## Lista de tabelas

Para habilitar a lista de tabelas:

```yaml
lista_tabelas => true
```

## Folha de aprovação

```yaml
folha_de_aprovacao => true
incluir_folha_de_aprovacao => false
```
### Propósito personalizado


```yaml
proposito => "Propósito do trabalho."
```

## Projeto ou Trabalho Final

Indica se o trabalho ainda está na fase de projeto, ou na fase final.

```yaml
projeto => true
```

## Nível de Educação

O tipo de trabalho é derivado do nível do trabalho:

```yaml
graduacao => true
especializacao => false
mestrado => false
doutorado => false

```
