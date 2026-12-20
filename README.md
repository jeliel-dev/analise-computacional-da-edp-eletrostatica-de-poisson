# Equação de Poisson aplicada ao potencial eletrostático

## 1. Introdução e formulação do problema

A Equação de Poisson é uma equação diferencial parcial (EDP) elíptica de segunda ordem que, na eletrostática, relaciona a distribuição espacial de cargas elétricas ao potencial elétrico em uma determinada região.

Neste trabalho, considera-se um domínio retangular bidimensional, com densidade volumétrica de carga uniforme e permissividade elétrica constante. O problema consiste em determinar a distribuição do potencial eletrostático no interior desse domínio.

A equação governante é dada por:

```math
\nabla^2 V(x,y) =
\frac{\partial^2 V}{\partial x^2}
+
\frac{\partial^2 V}{\partial y^2}
=
-\frac{\rho_0}{\varepsilon}
```

em que:

```math
(x,y)\in\Omega=(0,L)\times(0,H)
```

O operador Laplaciano representa a variação espacial do potencial elétrico, enquanto o termo fonte está associado à densidade volumétrica de carga e à permissividade do meio.

Na ausência de cargas elétricas, a Equação de Poisson reduz-se à Equação de Laplace:

```math
\nabla^2 V=0
```

## 2. Objetivo

Determinar a distribuição do potencial eletrostático $V(x,y)$ no interior de uma região retangular por meio de uma solução analítica, utilizando separação de variáveis e séries de Fourier, e de soluções numéricas, utilizando diferenças finitas com resolução direta do sistema linear e o método iterativo de Gauss-Seidel.

Os resultados são utilizados para comparar as abordagens, analisar a convergência das soluções com o refinamento da malha e determinar o valor máximo do potencial e sua localização.

## 3. Parâmetros físicos

| Símbolo | Descrição física | Valor adotado | Unidade |
|:---:|---|:---:|:---:|
| $L$ | Comprimento da região na direção $x$ | 1,0 | m |
| $H$ | Altura da região na direção $y$ | 0,6 | m |
| $\rho_0$ | Densidade volumétrica de carga elétrica positiva e uniforme | $10^{-9}$ | C/m³ |
| $\varepsilon$ | Permissividade elétrica do meio, adotada como a do vácuo ($\varepsilon_0$) | $8,854\times10^{-12}$ | F/m |
| $V(x,y)$ | Potencial eletrostático em cada ponto da região | A determinar | V |
| $(x,y)$ | Coordenadas espaciais do domínio retangular | $0\leq x\leq L$; $0\leq y\leq H$ | m |

A razão $\rho_0/\varepsilon$ determina a intensidade do termo fonte da EDP e influencia diretamente a distribuição do potencial eletrostático.

## 4. Condições de contorno

São impostas condições de contorno de Dirichlet homogêneas, estabelecendo potencial elétrico nulo nas quatro bordas do domínio. Dessa forma, todas as fronteiras são mantidas no potencial de referência de zero volt.

Matematicamente, as condições são:

```math
V(0,y)=0,\qquad V(L,y)=0
```

```math
V(x,0)=0,\qquad V(x,H)=0
```

Considerando a distribuição uniforme e positiva de carga elétrica, juntamente com as condições de contorno simétricas, espera-se um potencial positivo no interior do domínio, com valor máximo no centro geométrico da região.

A localização esperada do máximo é:

```math
(x_{\max},y_{\max})=\left(\frac{L}{2},\frac{H}{2}\right)
```

Substituindo as dimensões adotadas:

```math
(x_{\max},y_{\max})=(0,5;\,0,3)\ \text{m}
```
Essa posição serve como referência para avaliar os resultados obtidos numericamente.
V(0,y)&=0, & V(L,y)&=0,\\
V
```
```

Essa posição serve como referência para avaliar os resultados obtidos numericamente.
V(0,y)&=0, & V(L,y)&=0,\\
V
