# Prevenção de Lesões em Atletas de Alto Rendimento com Redes Neurais Artificiais

Projeto de TCC/artigo científico que desenvolve um modelo preditivo baseado em Rede Neural Artificial (RNA) para estimar o risco de lesão de jogadores de futebol na temporada seguinte, comparando seu desempenho com 9 outros algoritmos clássicos de Machine Learning.

> Projeto acadêmico em desenvolvimento (Engenharia da Computação). O artigo científico completo ainda não foi publicado — este repositório reúne o pipeline de experimentação e os resultados obtidos até o momento.

## Problema

Dado um conjunto de variáveis físicas, fisiológicas e comportamentais de um atleta (sono, estresse, força, agilidade, histórico de lesões, etc.), prever se ele sofrerá lesão na próxima temporada (`Injury_Next_Season`: 0 ou 1).

## Dataset

- 800 jogadores, 19 variáveis (dataset sintético, balanceado 50/50 entre "com lesão" e "sem lesão")
- Variáveis: dados antropométricos (idade, altura, peso, IMC), carga de treino, histórico de lesões, testes físicos (força de joelho, flexibilidade, velocidade, agilidade, equilíbrio, tempo de reação), sono, estresse, nutrição e aderência ao aquecimento.

## Modelos comparados

RNA (MLP), Regressão Logística, Random Forest, SVM, XGBoost, KNN, Naive Bayes, Decision Tree, Gradient Boosting e AdaBoost.

## Resultados principais

| Modelo               | Acurácia | AUC-ROC |
|-----------------------|:--------:|:-------:|
| Naive Bayes            | 98.75%  | 0.9989 |
| Regressão Logística     | 97.50%  | 0.9967 |
| SVM                     | 96.88%  | 0.9942 |
| **RNA (MLP)**           | 96.25%  | 0.9952 |
| Random Forest           | 95.00%  | 0.9934 |
| AdaBoost                | 94.38%  | 0.9863 |
| KNN                     | 92.50%  | 0.9866 |
| XGBoost                 | 91.88%  | 0.9800 |
| Gradient Boosting       | 91.88%  | 0.9788 |
| Decision Tree           | 76.25%  | 0.7465 |

A validação estatística (teste de Wilcoxon pareado sobre 10-fold CV + intervalos de confiança via bootstrap) mostra que a diferença entre os modelos do topo do ranking (RNA, Regressão Logística, SVM, Random Forest, Naive Bayes) não é estatisticamente significativa em vários pares — o Decision Tree é o único destoante de forma consistente. As variáveis mais relevantes segundo SHAP são `Stress_Level_Score`, `Balance_Test_Score`, `Sleep_Hours_Per_Night` e `Reaction_Time_ms`.

Todos os gráficos completos (matrizes de confusão, curvas ROC, PCA, SHAP, análise de erro por posição, threshold analysis, tempo computacional etc.) estão em [`results/`](results/).

## Estrutura do repositório

```
injury-prediction-ann/
├── data/
│   └── data.csv                       # dataset (800 jogadores, sintético)
├── notebooks/
│   ├── 01_pipeline_principal.ipynb    # EDA, pré-processamento, treino dos 10 modelos, SHAP
│   └── 02_analises_complementares.ipynb  # Wilcoxon, IC 95%, erro por posição, threshold, tempo computacional
├── models/
│   └── modelo_rna_final.keras         # RNA treinada, pronta para reuso
├── results/                           # todos os gráficos gerados (.png)
├── requirements.txt
└── README.md
```

## Como rodar

```bash
git clone <url-do-repo>
cd injury-prediction-ann
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Execute **`notebooks/01_pipeline_principal.ipynb`** do início ao fim primeiro — ele treina todos os modelos e salva o estado necessário (`data/pipeline_state.pkl`, gerado localmente e não versionado) e o modelo da RNA (`models/modelo_rna_final.keras`). Em seguida, execute **`notebooks/02_analises_complementares.ipynb`**, que carrega esse estado e roda os testes estatísticos e análises adicionais.

## Stack

Python · Pandas · Scikit-learn · TensorFlow/Keras · XGBoost · SHAP · SciPy (testes estatísticos) · Matplotlib/Seaborn

## Status

Projeto em andamento como parte do Trabalho de Conclusão de Curso em Engenharia da Computação. Próxima etapa: redação da seção de Materiais e Métodos do artigo científico.
