# 🍷 UWine – Clube de Vinhos da UVV | Projeto Integrador

**Autora:** Ana Ester Prata Guimarães  
**Curso:** Ciência de Dados – Universidade Vila Velha (UVV)  
**Disciplina:** Projeto Integrador (TCC)

| Parte | Tema | Notebook | Colab | Vídeo |
|---|---|---|---|---|
| **1** | Estatística: tamanho ideal da amostra | `Ana_Ester_Prata_WORKFLOW_PARTE_1.ipynb` | [abrir](https://colab.research.google.com/drive/1NriVmCjVx_HvEXyTZutuZVdnXElt8887) | [assistir](https://www.youtube.com/watch?v=XZjWOWfP0v0) |
| **2** | Machine Learning com scikit-learn | `Ana_Ester_WORKFLOW_PARTE_2.ipynb` | [abrir](https://colab.research.google.com/drive/1cjWl32w-kDf5lEU0UxsIdn_GZ6UOvxFe) | [assistir]([COLE_AQUI_O_LINK_DO_YOUTUBE_PARTE_2](https://www.youtube.com/watch?v=FuhPk_3WclE)) |

---

## Sobre o projeto

O UWine é um clube de vinhos universitário fictício. Como consultora em Ciência de Dados, analisei uma base com **1.120.000 notas fiscais (~350 MB)**, que recebe cerca de **5.000 novas notas por dia**.

---

# Parte 1 — Estatística

**Pergunta principal:** *qual é o tamanho ideal da amostra para estimar o gasto dos clientes (TOTAL R$)?*

> **Resposta: 50.300 notas fiscais** (cerca de 4,5% da base), distribuídas entre os tipos de conta ESSENTIAL, VIP e PRIME pela alocação ótima de Neyman.

| Atividade | Descrição | Principais resultados |
|---|---|---|
| **A1.1** Tamanho ideal da amostra | Estabilização marginal do erro-padrão e erro-padrão estratificado com otimização de Neyman, validados por bootstrap | n ideal = 50.300; a média real da população ficou dentro do IC 95% do bootstrap |
| **A1.2** Outliers | Boxplot e regra 1,5 × IQR, dentro de cada tipo de conta | Outliers removidos por inflarem o desvio-padrão |
| **A1.3** Testes de hipóteses | Duas amostras independentes do tamanho ideal (SAMPLE 1 e SAMPLE 2) | Ver tabela abaixo |
| **A2** Estatística descritiva | Medidas de resumo, histogramas, Pareto e boxplots | O tipo da conta é a variável que mais diferencia o gasto |
| **A3** Pesquisa de satisfação | 25 opiniões discretizadas em notas de 1 a 5, com bootstrap, geral e por sexo | 80% satisfeitos e 5% insatisfeitos, sem diferença entre os sexos |

| Teste (SAMPLE 1 × SAMPLE 2) | BEST FIT | p-value | Conclusão |
|---|---|---|---|
| Normalidade | Anderson-Darling | — | Dados **não** normais |
| Independência | Spearman | 0,0579 | Independentes |
| Mesma distribuição | Kolmogorov-Smirnov | 0,9134 | Mesma distribuição |
| Médias amostrais | t de Student | 0,5445 | Médias iguais (R$ 1.232,83 × R$ 1.228,63) |

---

# Parte 2 — Machine Learning (scikit-learn)

Três conjuntos do **tamanho ideal da Parte 1** — **train**, **validation** e **test**, com **50.300 notas cada** e nenhuma nota repetida — foram usados para treinar, escolher e avaliar três modelos.

| Modelo | Alvo | Melhor modelo | Resultado no teste | Amostra nova da população |
|---|---|---|---|---|
| **Regressão** | TOTAL (R$) | Ridge (entre 6 regressores) | R² = 0,6944 · erro médio R$ 420,85 | R² = 0,7625 |
| **Clusterização** | 13 variáveis químicas do vinho | K-Means, k = 2 (silhueta) | silhueta = 0,05 · ARI com o tipo da conta ≈ 0 | ARI ≈ 0 |
| **Classificação** | TIPO DA CONTA | Decision Tree (entre 10 classificadores) | acurácia = 97,94% | acurácia = 98,40% |

**Principais conclusões**

- **Sem overfitting:** os três modelos tiveram praticamente o mesmo desempenho em train, validation e test, confirmando a qualidade das amostras da Parte 1.
- **Regressão:** a relação entre o perfil do cliente e o gasto é praticamente linear — o Ridge empatou com o Random Forest, sendo muito mais simples e rápido.
- **Clusterização:** os vinhos não formam grupos naturais e **os três planos compram vinhos com o mesmo perfil químico**. O que diferencia os planos é o valor gasto, não o tipo de vinho.
- **Classificação:** o plano do cliente é identificado com quase 98% de acerto; o VIP, que fica entre os outros dois, é o mais confundido.

**Recomendações:** prever o faturamento diário com a regressão; diferenciar os planos por preço e benefícios (e não pela seleção de vinhos); usar o classificador para encontrar clientes com perfil de upgrade.

---

## Arquivos do repositório

| Arquivo | Conteúdo |
|---|---|
| `Ana_Ester_Prata_WORKFLOW_PARTE_1.ipynb` | Parte 1 — Estatística (código, gráficos e respostas) |
| `Ana_Ester_WORKFLOW_PARTE_2.ipynb` | Parte 2 — Machine Learning (código, gráficos e relatórios) |
| `requirements.txt` | Bibliotecas Python utilizadas |
| `README.md` | Esta descrição |

> A base de dados (`table1.csv`, ~350 MB) **não** está no repositório, porque o GitHub não aceita arquivos acima de 100 MB. Ela foi fornecida pela disciplina.

## Como executar

1. Abra o notebook no Google Colab pelos links da tabela acima.
2. Envie o arquivo `table1.csv` para o Colab (painel de arquivos) ou monte o Google Drive.
3. Ajuste o caminho do arquivo na célula de carregamento, se necessário.
4. Clique em **Ambiente de execução → Executar tudo** (Parte 1: ~2 min; Parte 2: ~5 min).

## Tecnologias

Python · pandas · NumPy · SciPy · scikit-learn · Matplotlib · Seaborn · Google Colab
