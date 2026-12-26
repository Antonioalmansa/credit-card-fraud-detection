# credit-card-fraud-detection
# Detecção de Fraudes em Cartões de Crédito com Python

## 1. Sobre o projeto

Este projeto tem como objetivo desenvolver e comparar modelos de Machine Learning para identificar transações fraudulentas com cartões de crédito.

O trabalho explora diferentes algoritmos de classificação e avalia sua capacidade de detectar fraudes em um conjunto de dados altamente desbalanceado, no qual as transações fraudulentas representam uma pequena parcela do total.

O projeto foi desenvolvido em Python, utilizando o Google Colab.

## 2. Conjunto de dados (Dataset)

Foi utilizado o dataset **Credit Card Fraud Detection**, disponível publicamente em:

https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv

O conjunto de dados contém transações realizadas com cartões de crédito e apresenta as seguintes variáveis:

- `Time`: tempo decorrido desde a primeira transação registrada.
- `Amount`: valor da transação.
- `V1` a `V28`: variáveis transformadas por meio da técnica PCA (Principal Component Analysis).
- `Class`: variável-alvo (0 = transação legítima; 1 = transação fraudulenta).

Um dos principais desafios desse conjunto de dados é o forte desbalanceamento entre as classes, já que as fraudes representam uma proporção muito pequena das transações.

## 3. Ferramentas e tecnologias utilizadas

- Python
- Pandas e NumPy
- Matplotlib e Seaborn
- Scikit-learn
- XGBoost
- SHAP
- Google Colab

## 4. Preparação dos dados

Foram realizadas as seguintes etapas:

- Análise exploratória dos dados.
- Verificação de valores ausentes e registros duplicados.
- Transformação logarítmica da variável `Amount` utilizando `np.log1p`.
- Separação das variáveis preditoras e da variável-alvo.
- Divisão dos dados em conjuntos de treinamento e teste, utilizando estratificação para preservar a proporção das classes.
- Padronização das variáveis para a Regressão Logística, utilizando Pipeline para evitar vazamento de dados (*data leakage*).

Para lidar com o desbalanceamento das classes, foram utilizados mecanismos de ponderação da classe minoritária nos modelos.

## 5. Modelos desenvolvidos

Foram treinados e comparados três algoritmos de classificação:

1. **Regressão Logística:** utilizada como modelo de referência.
2. **Random Forest:** modelo baseado em um conjunto de árvores de decisão, com ponderação das classes.
3. **XGBoost:** algoritmo de boosting, configurado para considerar o desbalanceamento das classes.

Também foram testados diferentes limiares de decisão (*thresholds*) para avaliar o equilíbrio entre a detecção de fraudes e a ocorrência de falsos positivos.

## 6. Avaliação dos modelos

Foram utilizadas as seguintes métricas:

- **Precision:** proporção das transações classificadas como fraude que realmente são fraudulentas.
- **Recall:** proporção das fraudes reais que o modelo consegue identificar.
- **F1-score:** média harmônica entre precision e recall.
- **ROC-AUC:** capacidade do modelo de distinguir entre as duas classes.
- **PR-AUC:** desempenho considerando precision e recall, especialmente relevante em conjuntos de dados desbalanceados.

### Resultados finais

Os resultados abaixo foram obtidos no conjunto de teste:

| Modelo | Precision | Recall | F1-score | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|
| Regressão Logística | 0.0603 | 0.9184 | 0.1131 | 0.9711 | 0.7113 |
| Random Forest | 0.9222 | 0.8469 | 0.8830 | 0.9529 | 0.8543 |
| XGBoost | 0.5548 | 0.8776 | 0.6798 | 0.9810 | 0.8492 |

## 7. Interpretabilidade do modelo

Para compreender melhor as decisões do Random Forest, foi realizada uma análise de importância das variáveis e uma interpretação utilizando SHAP (*SHapley Additive exPlanations*).

A análise permitiu identificar quais variáveis mais influenciam as previsões do modelo e observar como seus valores contribuem para a classificação das transações.

É importante destacar que as variáveis `V1` a `V28` foram obtidas por meio de uma transformação PCA e, portanto, não possuem interpretação direta como características originais das transações.

## 8. Conclusões

Entre os três modelos avaliados, o **Random Forest apresentou o melhor equilíbrio entre a identificação de fraudes e a redução de falsos positivos**.

Após o ajuste do limiar de decisão para 0.3, o modelo alcançou os seguintes resultados:

- Precision: 92,22%.
- Recall: 84,69%.
- F1-score: 88,30%.
- PR-AUC: 0,8543.

No conjunto de teste, o modelo identificou corretamente 83 das 98 transações fraudulentas, com apenas 7 falsos positivos.

O XGBoost apresentou o maior ROC-AUC (0,9810) e um recall de 87,76%, mas gerou um número maior de falsos positivos.

A Regressão Logística apresentou um recall elevado, mas uma precision muito baixa, indicando um grande volume de falsos alertas.

Os resultados demonstram a importância de escolher métricas adequadas para problemas com classes desbalanceadas. Também evidenciam que o ajuste do limiar de decisão pode influenciar significativamente o desempenho de um modelo de classificação.

## 9. Estrutura do repositório

```text
credit-card-fraud-detection/
│
├── credit_card_fraud_detection.ipynb
├── README.md
└── requirements.txt
```

O arquivo original do dataset não está incluído no repositório. Os dados são baixados diretamente da fonte pública indicada no notebook.

## 10. Como executar o projeto

1. Acesse o notebook no Google Colab.
2. Instale as dependências listadas no arquivo `requirements.txt`.
3. Execute as células do notebook na ordem apresentada.
4. O dataset será carregado diretamente da fonte pública.

## 11. Autor

Projeto desenvolvido como parte de um processo de formação em Python, análise de dados e Machine Learning.

**Autor:** Antonio Javier Almansa Salinas

**Tecnologias:** Python | Machine Learning | Scikit-learn | XGBoost | SHAP
