# Projeto: Transfer Learning em Python (Cats vs Dogs) 🐱🐶

Bem-vindo ao repositório do projeto prático de **Deep Learning** da **Digital Innovation One (DIO)**. Este projeto tem como objetivo demonstrar a aplicação técnica de **Transfer Learning** utilizando a linguagem Python no ambiente Google Colab.

## 🧠 Sobre o Projeto e Transfer Learning

O conceito de **Transfer Learning** (Aprendizado por Transferência) consiste em utilizar o conhecimento previamente adquirido por um modelo treinado em um grande conjunto de dados (como a ImageNet) e aplicá-lo a um novo problema semelhante, porém com um conjunto de dados menor ou específico. Isso economiza drasticamente o tempo de treinamento (poder computacional) e melhora a acurácia do modelo em tarefas restritas.

Neste projeto, em vez de criarmos uma Rede Neural Convolucional (CNN) do zero, importamos a arquitetura **MobileNetV2** desenvolvida pelo Google, "congelamos" suas camadas de aprendizado de padrões genéricos (formas, contornos, texturas) e substituímos apenas o "cabeçalho" (a última camada de classificação) para que o modelo aprenda a discernir especificamente entre duas classes: **Gatos** e **Cachorros**.

## 🛠️ Tecnologias e Bibliotecas Utilizadas
* **Linguagem:** Python 3
* **Ambiente de Desenvolvimento:** Google Colab / Jupyter Notebook
* **Framework Principal:** TensorFlow / Keras
* **Manipulação de Dados:** TensorFlow Datasets (tfds), NumPy
* **Visualização:** Matplotlib

## 📂 Estrutura do Repositório

* `transfer_learning_cats_dogs.ipynb`: O Jupyter Notebook principal contendo o código passo-a-passo. Pode ser executado em qualquer ambiente Jupyter ou importado diretamente no Google Colab.
* `/images`: Diretório destinado ao armazenamento de capturas de tela dos resultados de treinamento e gráficos de acurácia. (Opcional - Adicione as imagens após executar o notebook).

## 🚀 Como Executar o Projeto

1. Faça o download do arquivo `transfer_learning_cats_dogs.ipynb` ou clone este repositório:
   ```bash
   git clone https://github.com/SEU_USUARIO/dio-transfer-learning.git
   ```
2. Acesse o [Google Colab](https://colab.research.google.com/).
3. Vá em **File > Upload notebook** e selecione o arquivo baixado.
4. Certifique-se de ativar a Aceleração de Hardware: Vá em **Runtime > Change runtime type** e selecione **GPU** para acelerar o treinamento.
5. Execute as células sequencialmente utilizando `Shift + Enter`. O próprio código fará o download do dataset usando a biblioteca `tensorflow_datasets`.

## 📈 Etapas da Solução

1. **Importação e Carga:** Uso da API `tfds` para carregar o dataset nativo.
2. **Pré-Processamento:** Padronização das imagens para `160x160` pixels e normalização dos tensores de cor para valores entre `[-1, 1]`, o que é exigido pela MobileNetV2.
3. **Carregamento da MobileNetV2:** Importação do modelo sem a camada densa superior (`include_top=False`) e com os pesos da `imagenet`.
4. **Congelamento da Base (Freeze):** As camadas da MobileNetV2 foram bloqueadas para não terem seus pesos atualizados (`trainable=False`).
5. **Classificador Customizado:** Adição de uma camada `GlobalAveragePooling2D`, um `Dropout` para regularização, e uma camada `Dense` final com ativação `sigmoid` para a saída binária (Gato vs Cachorro).
6. **Compilação e Treinamento:** Uso da função de perda `BinaryCrossentropy` e do otimizador `RMSprop`.
7. **Visualização:** Geração de gráficos de Acurácia e Loss usando Matplotlib.

## 📜 Certificação e Aprendizados

Este repositório foi criado para documentar o meu progresso e atestar os conhecimentos adquiridos na trilha de Machine Learning da DIO. O exercício prova na prática que é possível construir classificadores de imagens altamente precisos com poucas linhas de código, reaproveitando modelos em estado da arte.

---
*Desenvolvido por Bruno Moura Mathias para entrega de desafio prático.*
