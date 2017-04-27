**Vídeos**: [Instalação do limarka no Windows](https://www.youtube.com/playlist?list=PLG64XPQY_pWMjaXGZl7fRNV9RSpUDuIrY)

# Dependências

* [Baixar e instalar o MiKTeX](https://miktex.org/download) - o abnTeX2 [será baixado e instalado automaticamente na primeira utilização](https://github.com/abntex/abntex2/wiki/InstalacaoWindows).
* [Baixar e instalar perl](http://www.activestate.com/activeperl/downloads) - necessário para execução do latexmk
* [Baixar e instalar o pdftk](https://www.pdflabs.com/tools/pdftk-server/)
* [Baixar e instalar o pandoc para Windows](https://github.com/jgm/pandoc/releases/latest)
* [Baixar e instalar o ruby](https://rubyinstaller.org/downloads/) (a versão de desenvolvimento)
    ![versao de desenvolvimento](https://files.gitter.im/abntex/limarka/GuAp/Captura-de-Tela-_2_.png)

# Limarka

Para instalar o limarka digite em um terminal:

        gem install limarka

## PANDOC_ABNT_BAT

**IMPORTANTE**: Para executar o limarka no Windows é necessário configurar a variável de ambiente `PANDOC_ABNT_BAT` apontando para o local do arquivo `pandoc_abnt.bat`. [Sem essa configuração o pandoc não encontrará este filtro](https://github.com/abntex/limarka/issues/143).

**Altere o caminho para corresponder ao arquivo da sua instalação**:

    setx PANDOC_ABNT_BAT C:\Ruby23\bin\pandoc_abnt.bat
    Ou
    setx PANDOC_ABNT_BAT C:\Ruby23-x64\bin\pandoc_abnt.bat

- **Feche o terminal**, abra outro e verifique que a configuração foi realizada: `echo %PANDOC_ABNT_BAT%`

## Demora na primeira execução no Windows

No Windows a primeira compilação do latex com o MiKTeX baixará o abnTeX e todas suas dependências, o que irá demorar alguns minutos. O limarka não irá apresentar nenhuma informação disso, apenas parecerá que não responde. Fique atento para este fato.

# Editores de texto

* Baixar e instalar um editor de texto:
    * [Notepad++](https://notepad-plus-plus.org/download/).
    * Adicione um corretor ortográfico. Notepadd++: [plugin DSpellCheck](https://github.com/Predelnik/DSpellCheck/wiki/Manual). Clique em *Plugins/Plugin Manager*. Escolha o DSpellCheck. Depois será necessário baixar e instalar o dicionário portugues. Vá em *Plugins/DSpellCheck/Settings*. Escolha "Download Dictionaries" e selecione o português brasileiro.
    * ![](imagens/notepad-plus-plus-plugin-manager.png)
    * Se seu notepad++ não contém o plugin manager, atualize-o.

    * Adicione um complemento para reconhecer a sintaxe do Markdown. Notepadd++: [markdown_npp_zenburn](https://github.com/Edditoria/markdown_npp_zenburn).


# Editores de referências

* [Baixar e instalar o JabRef](https://www.fosshub.com/JabRef.html) ou outro editor de referências

# Leitores de PDF

* [Baixar e instalar um leitor de PDF que permita a e salvar formulários](https://www.tracker-software.com/product/pdf-xchange-viewer) - o pdf-xchange-viewer é um leitor free recomendado.


# Instalando uma Máquina Virtual com Linux e o limarka

Outra alternativa é utilizar uma máquina virtual com Linux:

Sugestões:

* Assistir ao vídeo a seguir em velocidade avançada
* Este [vídeo demonstra a instalação do virtualbox](https://youtu.be/N15tJmGGBZk), seguir as instruções apenas até 2:07.
* Em seguida, em vez de criar uma máquina virtual do zero instalando um sistema do início, [recomendo baixar uma máquina com a instalação já efetuada](http://www.osboxes.org/ubuntu):
    * [Ubuntu 16.04 Xenial (Final Version) - VirtualBox (VDI) 32bit Size: 1.0GB](https://drive.google.com/file/d/0B_HAFnYs6Ur-cWV4WWdTMkIzWDA/view?usp=sharing)
    * [Ubuntu 16.04 Xenial (Final Version)- VirtualBox (VDI) 64bit Size: 1.0GB](https://drive.google.com/file/d/0B_HAFnYs6Ur-UDQyU0ZtbHlUblU/view?usp=sharing)
    * O login e a senha são apresentadas [no mesmo site](http://www.osboxes.org/ubuntu).
* Depois de baixado a máquina virtual, abra ela com o Virtual Box. Depois siga as instruções de instalação no linux normalmente.

[![Próxima página](imagens/proxima-pagina.png)](Baixando-um-modelo-de-projeto)