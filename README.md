# 🛠️ Pipeline Preditivo para a Indústria 4.0: Previsão de Falhas Mecânicas
# IA foi utilizada para a composição desse arquivo README.md

## 📺 Vídeo Explicativo do Projeto

Google Drive: https://drive.google.com/drive/folders/11aLDcwU3vaxfzBguo7NZGhNJLlaL4GGH?usp=sharing

---
## Resumo


Este repositório contém a solução completa para o desenvolvimento de um **Pipeline Preditivo** focado em manutenção preditiva dentro de um parque fabril monitorado por sensores. O objetivo principal do projeto é prever quebras mecânicas em equipamentos antes que elas ocorram, evitando paradas inesperadas na linha de produção.

A variável alvo do projeto é binária:
* **Falha = 1:** Quando há uma avaria detectada no maquinário.
* **Falha = 0:** Funcionamento normal do equipamento.

---

## 📋 Escopo do Projeto e Fases do Pipeline

O desenvolvimento foi estruturado em um ciclo de 7 fases sequenciais de Ciência de Dados:

1. **Fase 1 - EDA (Análise Exploratória de Dados):** Investigação estatística e visual dos dados dos sensores, distribuições de frequência (Histogramas), volumetria da variável alvo e análise de correlação linear através de matriz térmica (Heatmap).
2. **Fase 2 - Data Prep (Preparação dos Dados):** Identificação e tratamento de registros nulos e inconsistências apontadas pelas anotações da equipe de Engenharia.
3. **Fase 3 - Feature Engineering (Engenharia de Recursos):** Transformação categórica das variáveis de texto (mapeamento robusto da coluna `tipo` onde as classes de qualidade de máquina foram convertidas em rótulos numéricos: `L: 0`, `M: 1`, `H: 2`) com tratamento defensivo contra dados nulos futuros.
4. **Fase 4 - Divisão e Balanceamento dos Dados:** Segregação das bases de treino e teste. Aplicação do algoritmo **SMOTENC** para balanceamento oversampling das classes, mitigando o forte desbalanceamento histórico (muito mais registros de funcionamento normal do que de falhas).
5. **Fase 5 - StandardScaler (Normalização):** Escalonamento das features contínuas para garantir que variáveis com magnitudes numéricas muito distantes (ex: rotação RPM vs. temperatura) não enviesassem algoritmos baseados em cálculo de distâncias.
6. **Fase 6 - Ajuste de Parâmetros e Combate ao Overfitting:** Sintonia fina de hiperparâmetros nos algoritmos para garantir a generalização dos modelos em dados nunca vistos.
7. **Fase 7 - Avaliação da Acurácia e Veredito Final:** Comparação objetiva de performance e definição do modelo de produção.

---

## 🎯 O Problema que o Software Resolve

Em parques fabris modernos, as paradas não planejadas na linha de produção causadas por falhas mecânicas repentinas geram prejuízos milionários e atrasos nas entregas. O **PredictiveFactory IO** resolve esse problema ao atuar como um sistema de alerta precoce. 

Utilizando dados históricos de sensores industriais, o software é capaz de prever se uma máquina vai quebrar (Falha = 1) ou se ela está operando normalmente (Falha = 0), permitindo que a equipe de engenharia agende a manutenção **antes** que a linha de produção pare.

---

## 📋 Arquitetura do Pipeline e Tecnologias

O software foi construído utilizando a linguagem **Python 3.13.1** e o framework **Scikit-Learn (v1.9.0)**. O fluxo dos dados segue a arquitetura de pipeline abaixo:

```text
 [Dados Brutos] -> [Fase 2: Tratamento de Nulos] -> [Fase 3: Mapeamento da Coluna Tipo]
                                                                  |
 [Métricas e Veredito] <- [Fase 6: Ajuste de Overfitting] <- [Fase 4 e 5: SMOTENC e Escalonamento]

---

## 🛠️ Tecnologias e Versões Utilizadas

O ecossistema do projeto foi construído utilizando as versões mais robustas das ferramentas líderes em Data Science. As dependências exatas estão registradas no arquivo `requirements.txt`:

* **Python (v3.13.1):** Linguagem base do projeto.
* **Pandas (v2.2.3):** Manipulação, tratamento de nulos (`.fillna()`) e transformação de matrizes.
* **Matplotlib (v3.10.0):** Geração dos componentes gráficos, histogramas e mapas de calor.
* **Scikit-Learn (v1.9.0):** Divisão de matrizes (`train_test_split`), pré-processamento (`StandardScaler`), modelagem classificatória (`KNeighborsClassifier` e `DecisionTreeClassifier`) e métricas de validação.
* **Imbalanced-Learn (v0.14.2):** Aplicação do SMOTENC na fase de sobreamostragem.

---

## 🚀 Como Executar o Projeto Localmente

Para clonar e testar o pipeline preditivo na sua máquina, execute os passos abaixo no seu terminal:

### 1. Clonar o Repositório
```bash
git clone [https://github.com/nperesjr/prevendo_falhas_mec.git](https://github.com/nperesjr/prevendo_falhas_mec.git)
cd desafio1-sctec

### 2. Instale as dependências travadas:
No terminal
pip install -r requirements.txt

### 3. Certifique-se de que a estrutura está organizada:
O arquivo manutencao_preditiva.csv deve estar obrigatoriamente dentro da pasta data/. A estrutura deve ser essa:

📁 desafio1-sctec
 ├── 📁 data
 │    └── manutencao_preditiva.csv
 ├── 📁 notebooks
 │    └── desafio.ipynb
 └── requirements.txt

### 4. Execute o arquivo principal: Abra a pasta notebooks/ e execute o arquivo desafio.ipynb
Lembre-se: houve uma divisão de célular que, a depender de configuração pessoal, pode impactar a execução integral da aplicação.

## 🚀 Próximos Passos & Melhorias Futuras

Para uma evolução da versão v1.0 deste software, estão mapeadas as seguintes implementações:

1. Construção de uma API com FastAPI: Transformar o modelo treinado em um serviço web que possa receber os dados dos sensores via requisições HTTP em tempo real. Objetivo: Tornar esse um aplicativo de análises em tempo real, se desejado.

2. Implementação de Modelos Ensembles (XGBoost / Random Forest): Testar algoritmos mais complexos baseados em árvores para buscar superar os 93,7% de acurácia atuais. Objetivo: Melhoria técnica.

3. Criação de um Dashboard Visual (Streamlit): Desenvolver uma interface gráfica para que os gerentes da fábrica consigam ver painéis com gráficos de probabilidade de quebra de cada máquina sem precisar abrir códigos. Objetivo: Conciliar com as análises mais rápidas em um dashboard de fácil interpretação intersetorial. 