# Comandos

- [exec: para compilar o trabalho](#exec)
- [fig: para inserir figuras](#fig)
- [ref add: para criar referencias](#ref-add)
- [tab: para criar tabela](#tab)

# exec

```
$ limarka help exec
Usage:
  limarka exec

Options:
  -y, [--configuracao-yaml], [--no-configuracao-yaml]  # Ler configuração exportada (configuracao.yaml) em vez de configuracao.pdf
  -i, [--input-dir=INPUT_DIR]                          # Diretório onde será executado a ferramenta
                                                       # Default: .
  -o, [--output-dir=OUTPUT_DIR]                        # Diretório onde serão gerados os arquivos
                                                       # Default: .
  -c, [--compila-tex], [--no-compila-tex]              # Compila arquivo tex gerando um PDF
                                                       # Default: true
  -t, [--templates-dir=TEMPLATES_DIR]                  # Diretório que contem a pasta templates (pandoc --data-dir)
                                                       # Default: /home/eduardo/w/limarka/limarka
  -r, [--rascunho=RASCUNHO_FILE]                       # Ler de um arquivo de rascunho em vez de "trabalho-academico.md"
  -v, [--verbose], [--no-verbose]                      # Imprime mais detalhes da execução
      [--version], [--no-version]                      # Imprime a versão do limarka
      [--filtros=one two three]                        # Sequencia de filtros pandoc que serão utilizados
      [--filtros-lua=one two three]                    # Sequencia de filtros lua pandoc que serão utilizados
```

# fig

O comando `fig` gera código latex para inclusão de Figuras no texto:

## Ajuda do comando fig

```
$ limarka help fig
Usage:
  limarka fig ARQUIVO

Options:
  -i, [--interativo], [--no-interativo]  # Solicita os parâmetros de forma interativa.
  -c, [--clipboard], [--no-clipboard]    # Utiliza o conteúdo da área de transferência como o nome do arquivo.
  -l, [--legenda=LEGENDA]                # Legenda da figura.
                                         # Default: Legenda da figura.
  -f, [--fonte=FONTE]                    # Fonte da imagem.
                                         # Default: Autor.
  -r, [--rotulo=ROTULO]                  # Rótulo para ser utilizado na referenciação da figura, caso não especificado um será proposto.
  -d, [--dimensoes=one two three]        # Dimensões percentuais para redimensionar a figura. Se mais de uma dimensão for especificada será apresentado um código para inclusão da imagem para cada dimensão. Útil quando deseja experimentar diversas dimensões para a Figura. Ex: 80 90 100
                                         # Default: [100]

Description:
  Esse comando imprime (1) o código para inclusão de uma figura (2) e como referenciá-la no texto. Para as figuras serem apresentadas, em 
  conformidade com as Normas da ABNT, elas precisam serem incluídas como código Latex (abnTeX2).

```

# ref

## ref add

Adiciona uma entrada ao arquivo de referências.

```
$ limarka ref help add
Usage:
  limarka add

Options:
  -c, [--clipboard], [--no-clipboard]  # Incluir referência bibtex do clipboard (área de transferência)
  -f, [--bibfile=BIBFILE]              # Arquivo de referências bibtex onde será incluído a referência
                                       # Default: referencias.bib

Description:
  Quando você estiver navegando poderá copiar a referência bibtex (do google acadêmico, Zotero, etc.) e incluir ao arquivo de gerência de 
  bibliografia (geralmente referencias.bib) utilizando esse comando. A inclusão do texto ocorrerá da entrada padrão, a não ser que a leitura do 
  clipboard seja acionada (opção `-c`)
```

Para testar esse comando copie o texto a seguir e em seguida execute: `limarka ref add -c`

```
@book{pickaxe,
  address = {Raleigh, North Carolina},
  author = {Thomas, Dave and Fowler, Chad and Hunt, Andy},
  publisher = {The Pragmatic Bookshelf},
  series = {The Facets of Ruby},
  title = {Programming Ruby 1.9: The Pragmatic Programmer's Guide},
  year = {2009}
}
```

Se você exportou uma referência pelo Zotero em um arquivo, adicionar as referências executando: `limarka ref add < arquivo-exportado.bib`

# tab

```
$ limarka help tab
Usage:
  limarka tab

Options:
  -l, [--legenda=LEGENDA]  # Legenda da tabela.
                           # Default: Legenda da tabela.
  -f, [--fonte=FONTE]      # Fonte da tabela.
                           # Default: Autor.
  -r, [--rotulo=ROTULO]    # Rótulo para ser utilizado na referenciação da tabela, caso não especificado um será proposto.
  -n, [--nota=NOTA]        # Texto de nota adicional. (opcional)

Description:
  Esse comando imprime duas tabela para facilitar a criação de tabelas.
```