# Métodos Numéricos — Notebooks em Python

Coleção de notebooks em **Python** (Jupyter, só `numpy` + `matplotlib`) com o
resumo teórico e a implementação comentada, passo a passo, dos métodos
numéricos da disciplina de Cálculo Numérico. Cada notebook é autossuficiente:
objetivo → teoria → implementação → exemplo resolvido → experimentos →
exercícios → referências. 

**Estado atual da coleção:** a numeração segue a **ordem da ementa** de
Cálculo Numérico, do 01 ao 11. Está publicado o bloco final, o de
**equações diferenciais ordinárias (EDOs)**, notebooks 07–11, pensado para
a orientação dos alunos nesse tema. Os tópicos anteriores da ementa
(01 aritmética de ponto flutuante, 02 zeros de funções reais, 03 sistemas
lineares, 04 interpolação polinomial, 05 integração numérica e
06 quadrados mínimos lineares) entram futuramente, nessa ordem; o roteiro
completo está em [`roteiro-colecao.md`](roteiro-colecao.md).

## Autoria

**Vanilson G. Pereira** — ORCID:
[0000-0002-6963-2829](https://orcid.org/0000-0002-6963-2829)

## Como citar

Pereira, Vanilson G. (2026). *Métodos Numéricos — Notebooks em Python*
(versão 1.1.0) [Notebooks Jupyter]. ORCID:
[0000-0002-6963-2829](https://orcid.org/0000-0002-6963-2829).

Os metadados de citação também estão no arquivo
[`CITATION.cff`](CITATION.cff), usado pelo GitHub para gerar a citação do
repositório.

## Os tópicos, na ordem da ementa

Os notebooks 01–06, correspondentes aos seis primeiros tópicos da ementa,
estão em preparação:

- **01 — Aritmética de ponto flutuante e erros** (a criar)
- **02 — Zeros de funções reais** (a criar)
- **03 — Sistemas lineares** (a criar)
- **04 — Interpolação polinomial** (a criar)
- **05 — Integração numérica** (a criar)
- **06 — Quadrados mínimos lineares** (a criar)

O bloco publicado é o último tópico da ementa, o tratamento de equações
diferenciais ordinárias, notebooks 07–11. Todos os notebooks 07–10 usam o
mesmo problema de teste,
$y' = y - t^2 + 1$, $y(0) = 0{,}5$, em $[0, 2]$, com solução exata conhecida,
para o erro de cada método poder ser medido de verdade.

### 07 — Euler's method e modified Euler (Heun's method)

[`07-euler-and-modified-euler.ipynb`](07-euler-and-modified-euler.ipynb)

Os dois single-step methods mais simples para o problema de valor inicial
(PVI): o Euler's method, derivado por Taylor, com erro local $O(h^2)$ e
global $O(h)$; e o modified Euler (Heun's method), predictor–corrector de uma
correção, com erro local $O(h^3)$ e global $O(h^2)$. Exemplo resolvido com
$h = 0{,}1$ em tabela e gráfico, e experimento variando $h$ que confirma as
ordens 1 e 2, com discussão de erro × custo.

### 08 — Runge–Kutta second-order (RK2) e fourth-order (RK4)

[`08-runge-kutta.ipynb`](08-runge-kutta.ipynb)

A ideia dos Runge–Kutta methods: ordem alta sem derivadas de $f$, usando
estágios intermediários. O RK2 como família (Heun e midpoint) e o RK4
clássico, com a leitura geométrica dos quatro estágios e pesos 1-2-2-1.
Tabela comparativa com Euler e Heun do notebook 07 (ordem × avaliações de
$f$ por passo), exemplo resolvido e experimento de ordem variando $h$:
o erro do RK2 cai por fator 4 e o do RK4 por fator 16 a cada divisão de
$h$ por 2.

### 09 — Comparação dos quatro métodos

[`09-comparacao-dos-metodos.ipynb`](09-comparacao-dos-metodos.ipynb)

Euler, modified Euler, RK2 e RK4 lado a lado no mesmo problema. Primeiro
com o mesmo passo $h$; depois na comparação justa, **erro × custo**, contando
o número total de avaliações de $f$. Inclui a lição "quatro nomes, três
métodos": o modified Euler e o RK2 de Heun são o mesmo método, com
resultados idênticos. Fecha com quando cada método faz sentido, inclusive os
limites: função não suave, problemas rígidos e arredondamento com $h$
pequeno demais.

### 10 — Adams–Bashforth, Adams–Moulton e predictor–corrector

[`10-adams-bashforth-moulton.ipynb`](10-adams-bashforth-moulton.ipynb)

**Multistep methods**: reaproveitar as inclinações já calculadas e
gastar uma única avaliação nova de $f$ por passo. Adams–Bashforth explícito
de 2, 3 e 4 passos (ordens 2, 3 e 4), Adams–Moulton implícito de 2, 3 e 4
passos (ordens 3, 4 e 5, resolvido por fixed-point iteration) e o esquema
predictor–corrector AB4/AM3, com valores iniciais gerados pelo RK4. Comparação
erro × custo com o RK4, contando as avaliações de verdade, partida incluída:
o predictor–corrector entrega erro da mesma ordem do RK4 com cerca de metade
das avaliações, e iterar o implícito até convergir sai mais caro que o RK4.

### 11 — Aplicações: modelo SIR e sistema de Lorenz

[`11-aplicacoes-sir-e-lorenz.ipynb`](11-aplicacoes-sir-e-lorenz.ipynb)

Dos métodos para os problemas reais, agora com **sistemas** de EDOs,
resolvidos com o RK4 e o predictor–corrector da própria coleção, sem solver
pronto. O modelo SIR de epidemia: compartimentos, $R_0$, pico de infectados,
conservação $S + I + R$ e o efeito de uma intervenção que reduz $\beta$. O
sistema de Lorenz: séries temporais, o atrator borboleta em 3D e a
sensibilidade às condições iniciais, com a lição numérica do caos, diminuir
$h$ adia a divergência, não elimina. Fecha com como confiar num resultado
sem solução exata: refinamento, conservação e comparação entre métodos.

## Como usar

**Pré-requisitos:** noções de EDOs e de problema de valor inicial, e o
básico de Python (funções, listas/arrays, gráficos simples). Álgebra linear
ajuda nos tópicos futuros da ementa.

- **Google Colab** (sem instalar nada): abra o notebook desejado no GitHub,
  troque `github.com` por `githubtocolab.com` no endereço — ou use o botão
  *Open in Colab* quando disponível — e execute as células em ordem.
  `numpy` e `matplotlib` já vêm instalados no Colab.
- **No seu computador:** instale Python 3 e as dependências com
  `pip install -r requirements.txt` (só `numpy` e `matplotlib`), mais o
  Jupyter com `pip install jupyter`, e abra o arquivo `.ipynb` com
  `jupyter notebook`. As saídas já vão executadas nos arquivos, então dá
  para ler tudo direto no GitHub sem executar nada.

## Estrutura do repositório

```
metodos-numericos/
├── README.md                               ← esta página: índice e guia da coleção
├── roteiro-colecao.md                      ← roteiro conforme a ementa da disciplina
├── requirements.txt                        ← dependências: numpy e matplotlib
├── CITATION.cff                            ← metadados para citar a coleção
├── LICENSE                                 ← licença MIT do código
├── LICENSE-CC-BY-4.0                       ← licença CC BY 4.0 dos textos e figuras
├── 07-euler-and-modified-euler.ipynb       ← Euler's method e modified Euler (Heun's method)
├── 08-runge-kutta.ipynb                    ← Runge–Kutta second-order (RK2) e fourth-order (RK4)
├── 09-comparacao-dos-metodos.ipynb         ← comparação erro × custo dos quatro métodos
├── 10-adams-bashforth-moulton.ipynb        ← Adams e predictor–corrector (multistep)
└── 11-aplicacoes-sir-e-lorenz.ipynb        ← aplicações: SIR e Lorenz
```

Convenções para manter a coleção organizada:

- **Um notebook por tema**, numerado (`01-`, `02-`, ...), com nome curto em
  minúsculas e hífens. A numeração segue a ordem da ementa: os notebooks
  07–11 são o bloco de EDOs, último tópico da disciplina, e os tópicos
  anteriores entram como 01–06, sem renumerar os existentes.
- **Mesma estrutura interna** em todos: objetivo → teoria → implementação →
  exemplo → experimentos → exercícios → referências. O aluno aprende onde
  procurar cada coisa.
- **Só `numpy` + `matplotlib`**, para rodar em qualquer lugar, inclusive no
  Colab gratuito. Nada de solver pronto (`scipy`/`odeint`): implementar o
  método é o conteúdo da coleção.
- **Saídas executadas salvas no arquivo**, para ler direto no GitHub.
- Problema de teste **separado** da implementação do método.

## Roteiro conforme a ementa da disciplina

A coleção segue a ementa de **Cálculo Numérico** (optativa, 60 h,
pré-requisito Álgebra Linear) do PPC novo da FAMAT/UFPA: aritmética de ponto
flutuante, zeros de funções reais, sistemas lineares, interpolação
polinomial, integração numérica, quadrados mínimos lineares e tratamento de
equações diferenciais ordinárias. O roteiro completo, com o mapa
ementa × notebooks, está em [`roteiro-colecao.md`](roteiro-colecao.md).

## Bibliografia

A coleção é em **Python**; as referências abaixo são as dos métodos e as do
ambiente de trabalho (Python científico e notebooks).

### Livros de métodos numéricos

- Ruggiero, M. A. G.; Lopes, V. L. R. *Cálculo Numérico: Aspectos Teóricos e
  Computacionais*. 2ª ed. São Paulo: Pearson Makron Books, 1996.
  (Bibliografia básica da disciplina; referência de teoria dos notebooks.)
- Burden, R. L.; Faires, J. D. *Análise Numérica*. Tradução da edição
  norte-americana. São Paulo: Pioneira Thomson Learning, 2003.
  (Bibliografia básica da disciplina; exemplos e exercícios no mesmo
  espírito dos notebooks.)
- Hairer, E.; Nørsett, S. P.; Wanner, G. *Solving Ordinary Differential
  Equations I: Nonstiff Problems*. 2ª ed. Berlin: Springer, 1993.
  (Referência avançada para os single-step e multistep methods dos
  notebooks 07–10.)

### Python científico e notebooks

- Langtangen, H. P. *A Primer on Scientific Programming with Python*.
  Berlin: Springer, 2012. (Bibliografia complementar da disciplina;
  programação científica em Python para quem está começando.)
- Documentação oficial do **NumPy**: <https://numpy.org/doc/>
- Documentação oficial do **Matplotlib**: <https://matplotlib.org/stable/>
- Documentação oficial do **Jupyter**: <https://docs.jupyter.org/>
  e do **Google Colab**: <https://colab.research.google.com/>

### Artigos sobre ensino com notebooks e Python

1. Ogueda-Oliva, A.; Seshaiyer, P. Literate Programming for Motivating and
   Teaching Neural Network-Based Approaches to Solve Differential Equations.
   *International Journal of Mathematical Education in Science and
   Technology*, 55(2), 509–542, 2024.
   DOI: [10.1080/0020739X.2023.2249901](https://doi.org/10.1080/0020739X.2023.2249901)
   (acesso fechado; módulos abertos online). Fundamentação do formato
   notebook, texto e código intercalados, no ensino de EDOs.
2. Seebut, S.; Wongsason, P.; Kim, D. Combining GPT and Colab as learning
   tools for students to explore the numerical solutions of difference
   equations. *EURASIA Journal of Mathematics, Science and Technology
   Education*, 20(1), em2377, 2024.
   DOI: [10.29333/ejmste/13905](https://doi.org/10.29333/ejmste/13905)
   (acesso aberto). Evidência sobre o Colab como ambiente de aprendizagem de
   métodos numéricos, onde estes notebooks abrem sem instalação.
3. Chow, A. N.; Harrington, P. D.; Leung, F.-S. A three-pronged lesson in
   differential equations in a calculus course: analytical, numerical,
   experimental. *Teaching Mathematics and its Applications*, 43(2),
   147–155, 2024.
   DOI: [10.1093/teamat/hrad005](https://doi.org/10.1093/teamat/hrad005)
   (versão dos autores aberta). O Euler's method como porta de entrada,
   em diálogo com o notebook 07.
4. Workineh, Y.; Mekonnen, H.; Belew, B. Numerical methods for solving
   second-order initial value problems of ordinary differential equations
   with Euler and Runge-Kutta fourth-order methods. *Frontiers in Applied
   Mathematics and Statistics*, 10, 1360628, 2024.
   DOI: [10.3389/fams.2024.1360628](https://doi.org/10.3389/fams.2024.1360628)
   (acesso aberto; leitura complementar à comparação do notebook 09).

### Comparação de solvers (leitura aplicada)

- Soetaert, K.; Petzoldt, T.; Setzer, R. W. Solving Differential Equations
  in R. *The R Journal*, 2(2), 5–15, 2010.
  DOI: [10.32614/RJ-2010-013](https://doi.org/10.32614/RJ-2010-013)
  (acesso aberto). Compara famílias de solvers, Runge–Kutta, Adams e BDF,
  inclusive no problema rígido de Van der Pol. É em **R**, não em Python:
  vale pela comparação erro × custo e por mostrar onde os métodos
  explícitos encontram o limite, não pelo código.

## Licença

Copyright © 2026 Vanilson G. Pereira.

- **Textos e figuras:** os textos explicativos, as figuras e os demais
  conteúdos que não são código estão licenciados sob a
  [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt-br),
  com atribuição a **Vanilson G. Pereira**. Consulte o arquivo
  [`LICENSE-CC-BY-4.0`](LICENSE-CC-BY-4.0).
- **Código:** o código-fonte, incluindo as células de código dos notebooks,
  está licenciado sob a [MIT License](LICENSE).

Nos notebooks, que combinam texto, figuras e código, cada licença se aplica
à respectiva parte. Referências bibliográficas e materiais de terceiros
citados permanecem sob os direitos e as licenças de seus respectivos
titulares.
