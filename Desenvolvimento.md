# Dependências de desenvolvimento

As dependências de desenvolvimento são:

- bundler
- libreoffice (para execução de alguns testes, já vem com o Ubuntu)

```bash
sudo gem install bundler
bundler
```

# Detalhes de implementação

*As informações a seguir estão desatualizadas*!

- O arquivo [trabalho-academico.md](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/trabalho-academico.md) contém o texto do trabalho.
- Os arquivos no diretório [templates](https://github.com/abntex/trabalho-academico-pandoc-abntex2/tree/master/templates) são utilizados para gerar código  Latex para ser inserido no modelo do pandoc. 
- Diversas informações são redigidas no arquivo [metadados.yaml](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/metadados.yaml)
- Algumas seções do trabalho são redigidas em arquivos separados: [anexos.md](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/anexos.md), [apendices.md](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/apendices.md) e [referencias.md](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/referencias.md).
- Tudo isso é automatizado através de tarefas `rake`, definidas no arquivo [Rakefile](https://github.com/abntex/trabalho-academico-pandoc-abntex2/blob/master/Rakefile).
- Os diversos arquivos `.md` são utilizados na geração do PDF.
