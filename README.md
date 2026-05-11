# Roadmap — Analista de Dados Jr

## Contexto

Sua base de dev já te coloca à frente da maioria dos iniciantes em dados.
Você já tem as partes mais difíceis (Python, SQL, ambiente de desenvolvimento).
O que falta é direcionar esse conhecimento para o contexto analítico.

---

## 1. SQL para Análise (prioridade alta)

Você já tem Postgres, mas dev e analista usam SQL de formas diferentes. Foque em:

- `GROUP BY`, `HAVING`, agregações
- Window Functions — `ROW_NUMBER`, `RANK`, `LAG`, `LEAD`
- CTEs (`WITH`) para queries complexas
- Subqueries e joins avançados
- Índices e otimização básica de queries

---

## 2. Pandas (você já começou — continue)

- Leitura de dados: CSV, Excel, JSON, SQL
- Limpeza: `dropna`, `fillna`, `duplicated`, tipos de dados
- Transformação: `groupby`, `merge`, `pivot_table`, `melt`
- Aplicar funções: `apply`, `map`, `lambda`
- `datetime` — manipulação de datas é muito comum

---

## 3. Visualização de Dados

- **Matplotlib** — base, mas verboso
- **Seaborn** — gráficos estatísticos mais fáceis
- **Plotly** — interativo, muito usado em dashboards
- Conceitos: escolher o gráfico certo para cada tipo de dado

---

## 4. Jupyter Notebook

- Ambiente padrão de análise
- Você provavelmente já tem o Docker, sobe um container com JupyterLab

---

## 5. Estatística Básica

- Média, mediana, moda, desvio padrão
- Distribuições (normal, assimétrica)
- Correlação vs causalidade
- Percentis e outliers

> Não precisa ser estatístico — mas precisa entender o que os números significam.

---

## 6. Ferramentas de BI (diferencial no mercado)

- **Power BI** ou **Looker Studio** (antigo Google Data Studio) — o mais pedido em vagas jr
- Conectar ao Postgres e criar dashboards básicos

---

## O que você já tem que conta ponto

| Sua skill      | Como se aplica em dados                          |
|----------------|--------------------------------------------------|
| Python         | Automação, ETL, scripts de coleta                |
| Postgres       | Fonte de dados, queries analíticas               |
| Docker         | Subir ambientes (Jupyter, Airflow, etc.)         |
| Flask          | Criar APIs que entregam dados                    |
| flask_migrate  | Entender schema, versionamento de banco          |

---

## Ordem de estudo sugerida

1. **Pandas** (você já está aqui) + **Jupyter**
2. **SQL analítico** (window functions, CTEs)
3. **Visualização** (Seaborn/Plotly)
4. **Estatística básica**
5. **Power BI ou Looker Studio**

---

## Projeto prático para o portfólio

Com sua stack atual você consegue fazer algo bem sólido:

> Coletar dados de uma API pública → salvar no Postgres → analisar com Pandas → visualizar com Plotly → expor um endpoint Flask com o resumo

Isso cobre todo o pipeline e mostra que você entende o fluxo de ponta a ponta — algo que analistas puristas normalmente não sabem fazer.