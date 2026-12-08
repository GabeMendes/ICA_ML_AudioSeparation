## Orientações para execução do código

O notebook pode ser executado **de forma integral**. Todos os arquivos necessários são baixados automaticamente, seja do **Kaggle** (conjunto de dados IRMAS), seja de uma **pasta do Google Drive pessoal do autor**, sem necessidade de download manual.

### Executando sem retreinar a CNN

Caso não deseje que o treinamento da CNN ocorra novamente, siga os passos abaixo:

1. Execute as células **sequencialmente** desde o início do notebook até a célula que define a função `SpecAugment`, no **tópico 2.2 da Parte 3**.
2. Pule as células de treinamento.
3. Execute todas as células do **tópico 2.5 em diante**.

Seguindo essa ordem, as demais células funcionam normalmente, sem erros.
