# Equação de Poisson aplicada ao potencial eletrostático

## Introdução e formulação do problema

A Equação de Poisson é uma equação diferencial parcial (EDP) elíptica de segunda ordem que, na eletrostática, relaciona a distribuição de carga elétrica ao potencial elétrico em uma região do espaço. Neste trabalho, considera-se uma região retangular bidimensional, com densidade volumétrica de carga uniforme e permissividade elétrica constante.

A EDP que descreve o problema é dada por:

```math
\nabla^2 V(x,y)=\frac{\partial^2 V}{\partial x^2}+\frac{\partial^2 V}{\partial y^2}=-\frac{\rho_0}{\varepsilon}
```

Em que o lado esquerdo representa o Laplaciano do potencial elétrico e o lado direito representa o termo fonte associado à densidade de carga. Na ausência de cargas, a equação se reduz à Equação de Laplace, dada por $\nabla^2 V=0$.

## Objetivo

Determinar a distribuição do potencial eletrostático $V(x,y)$ no interior da região retangular por meio de duas abordagens: a solução analítica, utilizando separação de variáveis e séries de Fourier, e a solução numérica, utilizando diferenças finitas, com resolução direta do sistema linear e pelo método iterativo de Gauss-Seidel. Busca-se comparar os resultados, analisar a convergência com o refinamento da malha e determinar o valor máximo do potencial e sua localização.

## Parâmetros físicos

| Símbolo | Descrição física | Valor adotado |
|:---:|:---|:---:|
| $L$ | Comprimento da região na direção $x$ | $1,0$ m |
| $H$ | Altura da região na direção $y$ | $0,6$ m |
| $\rho_0$ | Densidade volumétrica de carga elétrica | $10^{-9}$ C/m³ |
| $\varepsilon$ | Permissividade elétrica do vácuo | $8,854\times10^{-12}$ F/m |

A densidade de carga representa a quantidade de carga elétrica por unidade de volume, enquanto a permissividade caracteriza a resposta elétrica do meio. A razão $\rho_0/\varepsilon$ determina a intensidade do termo fonte da equação.

## Condições de contorno

São impostas condições de contorno de Dirichlet homogêneas, ou seja, o potencial elétrico é nulo nas quatro bordas do retângulo:

```math
V(0,y)=0,\qquad V(L,y)=0
```

```math
V(x,0)=0,\qquad V(x,H)=0
```

Como a distribuição de carga é positiva e uniforme e as condições de contorno são simétricas, espera-se que o potencial seja positivo no interior da região e que seu máximo ocorra no centro geométrico:

```math
(x_{\max},y_{\max})=\left(\frac{L}{2},\frac{H}{2}\right)=(0,5;\,0,3)\text{ m}
```

Essa previsão serve como referência para a análise das soluções obtidas.

## Parâmetros computacionais

A solução analítica por séries de Fourier é avaliada em uma malha de $100\times100$ pontos, considerando 50 índices ímpares em cada direção.

Na abordagem numérica, utiliza-se inicialmente uma malha de $5\times5$ pontos, posteriormente refinada para $40\times40$ pontos. O método de Gauss-Seidel utiliza tolerância de $10^{-6}$ para o erro relativo entre iterações sucessivas e limite máximo de 100.000 iterações.

## Tecnologias utilizadas

O projeto foi desenvolvido em Python, utilizando as seguintes bibliotecas:

- **NumPy:** operações matriciais e cálculos numéricos.
- **SymPy:** manipulação simbólica.
- **Matplotlib:** geração de gráficos e visualização dos resultados.
