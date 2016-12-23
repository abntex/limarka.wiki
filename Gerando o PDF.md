A geração do PDF consistem em invocar o limarka no diretório do projeto.

Abra um terminal (*prompt de comando*) no diretório do projeto e digite o seguinte comando para conhecer os comandos disponíveis do limarka:

    limarka help exec

Para gerar o PDF do trabalho (com base no conteúdo do arquivo `trabalho-academico.md`) execute o comando:

    limarka exec

Após a execução do limarka o arquivo PDF do seu trabalho deve ter sido gerado, de acordo com as alterações que você realizou na etapa anterior. Abra o arquivo PDF gerado para verificar seu conteúdo.

O nome do arquivo gerado é um dos seguintes: `xxx-Monografia-projeto.pdf`, `xxx-Monografia.pdf`, `xxx-TCC-projeto.pdf`, `xxx-TCC.pdf`, `xxx-Dissertacao-projeto.pdf`, `xxx-Dissertacao.pdf`, `xxx-Tese-projeto.pdf`, `xxx-Tese.pdf`.


## Abrindo o PDF

O comando `xdg-open` no Ubuntu abre o arquivo com o aplicativo associado ao seu tipo:

    xdg-open x*.pdf

Você também pode abrir no gerenciador de arquivos.

