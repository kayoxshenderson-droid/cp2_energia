# Avaliação — APIs, Energias Renováveis e Aprendizado de Máquina

Repositório dedicado à avaliação prática envolvendo consumo de APIs, processamento de dados de energias renováveis e modelagem preditiva utilizando Aprendizado de Máquina (Machine Learning)[cite: 1].

---

## 📋 Sobre o Projeto

Este projeto implementa duas tarefas principais de ciência de dados[cite: 1]:
1. **Classificação da Fonte Renovável:** Utilizando dados abertos da ANEEL para prever o tipo de fonte de energia com base em características técnicas e geográficas[cite: 1].
2. **Regressão da Radiação Solar:** Utilizando dados históricos meteorológicos da API Open-Meteo para prever os níveis de radiação solar[cite: 1].

O fluxo completo abrange desde a leitura e validação dos dados até o treinamento, tunagem e comparação de **seis modelos diferentes (três classificadores e três regressores)**[cite: 1].

---

## 🛠️ Tecnologias e Bibliotecas Utilizadas

O projeto foi desenvolvido em Python[cite: 1] utilizando as seguintes bibliotecas do ecossistema de dados:
* **Manipulação e Análise:** `pandas`, `numpy`[cite: 1]
* **Visualização:** `matplotlib`, `seaborn`[cite: 1]
* **Aprendizado de Máquina:** `scikit-learn`[cite: 1]
  * Pré-processamento e Pipelines (`Pipeline`, `SimpleImputer`, `StandardScaler`)[cite: 1]
  * Modelos de Classificação (`LogisticRegression`, `KNeighborsClassifier`, `RandomForestClassifier`)[cite: 1]
  * Modelos de Regressão (`LinearRegression`, `RandomForestRegressor`, `GradientBoostingRegressor`)[cite: 1]
  * Métricas de Avaliação (`accuracy_score`, `precision_score`, `recall_score`, `f1_score`, `confusion_matrix`, `mean_absolute_error`, `mean_squared_error`, `r2_score`)[cite: 1]

---

## 🚀 Estrutura do Notebook & Metodologia

O desenvolvimento seguiu as etapas estruturadas no notebook principal (`avaliacao_apis_ml.ipynb`)[cite: 1]:

### 1. Leitura e Análise Exploratória dos Dados
* **Classificação (ANEEL):** Carregamento de `aneel_classificacao_orange.csv`[cite: 1]. Contém atributos como potência instalada (`potencia_kw`), coordenadas geográficas (`latitude`, `longitude`) e a classe alvo (`fonte`: Solar, Eólica, Hidráulica)[cite: 1].
* **Regressão (Open-Meteo):** Carregamento de `meteo_regressao_orange.csv`[cite: 1]. Contém variáveis meteorológicas como temperatura, umidade, nebulosidade, velocidade do vento e hora, com o objetivo de prever a `radiacao_w_m2`[cite: 1].

### 2. Tarefa 1 — Classificação da Fonte Renovável
* **Divisão dos Dados:** Amostragem estratificada (80% treino, 20% teste)[cite: 1].
* **Modelos Treinados:**
  1. *Regressão Logística*[cite: 1]
  2. *K-Nearest Neighbors (KNN)*[cite: 1]
  3. *Random Forest*[cite: 1]
* **Abordagem de Avaliação:** Uso de pipelines para evitar vazamento de dados (*data leakage*) e métricas multiclasse baseadas em **média macro** (*Macro Precision, Macro Recall e Macro F1*) para garantir peso igualitário entre as classes[cite: 1].

### 3. Tarefa 2 — Regressão da Radiação Solar
* **Modelos Treinados:**
  1. *Regressão Linear*[cite: 1]
  2. *Random Forest Regressor*[cite: 1]
  3. *Gradient Boosting Regressor*[cite: 1]
* **Métricas de Avaliação:** Erro Absoluto Médio (MAE), Erro Quadrático Médio (MSE) e Coeficiente de Determinação ($R^2$)[cite: 1].

---

## 📊 Resultados e Visualizações

O projeto gera automaticamente gráficos comparativos de desempenho para facilitar a análise dos algoritmos:
* **Gráficos de Barras:** Comparação lado a lado das métricas de desempenho para classificação e regressão[cite: 1].
* **Matrizes de Confusão:** Visualização detalhada dos erros e acertos de cada classificador por categoria de energia[cite: 1].

---

## ⚙️ Como Executar o Projeto

Você pode executar este projeto diretamente no seu navegador utilizando o Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kayoxshenderson-droid/cp2_energia/blob/main/avaliacao_apis_ml.ipynb)[cite: 1]

Ou clonar o repositório localmente e rodar os arquivos:
```bash
git clone [https://github.com/kayoxshenderson-droid/cp2_energia.git](https://github.com/kayoxshenderson-droid/cp2_energia.git)
cd cp2_energia
