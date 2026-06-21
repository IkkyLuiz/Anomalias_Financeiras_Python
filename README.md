# 🔍 Anomaly Detection in Credit Card Transactions

Estudo prático de **Machine Learning aplicado à detecção de fraudes em transações financeiras**, explorando desde análise exploratória dos dados até técnicas avançadas de modelagem, balanceamento de classes e interpretabilidade.

---

## 📖 Visão Geral

Fraudes em cartões de crédito representam um dos maiores desafios da indústria financeira. O principal obstáculo está na identificação de eventos raros em meio a milhões de transações legítimas, criando um cenário de forte **desbalanceamento de classes**.

Neste projeto, foi desenvolvido um pipeline completo para detecção de fraudes utilizando técnicas supervisionadas de Machine Learning, com foco em:

* Análise exploratória dos dados (EDA)
* Pré-processamento e engenharia de atributos
* Tratamento de classes desbalanceadas
* Avaliação com métricas apropriadas
* Comparação entre diferentes modelos
* Interpretabilidade dos resultados

O estudo utiliza um dataset público disponibilizado pelo TensorFlow/Google contendo transações reais anonimizadas por meio de PCA.

**Dataset:**

https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv

---

## 🎯 Objetivos

Ao longo do projeto são abordados os principais desafios encontrados em problemas reais de detecção de fraude:

* Compreender a distribuição e características dos dados
* Investigar os impactos do desbalanceamento de classes
* Construir modelos preditivos para identificação de fraudes
* Avaliar modelos utilizando métricas adequadas para eventos raros
* Comparar estratégias de balanceamento de dados
* Interpretar decisões dos modelos através da análise de importância das variáveis
* Otimizar hiperparâmetros para maximizar desempenho

---

## 📊 Dataset

O conjunto de dados contém transações realizadas por cartões de crédito, onde:

| Variável   | Descrição                                             |
| ---------- | ----------------------------------------------------- |
| `Time`     | Tempo decorrido desde a primeira transação registrada |
| `V1`–`V28` | Componentes principais obtidos por PCA                |
| `Amount`   | Valor da transação                                    |
| `Class`    | Variável alvo (`0` = legítima, `1` = fraude)          |

### Características do problema

* Dados altamente desbalanceados
* Fraudes representam menos de 1% das observações
* Variáveis originais anonimizadas por PCA
* Cenário típico de classificação para eventos raros

---

## 🧠 Etapas do Projeto

### 1. Exploração e Pré-processamento

Nesta etapa são realizadas:

* Análise exploratória dos dados (EDA)
* Investigação da distribuição das classes
* Transformação logarítmica da variável `Amount`
* Padronização dos atributos com `StandardScaler`
* Separação estratificada em treino e teste

### 2. Avaliação e Balanceamento

Implementação e avaliação de um modelo base utilizando:

* Regressão Logística
* Matriz de confusão
* Precision, Recall e F1-Score
* Curvas ROC e Precision-Recall

Além disso, são exploradas estratégias para lidar com o desbalanceamento:

* Undersampling
* Oversampling com SMOTE

### 3. Modelos Avançados e Interpretabilidade

Comparação de abordagens mais robustas:

#### Random Forest

* Controle de profundidade
* Balanceamento via `class_weight`
* Avaliação comparativa

#### Pipeline de Machine Learning

* `StandardScaler`
* `LogisticRegression`
* Fluxo reproduzível de treinamento

#### Ajuste de Threshold

* Otimização do trade-off entre Precision e Recall
* Priorização da identificação de fraudes

#### XGBoost

* Uso de `scale_pos_weight`
* Ajuste para classes desbalanceadas
* Importância das variáveis
* Otimização com `GridSearchCV`

---

## 🗂️ Estrutura do Projeto

```text
anomaly-detection-credit-card-transactions/
│
├── notebook/
│   └── anomaly_detection.ipynb
│
├── docs/
│   ├── 1_introducao.docx
│   ├── 2_avaliacao_balanceamento.docx
│   └── 3_modelos_avancados.docx
│
└── README.md
```

---

## 🚀 Executando o Projeto

### Google Colab

O notebook pode ser executado diretamente no navegador:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1VGi01InlAyXnrS0ziuN0x2G6DKGEbXUf#scrollTo=EpGB_-rX1Ke0)

### Execução Local

Clone o repositório:

```bash
git clone https://github.com/seu-usuario/anomaly-detection-credit-card-transactions.git

cd anomaly-detection-credit-card-transactions
```

Instale as dependências:

```bash
pip install pandas numpy matplotlib scikit-learn imbalanced-learn xgboost
```

Execute o notebook:

```bash
jupyter notebook
```

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia       | Aplicação                   |
| ---------------- | --------------------------- |
| Pandas           | Manipulação de dados        |
| NumPy            | Operações numéricas         |
| Matplotlib       | Visualização de dados       |
| Scikit-Learn     | Modelagem e avaliação       |
| Imbalanced-Learn | Técnicas de balanceamento   |
| XGBoost          | Gradient Boosting           |
| Jupyter Notebook | Ambiente de desenvolvimento |

---

## 📈 Métricas de Avaliação

Como a acurácia pode ser enganosa em problemas altamente desbalanceados, foram utilizadas métricas mais adequadas:

* **Precision** → proporção de fraudes previstas corretamente
* **Recall** → capacidade de encontrar fraudes reais
* **F1-Score** → equilíbrio entre Precision e Recall
* **ROC-AUC** → capacidade geral de separação entre classes
* **Precision-Recall AUC** → métrica especialmente relevante para eventos raros

---

## 🔎 Principais Aprendizados

Este projeto demonstra que:

* Alta acurácia não implica necessariamente um bom detector de fraudes.
* Técnicas de balanceamento podem impactar significativamente o Recall.
* O ajuste do threshold de decisão é tão importante quanto a escolha do modelo.
* Modelos baseados em árvores, como Random Forest e XGBoost, tendem a capturar padrões complexos com maior eficiência.
* Interpretabilidade continua sendo um fator essencial em aplicações financeiras.

---

## 📚 Referências

* TensorFlow Credit Card Fraud Dataset
* Scikit-Learn Documentation
* Imbalanced-Learn Documentation
* XGBoost Documentation

---

## 📄 Licença

Este projeto foi desenvolvido para fins educacionais e de estudo em Machine Learning aplicado à detecção de fraudes financeiras.
