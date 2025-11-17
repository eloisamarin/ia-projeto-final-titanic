# 🚢 Análise Preditiva de Sobrevivência no Titanic

**Projeto Final da disciplina de Inteligência Artificial (Graduação em Engenharia de Software)**

Este repositório contém o projeto final desenvolvido para a disciplina de Inteligência Artificial. O projeto consiste na aplicação e avaliação de três modelos de classificação supervisionada (XGBoost, SVM e Random Forest) para prever a sobrevivência de passageiros no desastre do Titanic.

## 🎯 Objetivo

O objetivo principal deste projeto é construir um fluxo completo de Machine Learning, desde o pré-processamento dos dados até a avaliação e comparação de modelos, utilizando o dataset Titanic.

Os modelos foram comparados com base nas seguintes métricas e aspectos:
* **Métrica Principal:** ROC-AUC
* **Métricas Secundárias:** Acurácia, F1-Score e Matriz de Confusão.
* **Análise de Overfitting:** Comparação do desempenho nos dados de treino e teste.

## 📊 Dataset

Foi utilizado o conjunto de dados clássico "Titanic", carregado diretamente através da biblioteca `seaborn`.

* **Variável Alvo (Target):** `Survived` (0 = Não sobreviveu, 1 = Sobreviveu)
* **Variáveis Explicativas (Features):** `Pclass`, `Sex`, `Age`, `Fare`, `SibSp`, `Parch`, `Embarked`.

## 🛠️ Metodologia

O projeto foi estruturado em um pipeline robusto para garantir a consistência e evitar vazamento de dados (data leakage).

### 1. Pré-processamento
O tratamento dos dados foi encapsulado usando `ColumnTransformer` e `Pipeline` do Scikit-learn:
* **Variáveis Numéricas (`age`, `fare`, `sibsp`, `parch`):**
    * Valores ausentes tratados com `SimpleImputer` (estratégia: `mean`).
    * Normalização aplicada com `StandardScaler`.
* **Variáveis Categóricas (`pclass`, `sex`, `embarked`):**
    * Valores ausentes tratados com `SimpleImputer` (estratégia: `most_frequent`).
    * Codificação aplicada com `OneHotEncoder`.

### 2. Modelagem e Otimização
Três modelos de classificação foram treinados e otimizados:
* Support Vector Machine (SVM com kernel RBF)
* Random Forest
* XGBoost

Para encontrar os melhores hiperparâmetros para cada modelo, foi utilizado o `RandomizedSearchCV` com validação cruzada estratificada (`StratifiedKFold` com 5 splits), otimizando pela métrica **ROC-AUC**.

### 3. Avaliação
Os modelos finais (com os melhores hiperparâmetros) foram avaliados no conjunto de teste (20% dos dados) e comparados graficamente através de:
* Curvas ROC
* Curvas Precision-Recall
* Matrizes de Confusão

## 📈 Resultados e Conclusões

Após o treinamento e avaliação, os modelos apresentaram os seguintes resultados no conjunto de teste:

| Modelo | Acurácia | F1-score | ROC-AUC | Precisão | Recall |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **SVM** | 0.7877 | 0.7077 | **0.8529** | 0.7541 | 0.6667 |
| **Random Forest** | 0.8045 | 0.7200 | 0.8402 | 0.8036 | 0.6522 |
| **XGBoost** | 0.7877 | 0.6984 | 0.8048 | 0.7719 | 0.6377 |

### Análise de Overfitting (Treino vs. Teste)

| Modelo | ROC-AUC (Treino) | ROC-AUC (Teste) | Diferença (Overfitting) |
| :--- | :---: | :---: | :---: |
| **SVM** | 0.8692 | 0.8529 | **0.0162** |
| **Random Forest** | 0.9640 | 0.8402 | 0.1238 |
| **XGBoost** | 0.9685 | 0.8048 | 0.1636 |

### Conclusão
O **SVM (Support Vector Machine)** foi o modelo que apresentou o melhor desempenho geral. Embora o Random Forest tenha tido uma acurácia ligeiramente maior, o SVM obteve o maior **ROC-AUC (0.853)** e, crucialmente, foi o modelo mais estável, apresentando a menor diferença entre as métricas de treino e teste (virtualmente sem overfitting).

Os modelos Random Forest e XGBoost, embora potentes, demonstraram uma clara tendência ao superajuste neste cenário.

## 💻 Tecnologias Utilizadas
* Python 3
* Scikit-learn
* Pandas
* NumPy
* XGBoost
* Matplotlib & Seaborn
* Google Colab

## Como Executar o Projeto no Google Colab

1.  Acesse o [Google Colab](https://colab.research.google.com/).
2.  No menu, clique em **Arquivo (File)** > **Abrir notebook (Open notebook)**.
3.  Na janela que aparecer, clique na aba **GitHub**.
4.  Cole a URL do seu repositório no campo de busca e pressione Enter.
5.  Clique no arquivo `Atividade_de_Inteligência_Artificial.ipynb` para abri-lo e começar a executar.

## 👩‍💻 Autora

**Eloisa Marin da Silva Pessoa**
