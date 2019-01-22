# Utilizando o limarka através de um container

A utilização do limarka através do docker possui as seguintes vantagens:

- Possibilita instalação isolada.
- Não causa conflitos de dependências.
- Melhor desempenho que máquina virtual.
- Remover a aplicação consiste apenas em remover a imagem do limarka.

# Instalação do Docker

O método de [Instalação do Docker](https://docs.docker.com/engine/installation/) depende do seu sistema operacional. 

**Ubuntu**: Para instalar o [Docker Community Edition no Ubuntu siga essas instruções](https://docs.docker.com/install/linux/docker-ce/ubuntu/). Certifique-se de realizar [essas configurações após a instalação](https://docs.docker.com/install/linux/linux-postinstall/).

Digite o comando a seguir para baixar a imagem do limarka e aguarde o download:

```
docker pull limarka/limarka
```

Verifique o tamanho da imagem do limarka:

```
$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
limarka             custom              69df204e77d5        15 hours ago        794MB
limarka/limarka     latest              dc1454c894c4        15 hours ago        793MB
ruby                2-slim              3adca3f881c0        11 days ago         126MB
```

Para testar o limarka digite: `docker run limarka/limarka --version`

```
$ docker run limarka/limarka --version
limarka 1.0.2
pandoc 2.5
(...)
pdftk 2.02 a Handy Tool for Manipulating PDF Documents
Latexmk, John Collins, 25 October 2018. Version 4.61
XeTeX 3.14159265-2.6-0.99999 (TeX Live 2018)
kpathsea version 6.3.0
```

## Gerando uma imagem customizada

A imagem docker do limarka vem com o [TinyTex](https://yihui.name/tinytex/) (uma distribuição mínima do LaTeX) e alguns pacotes básicos para compilação do modelo baseado no [abntex2](http://www.abntex.net.br/). Esta imagem é suficiente para gerar a maioria dos trabalhos.

Para verificar os pacotes disponíveis na imagem do limarka digite:

```bash
$ docker run --entrypoint=tlmgr limarka/limarka list --only-installed | tr -d ':' | cut -f 2 -d ' ' | column
abntex2				geometry			latexconfig			plain
amscls				glyphlist			latexmk				scheme-infraonly
amsfonts			graphics			latexmk.x86_64-linux		tetex
amsmath				graphics-cfg			lipsum				tetex.x86_64-linux
babel				graphics-def			listings			tex
babel-portuges			gsftopk				lm				tex-ini-files
bibtex				gsftopk.x86_64-linux		lualibs				tex.x86_64-linux
bibtex.x86_64-linux		helvetic			luaotfload			texlive.infra
booktabs			hyperref			luaotfload.x86_64-linux		texlive.infra.x86_64-linux
caption				hyphen-base			luatex				textcase
cm				ifetex				luatex.x86_64-linux		times
dehyph				ifluatex			makeindex			tipa
dvipdfmx			iftex				makeindex.x86_64-linux		titling
dvipdfmx.x86_64-linux		ifxetex				mathspec			tools
dvips				inconsolata			memoir				unicode-data
dvips.x86_64-linux		knuth-lib			metafont			upquote
ec				kpathsea			metafont.x86_64-linux		url
enumitem			kpathsea.x86_64-linux		mfware				xcolor
eso-pic				l3kernel			mfware.x86_64-linux		xetex
etex				l3packages			microtype			xetex.x86_64-linux
etoolbox			lastpage			natbib				xetexconfig
euenc				latex				oberdiek			xkeyval
fancyvrb			latex-bin			pdfpages			xunicode
fontspec			latex-bin.x86_64-linux		pdftex				zapfding
framed				latex-fonts			pdftex.x86_64-linux
```


 mas você não está limitado a ela.

Nossa solução para possibilitar utilização de outros pacotes LaTeX é a geração uma imagem customizada com o Limarka. Por exemplo, o pacote `subfig` possibilita inserir figuras uma a lado da outra ou em mosaico, como mostrado a seguir:

![subfig](https://user-images.githubusercontent.com/3603111/51533267-106f6280-1e21-11e9-8f74-19870a1b3e2b.png)


Para instalar novos pacotes do LaTeX

esses pacotespara destravar o potencial do LaTeX 



## Configure um alias para executar o limarka através do docker

Adicione a seguinte linha ao arquivo `~/.bash_aliases`

```
alias limarka='docker run --mount src=`pwd`,target=/trabalho,type=bind limarka/limarka $@'
```

NOTE: Feche o terminal e abra novamente para o alias poder funcionar.

### Entendendo o comando

Dentro do docker, para o limarka ter acesso aos arquivos do computador é necessário montar o volume `/trabalho` com o diretório do seu trabalho.

<!--

```
$ docker run --entrypoint=tlmgr limarka/limarka list --only-installed | cut -f 1 -d ":" | column
$ docker run -it --entrypoint /bin/sh --mount src=`pwd`,target=/trabalho,type=bind edusantana/limarka
# ls
Documentos  Dropbox  Modelos  P??blico	      V??deos  temp  ??rea de Trabalho
Downloads   Imagens  M??sica  VirtualBox VMs  bin      w
# pwd
/trabalho
# exit
```

Neste caso, podemos ver que o comando `ls` retornou o conteúdo do diretório atual do meu sistema. A montagem ocorreu utilizando o tipo `bind`, que liga o diretório atual com o volume `/trabalho` no container. Existem outras formas de ligações, mas esta é a forma mais simples. [Consulte o documentação do docker se desejar obter mais informações de montagem](https://docs.docker.com/engine/reference/commandline/run/#add-bind-mounts-or-volumes-using-the-mount-flag).

-->


# Editores de texto Markdown

Mesmo utilizando um container docker, você precisará de um editor de texto para editar os arquivos Markdown. Consulte as demais páginas de instalação (no canto direito) para instalar um editor de texto.


# Baixando e descompactando o modelo

A próxima seção explicará como baixar um modelo, mas lembre-se que a execução do limarka no container será necessário montar o diretório do modelo no volume `/trabalho`.

[![Próxima página](imagens/proxima-pagina.png)](Baixando-um-modelo-de-projeto)

