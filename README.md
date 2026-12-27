# Calculadora de Funções e Estatística

Projeto escrito em **linguagem C** (exercício da disciplina AP2-PC).

## O que o programa faz
Calculadora com menu de operações matemáticas e estatísticas usadas em aula:
 Bhaskara, correlação de Pearson, Pitágoras, combinação/arranjo, áreas e volumes,
distância entre pontos, juros compostos e estatística descritiva (desvio padrão,
mediana e moda).

## Menu principal
1. Fórmula de Bhaskara
2. Correlação de Pearson
3. Teorema de Pitágoras
4. Combinação e Arranjo
5. Áreas e Volumes
6. Distância entre pontos
7. Cálculo e demonstração de juros compostos
8. Estatísticas (desvio padrão, mediana e moda)
0. Sair

## Funções do programa
`calcularBhaskara`, `calcularPearson`, `calcularPitagoras`, `calcularCombinacaoEArranjo`,
`calcularAreasEVolumes`, `distanciaEntrePontos`, `calcularJurosCompostos`,
`calcularEstatisticas`, `calcularDesvioPadrao`, `calcularMediana`, `calcularModa`,
`ordenarVetor`, `limparBuffer`

## Como compilar e rodar
```bash
gcc -o calculadora_funcoes calculadora_funcoes_bhaskara_estatisticas.c -lm -llocale
./calculadora_funcoes
```

## Observações
- Compila sem erros; usa `setlocale` para exibir acentos corretamente.
