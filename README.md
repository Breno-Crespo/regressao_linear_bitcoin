Projeto: Análise de Regressão Linear para Previsão de Ativo Financeiro
Este projeto documenta o processo de construção, avaliação e diagnóstico de um modelo de Regressão Linear Múltipla com o objetivo de prever a variação percentual (change) de um ativo financeiro (provavelmente Bitcoin).

O foco principal não está apenas na construção de um modelo, mas em todo o ciclo de vida da ciência de dados, incluindo:

Limpeza e Pré-processamento de Dados (Data Cleaning)

Análise Exploratória de Dados (EDA)

Modelagem e Identificação de Vazamento de Dados (Data Leakage)

Avaliação de Métricas (R², MAE)

Análise Diagnóstica de Resíduos (Teste de premissas da Regressão)

🔧 Tecnologias Utilizadas
Python

Pandas: Para manipulação e limpeza de dados.

Numpy: Para cálculos numéricos.

Scikit-learn (sklearn): Para o pipeline de pré-processamento (Pipeline, StandardScaler, SimpleImputer) e o modelo de LinearRegression.

Matplotlib & Seaborn: Para visualização de dados (Boxplots, Scatterplots, Heatmaps).

SciPy & Statsmodels: Para análises estatísticas e testes de normalidade (Q-Q Plot, Shapiro-Wilk).

📈 Metodologia do Projeto
O projeto foi dividido em 5 etapas principais:

1. Limpeza e Pré-processamento dos Dados
Os dados brutos foram carregados e todas as colunas estavam no formato object (string). A limpeza foi um passo crucial:

Colunas Numéricas (price, open, high, low): Remoção de vírgulas (ex: 110,001.7 -> 110001.7).

Coluna volume: Tratamento de valores com "K" (milhares). O K foi removido e o valor foi multiplicado por 1000 (ex: 39.12K -> 39120.0).

Coluna change: Remoção do símbolo de porcentagem (%).

Coluna date: Conversão de object para datetime.

2. Análise Exploratória (EDA)
Boxplots: Utilizados para identificar a distribuição e os outliers em todas as variáveis numéricas. volume e change mostraram ter muitos outliers.

Heatmap (Correlação): Revelou dois pontos-chave:

Alta Multicolinearidade: As variáveis price, open, high e low possuem correlação quase perfeita (> 0.99) entre si.

Baixa Correlação com o Alvo: A variável volume mostrou uma correlação quase nula (0.033) com a variável alvo change.

3. Modelagem (Experimento 1 - Vazamento de Dados)
Uma primeira versão do modelo foi treinada usando price, open, high, low e volume como features (X) para prever change (y).

Resultado: O modelo atingiu um R² Score de 0.927 (92.7%), parecendo ser um modelo espetacular.

Diagnóstico: Uma análise de resíduos revelou que os erros não seguiam uma distribuição normal (P-Values dos testes estatísticos < 0.05).

Causa: Foi identificado um Vazamento de Dados (Data Leakage). A variável alvo change é um cálculo direto das features (ex: (price - open) / open). O modelo não estava prevendo, estava apenas "colando" a fórmula matemática.

4. Modelagem (Experimento 2 - Modelo Correto)
O vazamento de dados foi corrigido. Para criar um modelo preditivo real, apenas as features que não causam vazamento foram usadas. Com base na análise exploratória, a única feature independente era volume.

Hipótese: Tentar prever change (y) usando apenas volume (X).

Pipeline: Um Pipeline do scikit-learn foi usado para automatizar o StandardScaler (padronização) e o LinearRegression (modelo).

5. Análise de Resultados (Modelo Correto)
Esta análise revela o desempenho real da hipótese.

Métricas de Desempenho
R² Score (R-Quadrado): -0.00474

Interpretação: Um R² negativo significa que o modelo é pior do que um palpite simples baseado na média de change. Isso confirma que volume não tem nenhuma capacidade preditiva linear sobre change.

MAE (Mean Absolute Error): 1.749

Interpretação: Em média, as previsões do modelo erram por 1.75 pontos percentuais, o que é um erro muito alto.

Análise de Resíduos (Diagnóstico do Modelo)
Homocedasticidade (Gráfico de Dispersão): O gráfico de valores previstos vs. resíduos mostrou uma nuvem de pontos aleatória e sem padrões. Isso é bom e mostra que o modelo não possui viés.

Normalidade (Q-Q Plot e Testes): Os resíduos se mostraram não-normais (P-Values < 0.05). Isso não é uma falha do modelo, mas sim uma característica de dados financeiros, que possuem "caudas longas" (eventos extremos).

🏁 Conclusão
A hipótese inicial de que as features do dataset poderiam prever a variação diária (change) através de uma Regressão Linear foi refutada.

As variáveis price, open, high e low não podem ser usadas para prever change no mesmo período, pois causam vazamento de dados.

A variável volume não possui nenhuma correlação linear com change, resultando em um modelo com R² negativo.

O projeto foi um sucesso em demonstrar um processo de análise de dados rigoroso, identificando corretamente falhas (como data leakage) e interpretando corretamente um modelo de baixo desempenho.