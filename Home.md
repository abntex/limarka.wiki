# Passos rápidos para utilização

A seguir são apresentados os passos rápidos para instalação e utilização do limarka.

## Instalação

[A página sobre Instalação no wiki](https://github.com/abntex/limarka/wiki/Instala%C3%A7%C3%A3o) possui detalhes sobre a instalação. A instalação recomendada pode ser realizada com os comandos a seguir:

    sudo apt-get install ruby-full texlive-full pandoc pdftk poppler-utils jabref
    sudo gem install limarka

## Baixando um esqueleto

Um [esqueleto](https://github.com/abntex/limarka/wiki/Esqueleto) (*modelo*) contendo os arquivos básicos para iniciar um trabalho pode ser baixado executando:

```bash
wget https://github.com/edusantana/trabalho-academico-modelo/archive/master.zip -O master.zip; unzip master.zip; rm master.zip
cd trabalho-academico-modelo-master
```

## Verificando o conteúdo do trabalho

Inspecione o arquivo [trabalho_academico.md](https://github.com/edusantana/trabalho-academico-modelo/blob/master/trabalho-academico.md) com seu editor de texto preferido:

    gedit trabalho_academico.md&

## Alterando os dados de configuração

Abra o arquivo `configuracao.pdf`, altere os dados da capa (*Instituição, Autor, Título, Local e Ano*), salve o arquivo PDF com o mesmo nome `configuracao.pdf`.

## Gerando o PDF do trabalho (compilação)

    limarka help exec
    limarka exec

## Abrindo o PDF

    xdg-open x*.pdf

# Como o limarka funciona

## Acessando a Ajuda

O limarka é uma ferramenta de comandos de linha com subcomandos. A ajuda é acessada utilizando a opção `--help`.

```
$ limarka --help
Commands:
  limarka configuracao help  # Exporta e atualiza configurações
  limarka exec               # Executa o sistema para geração do documento latex e compilação
  limarka help [COMMAND]     # Describe available commands or one specific command
  limarka importa ARQUIVO    # Cria um arquivo trabalho-academico.md com o conteúdo convertido de ARQUIVO
```

Para acessar a ajuda de um subcomando, invoque `--help <subcomando>`:

```
$ limarka --help exec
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
                                                       # Default: /home/eduardo/programas/dev/bpm
  -v, [--verbose], [--no-verbose]                      # Imprime mais detalhes da execução

Executa o sistema para geração do documento latex e compilação
```




- Arquivo de configuração (`configuracao.pdf` ou `configuracao.yaml`)
- Arquivos de texto (`trabalho_academico.md`, `apendices.md`, etc)
- Arquivo de referências bibtex (`referencias.bib`, provavelmente você utilizará um editor como o JabRef)



## Texto no formato Markdown

A principal funcionalidade do limarka é possibilitar a escrita do trabalho acadêmico na linguagem Markdown. Todos os arquivos de texto (`*.md`) 

# Próximos passos

## Para usuários

- [Arquivos](https://github.com/abntex/limarka/wiki/Arquivos)
- [Sintaxe](https://github.com/abntex/limarka/wiki/Sintaxe)
- [Editores](https://github.com/abntex/limarka/wiki/Editores)

## Para usuários avançados

- [Configuração YAML](https://github.com/abntex/limarka/wiki/ConfiguracaoYAML)
- [Templates](https://github.com/abntex/limarka/wiki/Templates)

## Para desenvolvedores

- [Desenvolvimento](https://github.com/abntex/limarka/wiki/Desenvolvimento)

