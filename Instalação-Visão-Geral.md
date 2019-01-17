Essa página apresenta uma visão geral da instalação e os aplicativos que serão necessários para utilização do limarka.

![Dependências e aplicativos necessários para utilizar o limarka](https://raw.githubusercontent.com/wiki/abntex/limarka/imagens/limarka-dependencias.png)

# Utilização com o Docker

O limarka também é distribuído através de uma imagem docker, com todas as dependências previamente configuradas. [Este método de utilização é o mais recomendado](Limarka-com-Docker), no entanto ainda é experimental.

O texto a seguir explica as demais instalações do limarka em um sistema.

# Dependências

O Limarka possui as seguintes dependências:

- ruby (`ruby-full`)
- `texlive` (instalação manual. Antigamente era necessário o `texlive`)
- abntex2 (`texlive-publishers texlive-lang-portuguese texlive-latex-extra texlive-fonts-recommended`)
- xelatex (`texlive-xetex`)
- latexmk (`latexmk`)
- pandoc (`pandoc`) (instalar a versão mais nova manualmente)
- pdftk (`pdftk`)
- xclip (`xclip`) -- para uso avançado no Linux
- pandoc_abnt (`pandoc_abnt`)

Isto significa que será necessário instalar esses aplicativos para poder executar o limarka. As instalação dessas dependências são diferentes para cada sistema, e as instruções estão presentes na página de instalação do seu sistema operacional (Windows, Linux ou OS X).

# Limarka

O aplicativo limarka é desenvolvido na linguagem Ruby e distribuído para instalação através de um Gem. Sua instalação é simples e será apresentada junto com as demains instruções para o seu sistema.

# Editores de texto

Para escrever o arquivo de texto que é reconhecido pelo limarka é necessário utilizar um Editor de texto que salve o arquivo no formato somente texto. O Word ou LibreOffice não poderão ser utilizados para isso, pois eles salvam os arquivo em formato binários.

O ideal é que os editores possuam as seguintes funcionalidades:

- Corretor ortográfico
- Detaque da sintaxe de arquivos Markdown
- Possibilite navegação rápida no arquivo

Para cada sistema operacional serão sugeridos editores que poderão ser utilizados.

# Editores de referências

O limarka utiliza um arquivo de banco de dados de referências (bibtex). Embora seja possível editar as referências manualmente, provavelmente você irá preferir utilizar um aplicativo especializado em edição desse tipo de arquivo. Serão ofetadas opções de aplicativos compatíveis que poderão ser instalados em seu sistema operacional.

# Leitores de PDF

O limarka possui um arquivo de configuração implementado como formulário PDF. Para alterar a configuração será necessário utilizar um editor/leitor de PDF que seja capaz de alterar e salvar novos dados nesse arquivo. Serão apresentadas opções de leitores PDF que poderão ser utilizados com o limarka.

**Próxima página**: [[Limarka com Docker]] | [[Instalação no Windows]] | [[Instalação no Linux]] | [[Instalação no OS X]]
