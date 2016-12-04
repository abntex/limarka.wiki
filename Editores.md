# Editores

Os editores recomendados são todos aqueles que aceitam a sintaxe de Markdown.

- emacs (com pluing do markdown)
- [gedit](#gedit)

# gedit

## Plug-in Terminal embutido

- Habilite o plugin de *Terminal embutido* para ter acesso a um terminal dentro do gedit para execução dos comandos. (*Editar/Preferências/Plugins*)
- `CTRL+F9`: exibe e oculta o painel inferior onde o terminal será apresentado.

![](imagens/gedit-terminal.png)

## Plug-in Ferramentas externas

Possibilita adicionar a execução do limarka através do menu ou tecla de atalho:

- Habilte o plugin *Ferramentas externas*. (*Editar/Preferências/Plugins*)
- *Ferramentas/Manage external tools*, adicione o comando conforme a imagem a seguir:

![](imagens/gedit-ferramentas-externas-limarka.png)

```bash
#!/bin/sh

cd "$GEDIT_CURRENT_DOCUMENT_DIR"
limarka
```

- Configurando uma tecla de atalho como `CTRL+ALT+I` possibilita invocar a compilação do limarka sem abrir um terminal. A combinação das teclas irá funcionar em qualquer arquivo aberto dentro do diretório do projeto.