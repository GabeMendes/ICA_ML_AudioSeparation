# Separação de Fontes Musicais e Classificação de Instrumentos

## Proposta

Este projeto combina **Análise de Componentes Independentes (ICA)** para separar as fontes sonoras de uma mistura musical com **técnicas de aprendizado de máquina** para classificar o instrumento correspondente a cada fonte separada.

## Metodologia

### Fundamento teórico do ICA

A extração de componentes independentes baseia-se no **Teorema do Limite Central**:

> A soma de variáveis aleatórias independentes tende a uma distribuição mais próxima da normal do que as variáveis originais.

Os sinais misturados $X_i$ são gerados por uma combinação linear ponderada das fontes originais $S_j$:

$$X_i = \sum_{j} a_{ij} S_j$$

Como consequência, cada mistura $X_i$ apresenta uma distribuição mais próxima da Gaussiana do que as fontes $S_j$. O ICA explora essa propriedade: busca-se, por otimização, os componentes que **maximizam a não-Gaussianidade** (ou seja, que **minimizam a Gaussianidade**) das fontes estimadas, o que maximiza sua independência estatística e, portanto, sua separação.

### Etapas do pipeline

1. **Carregamento do áudio:** leitura da mistura multicanal e reamostragem.
2. **Separação de fontes:** aplicação do ICA para estimar as componentes independentes.
3. **Classificação:** extração de características e classificação do instrumento de cada componente com aprendizado de máquina.
