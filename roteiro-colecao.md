# Roteiro da coleção de notebooks — ajustado à ementa de Cálculo Numérico

Estado atual: a numeração da coleção segue a ordem da ementa, do 01 ao
11. Os notebooks 07–11, bloco de equações diferenciais ordinárias
(EDOs), último tópico da ementa, estão publicados para uso na orientação
de alunos nesse tema. Os tópicos anteriores, notebooks 01–06, entram
futuramente, na ordem da disciplina. O roteiro segue a ementa oficial de Cálculo Numérico
do PPC novo da FAMAT/UFPA (anexos do projeto pedagógico de Matemática,
Matemática — Breves). Temas fora da ementa ficam em **stand-by**.

## A disciplina no PPC

- **Cálculo Numérico** — categoria: **optativa** (Anexo III, Disciplinas
  Optativas; ementário no Anexo V).
- **Carga horária:** 60 h teóricas (0 prática, 0 extensão, 0 distância;
  total 60 h).
- **Período:** não fixado no PPC, por ser optativa.
- **Pré-requisito:** Álgebra Linear (obrigatória, 90 h).
- **Ementa (descrição, transcrição fiel):** "Aritmética de ponto flutuante.
  Zeros de funções reais. Sistemas lineares. Interpolação polinomial.
  Integração numérica. Quadrados mínimos lineares. Tratamento de equações
  diferencias ordinárias." [sic]
- **Bibliografia básica:** Barroso, Leônidas Conceição. *Cálculo Numérico
  (Com aplicações)*, 2ª ed., São Paulo, ARBRA [sic], 1987; Ruggiero, Márcia
  A. Gomes; Lopes, Vera Lúcia da Rocha. *Cálculo Numérico — Aspectos
  Teóricos e Computacionais*, 2ª ed., Pearson, 1996; Burden, R. L.; Farias
  [sic, por Faires], J. D. *Análise Numérica*, Pioneira, 2003.
- **Bibliografia complementar:** Cunha, Maria Cristina. *Métodos Numéricos*,
  2ª ed., Editora da Unicamp, 2000; Conte, S. D.; de Boor, C. *Elementary
  Numerical Analysis*, McGraw-Hill, 1987; Quarteroni, Alfio; Saleri, Fausto.
  *Cálculo Científico com Matlab e Octave*, Springer, 2007; Kincaid, David;
  Cheney, Ward. *Numerical Analysis*, Brooks-Coke [sic], 1991; Claudio,
  Dalcidio Moraes; Marins, Jussara Maria. *Cálculo Numérico Computacional:
  Teoria e Prática*, Atlas; Nunes, Lenimar A. *Introdução à Computação
  Algébrica com Maple*, SBM, 2004; Langtangen, Hans Petter. *A Primer on
  Scientific Programming with Python*, 3ª ed., Springer, 2012.

Disciplinas relacionadas no PPC: **Equações Diferenciais Ordinárias**
(obrigatória, 60 h, 8º período no turno matutino) e **Equações Diferenciais
Ordinárias II** (optativa, 60 h, teoria qualitativa e estabilidade) dão o
lastro teórico do último tópico; **Algoritmos e Programação** (optativa,
60 h, Python e NumPy) é o suporte computacional natural da coleção. Não há
Cálculo Numérico I/II, Métodos Numéricos nem Análise Numérica como
disciplinas separadas no PPC.

## Mapa ementa × notebooks, na ordem da disciplina

| # | Tópico da ementa | Notebook | Estado |
|---|-----------------|----------|--------|
| 1 | Aritmética de ponto flutuante | 01, a criar | **próximo** |
| 2 | Zeros de funções reais | 02, a criar | a criar |
| 3 | Sistemas lineares | 03, a criar | a criar |
| 4 | Interpolação polinomial | 04, a criar | a criar |
| 5 | Integração numérica | 05, a criar | a criar |
| 6 | Quadrados mínimos lineares | 06, a criar | a criar |
| 7 | Tratamento de equações diferenciais ordinárias | 07–11 prontos | pronto, com profundidade acima da ementa |

Leitura do mapa: a coleção atual cobre, com folga, apenas o **último**
tópico da ementa. Os notebooks 07–11 (Euler's method/modified Euler (Heun's method), RK2/RK4, comparação
erro × custo, Adams/predictor–corrector, aplicações SIR e Lorenz) já
entregam o bloco de EDOs inteiro; Adams e predictor–corrector nem são
nomeados na ementa, que é genérica nesse tópico. Faltam os seis primeiros
tópicos, que passam a ser a fila de produção, na ordem da ementa.

## Próximos notebooks, na ordem da ementa

Os tópicos restantes entram como notebooks 01–06, na ordem da ementa,
sem renumerar os notebooks 07–11 já publicados.

