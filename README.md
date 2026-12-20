# Equação de Poisson aplicada ao potencial eletrostático

## 1. Introdução e formulação do problema

A Equação de Poisson é uma equação diferencial parcial (EDP) elíptica de segunda ordem que, na eletrostática, relaciona a distribuição de carga elétrica ao potencial elétrico em uma região do espaço.

Neste trabalho, considera-se uma região retangular bidimensional, com densidade volumétrica de carga uniforme e permissividade elétrica constante.

A EDP que descreve o problema é dada por:

$$
\nabla^2 V(x,y) =
\frac{\partial^2 V}{\partial x^2}
+
\frac{\partial^2 V}{\partial y^2}
=
-\frac{\rho_0}{\varepsilon}
$$

com:

$$
(x,y)\in\Omega=(0,L)\times(0,H)
$$

O lado esquerdo representa o Laplaciano do potencial elétrico, enquanto o lado direito representa o termo fonte associado à densidade de carga. Na ausência de cargas, a EDP se reduz à Equação de Laplace:

$$
\nabla^2 V=0
$$

## 2. Objetivo

Determinar a distribuição do potencial eletrostático \(V(x,y)\) no interior da região retangular por meio de duas abordagens:

- **Solução analítica:** utilizando separação de variáveis e séries de Fourier.
- **Solução numérica:** utilizando diferenças finitas, com resolução direta do sistema linear e pelo método iterativo de Gauss-Seidel.

Busca-se comparar os resultados, analisar a convergência com o refinamento da malha e determinar o valor máximo do potencial e sua localização, mantendo os mesmos parâmetros físicos e condições de contorno em ambas as abordagens.

## 3. Parâmetros físicos

| Símbolo | Descrição física | Valor adotado | Unidade |
|:---:|---|:---:|:---:|
| \(L\) | Comprimento da região na direção \(x\) | 1,0 | m |
| \(H\) | Altura da região na direção \(y\) | 0,6 | m |
| \(\rho_0\) | Densidade volumétrica de carga elétrica positiva e uniforme | \(10^{-9}\) | C/m³ |
| \(\varepsilon\) | Permissividade elétrica do meio, adotada como a do vácuo (\(\varepsilon_0\)) | \(8,854\times10^{-12}\) | F/m |
| \(V(x,y)\) | Potencial eletrostático em cada ponto da região | A determinar | V |
| \(x,y\) | Coordenadas espaciais da região retangular | \(0\leq x\leq L\); \(0\leq y\leq H\) | m |

A densidade de carga representa a quantidade de carga elétrica por unidade de volume, enquanto a permissividade caracteriza a resposta elétrica do meio. A razão \(\rho_0/\varepsilon\) determina a intensidade do termo fonte da EDP.

## 4. Condições de contorno

São impostas condições de contorno de Dirichlet homogêneas, ou seja, o potencial elétrico é nulo nas quatro bordas do retângulo, correspondendo a fronteiras mantidas no potencial de referência de zero volt:

$$
V(0,y)=0,\qquad V(L,y)=0
$$

$$
V(x,0)=0,\qquad V(x,H)=0
$$

Como a distribuição de carga é positiva e uniforme e as condições de contorno são simétricas, espera-se que o potencial seja positivo no interior da região e que seu máximo ocorra no centro geométrico:

$$
(x_{\max},y_{\max})=
\left(\frac{L}{2},\frac{H}{2}\right)
=(0,5;\,0,3)\ \text{m}
$$

Essa previsão física serve como referência para a análise das soluções obtidas computacionalmente.

## 5. Parâmetros computacionais

A solução analítica por série de Fourier é avaliada em uma malha de \(100\times100\) pontos, considerando 50 índices ímpares em cada direção.

Na abordagem numérica, utiliza-se inicialmente uma malha de \(5\times5\) pontos, posteriormente refinada para \(40\times40\) pontos.

O método de Gauss-Seidel utiliza os seguintes parâmetros:

| Parâmetro | Valor |
|---|---:|
| Malha inicial | \(5\times5\) |
| Malha refinada | \(40\times40\) |
| Malha da solução analítica | \(100\times100\) |
| Índices ímpares por direção na série | 50 |
| Tolerância | \(10^{-6}\) |
| Número máximo de iterações | 100.000 |

---
