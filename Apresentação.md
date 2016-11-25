# O que é o limarka?

O [limarka](https://github.com/abntex/limarka/wiki/_new) é uma ferramenta de comando de linha (*sem interface gráfica*) que gera PDFs em conformidade com as Normas da ABNT a partir de trabalhos acadêmicos escritos em arquivos somente texto, utilizando sintaxe de uma linguagem de marcação simples (Markdown).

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

A imagem a seguir mostra o texto do editor de texto [gedit](https://github.com/abntex/limarka/wiki/Editores#gedit). Na parte inferior (*terminal*) foram executados dois comandos: o primeiro para gerar o pdf, e o segundo para abrir o pdf gerado.

![](imagens/apresentacao-trabalho-academico-no-gedit.png)

- Veja o resultado do PDF gerado com esse conteúdo: [xxx-Monografia-projeto.pdf](assets/apresentacao/xxx-Monografia-projeto.pdf)

# Um pouco sobre a sintaxe do Markdown

# Público alvo da ferramenta

# O que é uma linguagem de marcação simples e como ela funciona no limarka?

Uma linguagem de marcação simples apresenta uma sintaxe de marcação fácil de ser memorizada e escrita pelos usuários. Por exemplo, o *WhatsApp* recentemente realizou uma atualização que permitiu os usuários [digitar textos em Negrito, Itálico ou Riscado](https://www.whatsapp.com/faq/en/general/26000002). Basta que o usuário digite uma palavra entre asteriscos, underlines ou tios (`*palavra*, _palavra_, ~palavra~`) para que uma das formatações seja acionada.


