# Jogo de Dados no Copo: uma análise probabilística

O seguinte projeto tem como objetivo realizar uma análise teórica e computacional de um jogo de azar, o qual o jogador busca adivinhar as faces de dois dados em um copo. Com isso tomam-se algumas medidas probabilísticas, como esperança, e discute-se alguns resultados, como Lei dos Grandes Números, Teorema do Limite Central e Desigualdade de Chebyshev.

Além disso, todo este trabalho tem papel de alertar as pessoas que desconhecem o perigo desses jogos disponíveis em grande quantidade.

## Documentos do projeto

O projeto é composto por dois documentos essenciais, sendo eles,

- `docs/jogo-dados-copo.pdf`: texto teórico que mostra toda a matemática de como o jogador a longo prazo perde para a banca.
- `notebook/simulacao_dados.ipynb`: simulação em Python que busca validar de maneira frequentista os resultados obtidos matematicamente.

## Como funciona

Basta o interessado seguir algumas instruções sobre:
1. Abra o notebook `notebook/simulacao_dados.ipynb` no Jupyter;
2. Verifique se as bibliotecas NumPy, pandas e Matplotlib estão instaladas;
3. Execute em ordem todas as células.

Em caso de erro, reporte para que seja possível buscar uma solução.

## Resultados principais

- O jogo não é justo: o lucro líquido do jogador, caso ganhe, é de 4 vezes o valor pago, mas, para que fosse justo, o pagamento deveria ser de 17 vezes (para o caso distinto) ou 35 vezes (para o caso duplo).
- A probabilidade de o jogador possuir lucro positivo tende a zero à medida que n cresce.
- A simulação confirma os resultados teóricos: Teorema do Limite Central, Lei dos Grandes Números e Desigualdade de Chebyshev.

## Licença

Uso livre para estudo e modificação.