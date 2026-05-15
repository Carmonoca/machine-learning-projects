# Machine Learning Projects — Graduação FIAP

Este repositório reúne todos os projetos práticos desenvolvidos ao longo da **Graduação em Computação em Nuvem com foco em IA e Ciência de Dados** na FIAP.

Cada diretório corresponde a um checkpoint da disciplina de Inteligência Artificial, com implementações em Python usando Jupyter Notebooks.

---

## Projetos

### `cp04-clustering-kmeans-dbscan`
**Tema:** Clusterização Não Supervisionada

Aplicação e comparação de algoritmos de clustering em dados sintéticos gerados com `make_blobs`. Inclui:
- Método do Cotovelo e Método da Silhueta para definição do número ideal de clusters
- K-Means com comparação entre diferentes valores de `k`
- DBSCAN com ajuste de parâmetros (`eps`, `min_samples`)
- Avaliação com **Silhouette Score**

**Bibliotecas:** scikit-learn, pandas, NumPy, Matplotlib, Seaborn

---

### `cp04-pt2-dimensionality-reduction`
**Tema:** Redução de Dimensionalidade + Clusterização em Dataset Real

Análise sobre o **Forest Cover Type Dataset** (581.012 registros, 55 variáveis). Inclui:
- Comparação entre **PCA**, **t-SNE** e **UMAP** para redução a 2 componentes
- Análise visual e comparação de tempo de execução entre os métodos
- K-Means com e sem redução por PCA (≥90% de variância explicada)
- Métricas: **Silhouette Score**, **Adjusted Rand Index**, **Homogeneity Score**

**Bibliotecas:** scikit-learn, umap-learn, pandas, NumPy, Matplotlib, Seaborn

> **Dataset:** Forest Cover Type — disponível no [Kaggle](https://www.kaggle.com/datasets/uciml/forest-cover-type-dataset).
> Não incluído no repositório por conta do tamanho (72MB). Baixar e salvar como `covtype.csv` dentro deste diretório antes de executar.

---

### `nlp-fundamentals`
**Tema:** Fundamentos de Processamento de Linguagem Natural (NLP)

Introdução prática a NLP em Python com NLTK. Inclui:
- Tokenização de texto em português e inglês
- Contagem de frequência de palavras com `Counter`
- Stemming e Lematização
- POS Tagging (etiquetagem morfossintática)
- Reconhecimento de Entidades Nomeadas (NER)
- Análise de concordância com corpus `mac_morpho` (português)

**Bibliotecas:** NLTK, pandas

---

### `cp06-nlp-chatbot-llm`
**Tema:** Chatbot com Detecção de Intenções e Integração com LLM

Desenvolvimento de um chatbot em Python com NLP para detecção de intenções do usuário, integrado à API **DeepSeek** via OpenRouter. Inclui:
- Detecção da intenção "ingredientes" a partir de linguagem natural
- Validação de entrada e seleção de itens de uma lista de pratos
- Requisição à API DeepSeek para retorno de receitas
- Tratamento de erros e boas práticas de segurança (API key via variável de ambiente)

**Bibliotecas:** requests, json, os

> Para executar: defina a variável de ambiente `DEEPSEEK_API_KEY` com sua chave antes de rodar.

---

## Tecnologias e Habilidades

| Categoria | Tecnologias |
|---|---|
| Linguagem | Python |
| ML / IA | scikit-learn, UMAP, NLTK |
| Análise de Dados | pandas, NumPy |
| Visualização | Matplotlib, Seaborn |
| NLP | Tokenização, Lematização, NER, POS Tagging, Detecção de Intenções |
| LLMs / APIs | DeepSeek API (OpenRouter) |
| Ambiente | Jupyter Notebook |

---

## Autora

**Fernanda Carmona de Carvalho**
Graduação em Computação em Nuvem — FIAP (2024–2025)
Pós-Graduação em Data Science & AI — FIAP (2026–)