### 01 — Aritmética de ponto flutuante e erros
- **Ementa:** tópico 1. Representação binária, épsilon de máquina,
  arredondamento, erros absoluto/relativo, cancelamento catastrófico,
  propagação de erros.
- **Experimento central:** somar 0,1 dez vezes e comparar com 1; épsilon de
  máquina achado por bisseção em Python; cancelamento em
  (1 − cos x)/x² para x pequeno, com e sem a forma estável.
- **Pré-requisito:** nenhum da coleção; é a porta de entrada. **Nível:**
  núcleo, curto.

### 02 — Zeros de funções reais
- **Ementa:** tópico 2. Bisection, false position, fixed-point iteration, Newton's method,
  secant method; convergência e ordem; critério de parada.
- **Experimento central:** mesma função pelos cinco métodos, tabela de
  iterações × erro e ordem observada, no espírito erro × custo dos
  notebooks 09–10.
- **Pré-requisito:** 01 (erro e tolerância). **Nível:** núcleo.

### 03 — Sistemas lineares
- **Ementa:** tópico 3. Gaussian elimination com pivotamento, LU factorization,
  métodos iterativos (Jacobi, Gauss–Seidel), condicionamento.
- **Experimento central:** sistema mal condicionado (Hilbert pequeno)
  mostrando resíduo pequeno com erro grande; Jacobi × Gauss–Seidel no
  mesmo sistema.
- **Pré-requisito:** Álgebra Linear (pré-requisito oficial da disciplina).
  **Nível:** núcleo.

### 04 — Interpolação polinomial
- **Ementa:** tópico 4. Lagrange, Newton (divided differences), erro de
  interpolação, fenômeno de Runge, splines como saída.
- **Experimento central:** interpolar 1/(1+25x²) com nós igualmente
  espaçados × nós de Chebyshev, o gráfico do fenômeno de Runge.
- **Pré-requisito:** 01. **Nível:** núcleo.

### 05 — Integração numérica
- **Ementa:** tópico 5. Trapezoidal rule, Simpson's rule, Newton–Cotes, Gaussian
  quadrature; erro e ordem.
- **Experimento central:** mesma integral pelas regras com n crescendo,
  ordem observada; Gauss com poucos nós vencendo Newton–Cotes com muitos.
  Ponte natural: a trapezoidal rule reaparece no modified Euler (Heun's method) (07) e no
  Adams–Moulton (10).
- **Pré-requisito:** 04 ajuda, não é obrigatório. **Nível:** núcleo.

### 06 — Quadrados mínimos lineares
- **Ementa:** tópico 6. Ajuste linear e polinomial, equações normais,
  resíduo, leitura geométrica (projeção).
- **Experimento central:** ajustar reta e parábola a dados com ruído;
  equações normais × solução por `numpy.linalg.lstsq` em problema mal
  condicionado, ligando com o 03.
- **Pré-requisito:** 03. **Nível:** núcleo. Atenção: este é o ajuste
  **linear** da ementa; o ajuste de parâmetro de EDO a dados (SIR) é outro
  tema e segue em stand-by, abaixo.

### Bloco de EDOs (07–11, publicados)
- **Ementa:** tópico 7, "tratamento de equações diferenciais ordinárias".
- 07 Euler's method e modified Euler (Heun's method); 08 Runge–Kutta
  second-order (RK2) e fourth-order (RK4); 09 comparação dos quatro
  métodos (erro × custo); 10 Adams–Bashforth–Moulton +
  predictor–corrector; 11 aplicações SIR e Lorenz.
- A profundidade (Adams, predictor–corrector, sistemas caóticos) vai além do
  que a ementa nomeia; fica como aprofundamento do tópico, sem custo para
  a disciplina.

## Stand-by: propostos fora da ementa

Os temas abaixo ficam guardados para uma etapa posterior, sem entrar
na fila enquanto a ementa mandar.

| Tema em stand-by | Por que espera |
|------------------|----------------|
| Adaptive step size (Runge–Kutta–Fehlberg / Dormand–Prince) | Não está na ementa; o bloco de EDOs já está completo para a disciplina |
| Problemas rígidos e métodos implícitos (implicit Euler, implicit trapezoidal rule, BDF) | Não está na ementa; o implícito já aparece no Adams–Moulton do 10 |
| Estabilidade e regiões de estabilidade | Não está na ementa de Cálculo Numérico; "noções de estabilidade" aparecem em EDO II, optativa teórica |
| Taylor methods | Não está na ementa |
| Problemas de valor de contorno (tiro, diferenças finitas) | Não está na ementa, que fala em EDOs sem distinguir PVI/PVC; o bloco pronto é de PVI |
| Ajuste de modelo a dados com EDO (estimar β do SIR) | Não está na ementa; o tópico 6 é quadrados mínimos **lineares** (notebook 06 acima) |
