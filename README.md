🚨 Credit Card Fraud Detection – Machine Learning

📌 Descrição do Projeto
Projeto de Machine Learning aplicado à detecção de fraudes em cartões de crédito, utilizando um dataset altamente desbalanceado.
O foco principal foi maximizar o recall da classe fraude, reduzindo falsos negativos, sem perder controle da precisão.

🎯 Objetivo
Detectar transações fraudulentas
Lidar com desbalanceamento extremo de classes
Avaliar modelos com métricas apropriadas (Recall, PR-AUC e ROC-AUC)
Aplicar ajuste de threshold e fine tuning para otimização do modelo

📊 Dataset
Dataset público de transações de cartão de crédito
Dados anonimizados
Classe alvo:
0 → Transação normal
1 → Fraude
Forte desbalanceamento (~0.17% de fraudes)

🔎 Etapas do Projeto
1️⃣ Análise Exploratória de Dados (EDA)
Verificação de valores nulos
Análise do desbalanceamento da variável alvo
Matriz de correlação entre features

2️⃣ Preparação dos Dados
Separação em treino e teste com stratify
Padronização com StandardScaler (para modelos sensíveis à escala)

3️⃣ Modelos Baseline
Regressão Logística (com class_weight='balanced')
Random Forest
SVM (RBF)
Avaliação baseada em:
Precision
Recall
F1-score
Precision-Recall Curve

4️⃣ Ajuste de Threshold (Logistic Regression)
Ajuste manual do threshold de decisão
Análise do trade-off entre Precision × Recall da classe fraude

5️⃣ Fine Tuning – Random Forest
Otimização de hiperparâmetros com GridSearchCV
Validação cruzada (5-fold)
Métrica-alvo: Recall da classe fraude

6️⃣ Modelo Final
Random Forest ajustado com hiperparâmetros otimizados
Avaliação em treino e teste para verificação de overfitting

🏆 Resultados do Modelo Final
Recall (Fraude): ~0.82
Precision (Fraude): ~0.86
ROC-AUC: ~0.97
PR-AUC: ~0.86
O modelo apresentou excelente capacidade discriminativa, mantendo bom equilíbrio entre recall e precisão para a classe minoritária.

🧠 Principais Aprendizados
Acurácia não é adequada para problemas desbalanceados
Recall é métrica crítica em cenários de fraude
Ajuste de threshold pode ser tão importante quanto trocar o modelo
Fine tuning com validação cruzada ajuda a evitar overfitting
PR-AUC é mais informativa que ROC-AUC em datasets desbalanceados

🛠️ Tecnologias Utilizadas
Python
Pandas, NumPy
Matplotlib, Seaborn
Scikit-learn