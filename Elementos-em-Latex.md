O propósito desta página é reunir informações sobre como implementar elementos em Latex úteis em TCCs.

# Algoritmos

Nesta seção apresenta-se como criar algoritmos no Limarka, utilizando códigos Latex:

Neste exemplo, utilizaremos a biblioteca `algorithm2e`, porém existem diversas outras como `algorithm` (Básica), `algorithms`, `algorithmicx` e `algpseudocode`. Cada uma possui suas peculiaridades de configurações e estilização.

A [documentação da biblioteca trás todos os comandos e exemplos de utilização](https://www.tug.org/texlive/Contents/live/texmf-dist/doc/latex/algorithm2e/algorithm2e.pdf), é recomendável a sua leitura.

O primeiro passo é editar o aquivo `latexcustomizacao.sty` e adicionar a importação e o código para geração da lista (opcional):

```
\usepackage[ruled,vlined]{algorithm2e}
\renewcommand{\listalgorithmcfname}{Lista de algoritmos}%
\renewcommand{\algorithmautorefname}{Algoritmo}%

% Configuração para gerar a lista de algoritmos
\renewcommand{\listasdousuario}{
  \pdfbookmark[0]{\listalgorithmcfname}{loa}
  \listofalgorithms
  \cleardoublepage
}
```

As instruções dentro do [ ] são os parâmetros de estilização da biblioteca, neste caso, estamos adicionando as linhas de intervalo das instruções e o cabeçalho. Porém poderíamos adicionar `linesnumbered` para numerar as linhas, `boxed` para fechar o algoritmo em um caixa e etc.


Para utilizar no texto, basta invocar um `\begin{algorithm}[H]`  (o parâmetro H força o algoritmo a aparecer onde é invocado no texto):

```latex
\begin{algorithm}[H]

	\KwData{\Delta i, S}
	\KwResult{N}
		\While{\Delta i > N}{
			imprima()\;
			$\Delta i \leftarrow N^2$ \;
			\eIf{$V_f$ \neq $S_i$}{
				atualizaOsValores\;
				$N \leftarrow V_f$ + 2\;
			}{
				$N \leftarrow S_i$ - 7\;
			}
			
			$N \leftarrow N + 1$ \;
		}
		
\caption{Como escrever algoritmos  em \LaTeX2e\label{meualgoritmo}}
\end{algorithm}

Referenciando-o no texto \autoref{meualgoritmo}.
```

Resultado: 

![](https://files.gitter.im/abntex/limarka/JVNz/Captura-de-Tela-_271_.png)


Os comandos que podem ser utilizados estão na documentação, mas segue abaixo um pequeno resumo de alguns dos mais úteis:

Ponto e Vírgula:

- `\;`

Ifs:

- `\If{condição}{then block}`
- `\Else{else block}`
- `\ElseIf{elseif block}`
- `\eIf{condition}{then block}{else block}`

Switchs:

- `\Switch{condition}{Switch block}`
- `\Case{a case}{case block}`
- `\Other{otherwise block}`

Loops:

- `\For{condition}{text loop}`
- `\While{condition}{text loop}`
- `\ForEach{condition}{text loop}`
- `\Repeat{end condition}{text loop}`

Input e Output:

- `\KwIn{input}`
- `\KwOut{output}`

Comentários:

- `\tcc{line(s) of comment}: Comentários de Trecho (/* */)`
- `\tcp{line(s) of comment}: Comentários de Linha (//  )`

Observações:
             
- Para mais detalhes de personalização, consultar a [documentação](https://www.tug.org/texlive/Contents/live/texmf-dist/doc/latex/algorithm2e/algorithm2e.pdf).

- Os comandos de atribuição e invocação de funções podem ser escritos naturalmente no bloco do algoritmo,  desde que circundados por $ (`$ N = 2 $`) e SEMPRE termine com o `;` (caso não adicionar o ponto e virgula, as instruções serão geradas na frente da instrução anterior), utilizando as marcações LaTeX padrão, como `\leftarrow`,  `\neq`, `\bf`, etc.

- É possível utilizar o `\listofalgorithms` (como o list of figures) normalmente no início do documento. A descrição do algoritmo no list será o texto introduzido em `\caption{}` de cada algoritmo:

![](https://i.imgur.com/ghng8Ag.png)
