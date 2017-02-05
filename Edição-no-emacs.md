# Ative o corretor ortográfico

- `M-x flyspell-mode`

# Instale e aprenda utilizar o Markdown-mode

- [http://jblevins.org/projects/markdown-mode/](http://jblevins.org/projects/markdown-mode/)

- Atenção especial para o **SHIFT+TAB** para mover entre as seções. **Essencial!**.


# Habilite o visual-line-mode

Habilite [o visual-line-mode](https://www.emacswiki.org/emacs/VisualLineMode) que permite quebrar as linhas no início das palavras, em vez do meio das palavras (modo padrão).

<!--
# Instale suporte a snipplets

- [https://www.emacswiki.org/emacs/Yasnippet](https://www.emacswiki.org/emacs/Yasnippet)

-->

# Aprenda a invoca o limarka através de comandos

Ler [emacs/Single-Shell](https://www.gnu.org/software/emacs/manual/html_node/emacs/Single-Shell.html)

- `M-! limarka`


# Adicionando Figuras/Imagens

O emacs possibilita incluir na posição do cursos o retorno da execução de um programa. O limarka foi elaborado para gerar os conteúdos que podem ser inseridos dessa forma.

- No gestor de arquivo, copie a figura (isso copia o caminho da figura).
- `C-U M-S-! limarka fig -c`

O código gerado deve ser editado para adicionar a legenda e fonte. Mas você também fornecer esses dados na execução do comando:

- `C-U M-S-! limarka fig -c -l "legenda da figura." -f "fonte."`


