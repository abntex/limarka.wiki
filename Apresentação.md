# O que é o limarka?

O [[limarka|Home]] é uma ferramenta de comando de linha (*sem interface gráfica*) que gera PDFs em conformidade com as Normas da ABNT a partir de trabalhos acadêmicos escritos em arquivos somente texto, utilizando sintaxe de uma linguagem de marcação simples (Markdown).

## Veja como é fácil escrever em Markdown

![Escrevendo com Markdown](https://raw.githubusercontent.com/wiki/abntex/limarka/imagens/escrevendo-objetivos-em-markdown.gif)

- É fácil escrever em Markdown;
- Os capítulos e seções são criados com a numeração apropriada;
- Ao executar limarka o PDF do trabalho é gerado;
- O sumário é criado e atualizado automaticamente;
- A numeração das páginas configuradas corretamente.

## As Referências e texto das citações gerados automaticamente

![Escrevendo com Markdown](https://raw.githubusercontent.com/wiki/abntex/limarka/imagens/citando-um-artigo.gif)

- Seção de referências criada automaticamente
- É fácil citar as referências
- A configuração das referências é mantida em arquivos separado do seu texto

## A configuração é fácil através de um formulário

![Escrevendo com Markdown](https://raw.githubusercontent.com/wiki/abntex/limarka/imagens/configuracao-pdf.gif)

Para apresentar a utilização do limarka, imagine um trecho de trabalho acadêmico com as seções: "Introdução, Objetivos gerais e específicos". Para realizar isso no limarka, poderíamos ter o seguinte conteúdo escrito em Markdown:

```
# Introdução

Historicamente, quando as organizações demandavam maior capacidade de 
armazenamento de dados ou de poder de processamento para seus sistemas 
havia duas opções a seguir: adquirir mais *hardware* ou tornar a operação 
de tecnologia da informação (TI) mais eficiente (...). Ambas as opções 
implicavam em aumentos significativos do s custos de aquisição, implantação, 
operação e manutenção do *hardware* e de sua infraestrutura de rede.

## Objetivos

Essa seção discute os objetivos do trabalho. Inicialmente é descrito o 
objetivo geral com o desígnio de apresentar a extensão do projeto. 
Em seguida são abordados os objetivos específicos que visam tratar 
das contribuições propostas.

### Objetivo Geral

Com o objetivo de maximizar as vantagens do uso de infraestruturas de
Computação em Nuvem para execução de testes automáticos de *software*, 
esse trabalho procura desenvolver um *framework* para automatizar o 
processo de distribuição, controle de execução, coleta e apresentação 
dos resultados da execução de testes de unidade de *software*.

### Objetivos Específicos

Pretende-se especificamente através dessa pesquisa alcançar os seguintes 
objetivos específicos:

1. Arquitetar uma abordagem para execução distribuída de conjuntos de 
testes de *software* oferecendo baixa intrusividade, simplicidade e fácil 
manutenção e alta flexibilidade;

2. Desenvolver um protótipo de *framework* baseada na arquitetura proposta 
para execução distribuída de conjuntos de testes de *software* na nuvem;

3. Avaliar experimentalmente a abordagem proposta utilizando o protótipo 
desenvolvido em uma infraestrutura de computação distribuída;

4. Documentar o trabalho desenvolvido e publicar os resultados obtidos em 
eventos.
```

A imagem a seguir mostra o texto no [[gedit|Editores#gedit]] (editor de texto do linux). Na parte inferior (*terminal*) foram executados dois comandos: o primeiro para gerar o pdf, e o segundo para abrir o pdf gerado.

![](imagens/apresentacao-trabalho-academico-no-gedit.png)

- Veja o resultado do PDF gerado com esse conteúdo: [xxx-Monografia-projeto.pdf](assets/apresentacao/xxx-Monografia-projeto.pdf)

Características do PDF gerado:

- Sumário criado automaticamente
- Capítulos, títulos, espaçamento e paginação formatados segundos as normas da ABNT
- A capa e folha de rosto estão com dados padrões que necessitam atualização

## Atualizando dados da capa e folha de rosto

As informações como *Nome do Autor, Orientador, Título do trabalho* etc., não são digitas no texto. Elas são fornecidas através da edição do arquivo `configuracao.pdf`. Esse arquivo contém um Formulário, que o usuário deve preencher com as informações corretas.

A imagem a seguir mostra a edição do arquivo `configuracao.pdf`:

![](imagens/apresentacao-editando-configuracao-pdf.png)

- Veja o resultado do PDF gerado após edição da configuração: [xxx-Dissertacao-projeto.pdf](assets/apresentacao/xxx-Dissertacao-projeto.pdf)

Características do PDF gerado:

- A capa e folha de rosto estão atualizadas com os dados fornecidos através do formulário
- O nome do arquivo mudou para representar um projeto de dissertação (alterado na configuração também)

## Citações e referências

A ferramenta também possibilita facilidades para realizar citações e elabora a seção de Referências automaticamente, formatadas segundo as normas da ABNT.

# Ajuda e Suporte à ferramenta

- Informações sobre como utilizar a ferramenta podem ser acessadas no [wiki do projeto](https://github.com/abntex/limarka/wiki).
- [Vários vídeos foram criados para ensinar sua utilização](https://www.youtube.com/playlist?list=PLTnAY6TvPRKK6OgGYy3UA0oFdfCfRZesY).

## Sobre a ferramenta

- Ela é de código livre, pode ser baixada e utilizada gratuitamente.
- Ela funciona no Linux, Windows e OSX.
- Você é Professor, Estudante, Desenvolvedor Ruby ou Usuário Latex? [Veja como você pode contribuir com o projeto](https://github.com/abntex/limarka#contribuindo-com-o-projeto).

## Público alvo da ferramenta

O público alvo da ferramenta são alunos dos cursos de tecnologia, e que estão necessitando escrever um trabalho de conclusão de curso ou relatórios para disciplinas.

[![Próxima página](imagens/proxima-pagina.png)](Instalação-Visão-Geral)