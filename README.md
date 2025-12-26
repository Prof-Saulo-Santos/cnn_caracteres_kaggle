# MBA: Machine Learning in Production - ITI UFSCar

## Reconhecimento de Caracteres Manuscritos (A-Z Handwritten Alphabets - Kaggle)

Este projeto aplica técnicas de Deep Learning, especificamente Redes Neurais Convolucionais (CNNs), para o reconhecimento e classificação de caracteres alfabéticos manuscritos (de A a Z).

## 🎯 Objetivo
O objetivo principal é construir um modelo capaz de identificar corretamente qual a letra do alfabeto está representada em uma imagem de 28x28 pixels. A solução utiliza uma rede neural convolucional para extrair características das imagens e realizar a classificação em uma das 26 classes possíveis.

## 📊 Dataset
O conjunto de dados utilizado é o **[A-Z Handwritten Alphabets in CSV format](https://www.kaggle.com/datasets/sachinpatel21/az-handwritten-alphabets-in-csv-format)**.
- Contém imagens de caracteres manuscritos convertidas para formato CSV.
- Cada linha do CSV representa uma imagem de 28x28 pixels em escala de cinza (grayscale).
- As imagens estão mapeadas para 26 classes (letras do alfabeto inglês).

## 🛠️ Tecnologias e Bibliotecas
- **Linguagem:** Python
- **Manipulação de Dados:** `pandas`, `numpy`
- **Deep Learning & Modelagem:**
  - `tensorflow` / `keras` (Construção da CNN, Layers, Models)
  - `sklearn` (Divisão de treino/teste, métricas de avaliação)
- **Visualização:** `matplotlib`, `seaborn`

## 🚀 Metodologia

O projeto segue um pipeline clássico de visão computacional com Deep Learning:

### 1. Pré-processamento
- **Carregamento:** Leitura dos dados a partir do arquivo CSV.
- **Separação:** Divisão entre pixels (features) e rótulos (labels).
- **Normalização:** Escalonamento dos valores de pixel para o intervalo [0, 1] (dividindo por 255.0).
- **Reshape:** Redimensionamento dos vetores planos para o formato de imagem (28, 28, 1) compatível com a CNN.

### 2. Arquitetura da Rede (CNN)
O modelo implementado é uma Rede Neural Convolucional sequencial composta por:
- Camadas de Convolução (**Conv2D**) para extração de características.
- Camadas de Pooling (**MaxPooling2D**) para redução de dimensionalidade.
- Camada de Achatamento (**Flatten**) para vetorização.
- Camadas Densas (**Dense**) para classificação, incluindo uma camada oculta com 128 neurônios.
- Regularização (**Dropout**) para evitar overfitting.
- Camada de Saída com 26 neurônios (uma para cada letra).

### 3. Treinamento
- **Otimizador:** Adam
- **Função de Perda:** `sparse_categorical_crossentropy`
- **Métrica:** Acurácia (`accuracy`)

## 📈 Tópicos Avaliados
Além da construção da CNN, o notebook aborda e compara (teoricamente ou em código) diversos métodos de aprendizado, indicando sua aplicabilidade:
- **CNN Clássica:** Foco principal (Classificação de Imagens).
- **Modelos de Regressão (avaliados conceitualmente):** Mínimos Quadrados, Lasso.
- **Modelos de Classificação Baseados em ML Tradicional:** KNN, Árvore de Decisão, Random Forest, XGBoost.

## 📊 Avaliação e Resultados
A avaliação do modelo é realizada utilizando:
- **Relatório de Classificação:** Precision, Recall e F1-Score para cada classe.
- **Matriz de Confusão:** Para visualizar erros e acertos entre as classes.
- **Gráficos de Desempenho:** Curvas de perda (loss) e acurácia durante o treinamento.
- **Interpretação:**
  - Alta acurácia (>95%) indica boa generalização.
  - Confusões comuns podem ocorrer entre letras com traços similares (ex: 'O' e 'D', 'I' e 'L').

---

**Saulo Santos**  
Professor universitário e desenvolvedor  
30+ anos de experiência em programação  
Especialista em Machine Learning
