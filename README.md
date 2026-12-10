# Predição de Desempenho de Equipes em Maratonas de Programação

Repositório oficial do Trabalho de Conclusão de Curso (Bacharelado em Ciência da Computação – IFSULDEMINAS, Campus Muzambinho): **"Predição de desempenho de equipes em maratonas de programação baseada em engenharia de atributos históricos"**.

O projeto utiliza técnicas de Ciência de Dados e Aprendizado de Máquina (*Ensemble Learning*) para estimar a probabilidade de alto desempenho de equipes em competições de programação, fornecendo um **Simulador de Equipes** como ferramenta de *Learning Analytics* para apoiar a tomada de decisão docente.

---

## Principais Funcionalidades e Rigor Metodológico

- **Base Histórica (2011–2026):** Consolidação de 665 registros válidos de 204 competidores únicos em 9 competições (OLIP, Regional, Mineira, Nacional, OBI, Algar, InterIF, Escola de Inverno e Minas de Minas), agrupados em **170 equipes únicas** (100 de Alto Desempenho e 70 de Baixo Desempenho).
- **Tratamento de Viés (*Positive-Unlabeled Data*):** Rotina de inferência cruzada (`Regional → OLIP`) que resgata 87 registros negativos na etapa interna.
- **Engenharia de Atributos Cronológica:** Mapeamento do calendário real das competições (`ORDEM_CALENDARIO`) e janela temporal estrita (*look-back window*) para impedir vazamento de dados (*Data Leakage*).
- **Validação Robusta:** Validação Cruzada Estratificada Repetida (`RepeatedStratifiedKFold`, 5-*Fold* × 10 repetições) com *Random Oversampling* isolado em *pipeline* apenas nas partições de treino.
- **Simulador Preditivo:** Estimativa probabilística (`predict_proba`) para formações hipotéticas de equipes na OLIP e na Etapa Regional da SBC.

---

## Resultados (5-Fold × 10 repetições)

| Modelo | Acurácia | Precisão | Sensibilidade | F1-Score | AUC (ROC) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Random Forest | 75,12% (±6,97%) | 80,97% | 76,50% | 78,25% (±6,36%) | 0,861 |
| **Gradient Boosting** | **77,47% (±6,35%)** | **81,47%** | **80,60%** | **80,72% (±5,70%)** | **0,872** |
| XGBoost | 76,18% (±5,83%) | 80,71% | 79,20% | 79,62% (±4,92%) | 0,861 |

O **Gradient Boosting** foi selecionado como modelo central do simulador por apresentar o melhor desempenho em todas as métricas avaliadas.

---

## Estrutura do Projeto

- `modelo_preditivo.py`: Script principal que orquestra o *pipeline* completo (carregamento, treinamento, gráficos e simulações).
- `configuracoes.py`: Parâmetros globais, caminhos de saída e *seed* para reprodutibilidade.
- `dados.py`: Carregamento, higienização, inferência cruzada da OLIP e ordenação cronológica.
- `regras.py`: Regras dinâmicas de corte de medalhas (`limite_medalha`) por competição, categoria e ano.
- `features.py`: Engenharia de atributos individuais com janela temporal sem *data leakage*.
- `equipes.py`: Agregação dos registros individuais em vetores de equipe (`n_membros >= 2`).
- `treinamento.py`: Definição dos modelos, *One-Hot Encoding*, *pipeline* de balanceamento e validação cruzada.
- `relatorios.py`: Geração dos gráficos de avaliação e exportação das métricas em CSV.
- `simulador.py`: Módulo de inferência para simulação de novas formações de equipes.
- `dados_das_maratonas.csv`: Base histórica anonimizada em conformidade com a LGPD.

---

## Como Executar

1. Clone o repositório:
   ```bash
   git clone [https://github.com/biancamtardeli/Predicao_equipes_maratonas.git](https://github.com/biancamtardeli/Predicao_equipes_maratonas.git)
   cd Predicao_equipes_maratonas
