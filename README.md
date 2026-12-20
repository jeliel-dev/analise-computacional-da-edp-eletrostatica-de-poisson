# Análise Computacional da Equação de Poisson Aplicada à Eletrostática

## 1. Introdução e formulação do problema

A Equação de Poisson é uma equação diferencial parcial (EDP) elíptica de segunda ordem que, na eletrostática, relaciona a distribuição de carga elétrica ao potencial elétrico em uma determinada região do espaço.

Neste trabalho, considera-se uma região retangular bidimensional, definida pelo domínio:

```math
\Omega=(0,L)\times(0,H)
```

O objetivo é determinar a distribuição do potencial elétrico no interior dessa região, considerando uma densidade volumétrica de carga elétrica uniforme e positiva.

A Equação de Poisson, aplicada ao problema eletrostático, é expressa por:

```math
\nabla^2 V(x,y)=-\frac{\rho_0}{\varepsilon}
```

Expandindo o operador Laplaciano em coordenadas cartesianas bidimensionais:

```math
\frac{\partial^2 V}{\partial x^2}+
\frac{\partial^2 V}{\partial y^2}
=-\frac{\rho_0}{\varepsilon}
```

Em que:

- $V(x,y)$ representa o potencial elétrico na posição $(x,y)$;
- $\rho_0$ representa a densidade volumétrica de carga elétrica;
- $\varepsilon$ representa a permissividade elétrica do meio;
- $L$ representa o comprimento do domínio;
- $H$ representa a altura do domínio.

A solução da equação permite analisar o comportamento espacial do potencial elétrico e identificar sua distribuição no interior da região estudada.

## 2. Objetivos

O principal objetivo deste projeto é implementar e comparar diferentes métodos de resolução da Equação de Poisson, avaliando suas características e resultados.

Os objetivos específicos são:

- Obter uma solução analítica por meio do método de separação de variáveis e expansão em séries de Fourier;
- Implementar o método das diferenças finitas para discretizar a equação diferencial parcial;
- Resolver o sistema linear resultante por meio de um método direto;
- Implementar o método iterativo de Gauss-Seidel;
- Comparar as soluções obtidas pelos diferentes métodos;
- Analisar a distribuição espacial do potencial elétrico e a localização de seu valor máximo.

## 3. Parâmetros físicos do problema

Para a modelagem do problema, foram adotados os seguintes parâmetros físicos:

| Parâmetro |
