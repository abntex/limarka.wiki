# Arquivo de Configuração em YAML

## Decisão de projeto

O arquivo YAML deve ser o mesmo que será utilizado pelo [pandoc](http://pandoc.org), sem nenhuma alteração.

## Siglas

```yaml
"siglas":
 - "s": ABNT
 "d": Associação Brasileira de Normas Técnicas
 - "s": abnTeX
 "d": ABsurd Norms for TeX
```

Explicação: `s` (sigla). `d` (descrição).

## Lista de tabelas

Para habilitar a lista de tabelas:

```
'lista_tabelas' => true
```