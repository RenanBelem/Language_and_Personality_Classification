# Projeto de Reconhecimento de Padrões: Classificação de Idiomas e Personalidade
> Trabalho realizado para a disciplina: Arquitetura de Dados, no curso de Inteligência Artifical Aplicada da UFPR

Este repositório contém dois estudos de caso desenvolvidos em Python que exploram o ciclo de vida do **Reconhecimento de Padrões (RP)**. O foco central é a **Engenharia de Atributos**, demonstrando como a extração e o tratamento de características influenciam diretamente a acurácia de modelos baseados em **Support Vector Machines (SVM)**.

---

## 🔍 Visão Geral

O projeto é dividido em dois notebooks principais:

1. **T1 (Identificador de Idioma):** Focado na criação de atributos manuais a partir de textos em Português, Inglês e Espanhol.


2. **T2 (Classificação de Personalidade):** Focado no tratamento estatístico, enriquecimento de dados ausentes e otimização de hiperparâmetros de um dataset do Kaggle.

---

## 🌎 Trabalho 1: Identificador de Idiomas

### Objetivo

Identificar automaticamente o idioma de uma frase de entrada (`português`, `inglês` ou `espanhol`) através de padrões linguísticos.

### Atributos Criados (Feature Engineering)

Para atingir o objetivo de acurácia superior a 70%, foram implementadas as seguintes funções:

* **Tamanho Médio de Palavras:** Calcula a média de caracteres por palavra na frase.

* **Frequência de Caracteres Especiais:** Busca marcas linguísticas únicas como `ç`, `ñ`, `á`, `é`.

* **Análise de Bigramas:** Mede a ocorrência de pares de letras comuns (ex: `th` em inglês, `lh` em português, `qu` em espanhol).

* **Proporção de Vogais:** Analisa a densidade vocálica, auxiliando na distinção do inglês frente às línguas latinas.

* **Palavras Funcionais:** Conta pronomes e verbos de ligação característicos de cada língua.

* **Sinalização Específica:** Identifica a presença de pontuação exclusiva, como o `¿` no espanhol.


### Desempenho

* **Bigramas + Caracteres Especiais:** Alcançou **92,75%** de acurácia nos dados de treinamento.

* **Métricas Confiáveis (Teste):** A acurácia em dados não vistos variou entre **52%** e **78%** conforme a combinação de atributos utilizada.

---

## 🧠 Trabalho 2: Preditor de Personalidade

### Objetivo

Predizer se um indivíduo é `introvertido` ou `extrovertido` com base em comportamento social (tempo sozinho, círculo de amigos, frequência de postagens, etc.).

### Metodologia de Pré-processamento

O projeto explorou diversas técnicas de limpeza e enriquecimento:

1. **Limpeza (Selection):** Remoção inicial de valores nulos (`dropna`) e codificação de variáveis categóricas (`data_encode`).

2. **Enriquecimento (Imputation):** Uso de interpolação (`linear`, `nearest`, `index`) e substituição por medidas centrais (`média`, `mediana`, `moda`) para tratar dados ausentes.

3. **Construção de Atributos:** Aplicação da **Distância de Hellinger** entre colunas para definir a probabilidade estatística de pertencer a uma classe.

4. **Correção de Prevalência:** Utilização do algoritmo **SMOTE** para balancear as classes de treinamento.


### Resultados (SVM)

* **Acurácia Base:** 92% (177 introvertidos e 167 extrovertidos classificados corretamente).

* **Otimização:** Através do `GridSearchCV`, os melhores parâmetros identificados foram `{'C': 0.1, 'gamma': 'scale', 'kernel': 'rbf'}`.

* **Acurácia Final:** Alcançou **93%** com o uso de estratificação (`stratify=y`) e predição de valores ausentes.

---

## 🛠 Tecnologias Utilizadas

* **Python 3** como linguagem base.

* **Pandas:** Para manipulação de DataFrames.

* **Scikit-Learn:** Implementação do modelo `SVC`, `GridSearchCV`, e métricas de avaliação (`confusion_matrix`, `classification_report`).

* **Imbalanced-learn (SMOTE):** Para balanceamento de dados.

* **Matplotlib/Seaborn:** Para visualização de padrões (implícito na análise de matrizes).

---

## 💡 Conclusões

O projeto demonstra que o enriquecimento de dados e a normalização são fundamentais, mas sua aplicação deve ser planejada. Em bases com acurácia inicial já elevada, técnicas combinadas de forma não planejada podem gerar impactos negativos na performance. A escolha do atributo certo é o que define a eficácia do Reconhecimento de Padrões.

---
