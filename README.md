# Análise Exploratória — Acidentes de Trânsito em Porto Alegre

## 1. Introdução

Este projeto apresenta uma análise exploratória dos acidentes de trânsito registrados na cidade de Porto Alegre. O objetivo é identificar padrões temporais, espaciais e relacionados à gravidade das ocorrências, utilizando técnicas de manipulação e visualização de dados em Python.

---

## 2. Objetivo

Investigar a distribuição dos acidentes de trânsito sob três perspectivas principais:

- Distribuição temporal (horário das ocorrências);
- Distribuição geográfica (regiões da cidade);
- Gravidade dos acidentes, com ênfase na comparação entre ocorrências com e sem envolvimento de motocicletas.

---

## 3. Base de Dados

O conjunto de dados contém informações estruturadas sobre:

- Data e hora do acidente;
- Região da ocorrência;
- Quantidade de feridos;
- Quantidade de feridos graves;
- Tipos de veículos envolvidos.

---

## 4. Metodologia

A análise foi conduzida em etapas:

1. Inspeção e tratamento de dados (remoção de valores nulos e criação de variáveis derivadas);
2. Transformação da variável de hora para formato numérico;
3. Agrupamentos e cálculos de médias para análise comparativa;
4. Construção de visualizações gráficas para interpretação dos padrões identificados.

---

## 5. Principais Resultados

- Observou-se maior concentração de acidentes no final da tarde, período associado ao horário de pico.
- A região Leste apresentou o maior número de registros.
- Acidentes envolvendo motocicletas apresentaram maior gravidade média quando comparados aos demais.

---

## 6. Tecnologias Utilizadas

- Python
- Pandas
- NumPy
- Matplotlib

---

## 7. Estrutura do Projeto

projeto-analise-acidentes/
│
├── data/
│ └── cat_acidentes.csv
│
├── notebooks/
│ └── analise_acidentes.ipynb
│
├── README.md
└── requirements.txt



---

## 8. Execução

1. Clonar o repositório:
   ```bash
   git clone SEU_LINK_AQUI   

2. Instalar as dependências:

   pip install -r requirements.txt

3. Executar o notebook analise_acidentes.ipynb.