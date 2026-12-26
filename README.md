# Projeto PRF 2025 — Preparação dos Dados


## Objetivo
Preparar os dados de acidentes da PRF 2025 para análise exploratória, Power BI e árvore de 
decisão explicável.


## Variável-alvo
`acidente_fatal = 1` quando `mortos >= 1`; caso contrário, `acidente_fatal = 0`.


## Bases geradas
- `dados_tratados\base_analitica_prf_2025.csv`: base completa para EDA e Power BI.
- `dados_tratados\base_modelavel_prf_2025.csv`: base para modelagem, sem data leakage.


## Observação metodológica
A base modelável exclui mortos, feridos, total_vitimas, indice_gravidade e variáveis diretamente 
derivadas do desfecho.

---

# Módulo 1: Fundamentos de Data Analytics e Preparação de Dados

Este módulo aborda desde os conceitos iniciais da metodologia CRISP-DM até a preparação prática de uma base de dados utilizando ferramentas essenciais de mercado (Excel, SQL e Python). Todo o fluxo é guiado pela **Formulação do Problema Binário: `acidente_fatal`**, utilizando a base real de dados da PRF (Polícia Rodoviária Federal) de 2025.

## Unidade 1 — Fundamentos e Planejamento Analítico
- Compreensão dos conceitos fundamentais de Data Analytics.
- Estudo das etapas da metodologia CRISP-DM.
- Definição do problema de negócio e dos objetivos da análise.
- Formulação do problema analítico relacionado à identificação de acidentes fatais.
- Planejamento das etapas de exploração, preparação e análise dos dados.

## Unidade 2 — Preparação e Exploração de Dados com Excel
- Importação e organização da base de dados da PRF.
- Identificação e análise da estrutura das informações.
- Verificação de inconsistências, valores ausentes e duplicidades.
- Exploração inicial dos dados por meio de filtros, classificações e recursos do Excel.
- Organização das informações para as etapas seguintes do projeto.

## Unidade 3 — Fundamentos de SQL e Consulta aos Dados
- Introdução aos conceitos fundamentais de bancos de dados e linguagem SQL.
- Realização de consultas para seleção e exploração dos dados.
- Utilização de comandos para filtragem, ordenação e agrupamento de informações.
- Aplicação de funções de agregação para obtenção de indicadores.
- Utilização do SQL como ferramenta de consulta e análise da base da PRF.

## Unidade 4 — Preparação de Dados com Python e Pandas
- Introdução à preparação e manipulação de dados com Python.
- Leitura e exploração da base de dados utilizando a biblioteca Pandas.
- Tratamento de valores ausentes, inconsistências e tipos de dados.
- Criação e transformação de variáveis para análise.
- Definição da variável-alvo `acidente_fatal`, considerando a ocorrência de vítimas fatais.
- Geração das bases preparadas para as etapas de análise exploratória e modelagem.

---

# Módulo 2: Análise Exploratória, Indicadores e Modelagem

Este módulo dá continuidade ao projeto, aprofundando a análise dos dados, a construção de indicadores, a visualização das informações e a aplicação de técnicas de aprendizado de máquina.

## Unidade 5 — Indicadores e Análise Exploratória
- Análise de frequência, rankings e séries temporais.
- Desenvolvimento e interpretação de indicadores.
- Elaboração de relatório analítico.
- Construção de novos KPIs.
- Geração e documentação das bases analítica e modelável e do dicionário de variáveis.

Pasta: `2modulo/unidade 5_indicadores/`

## Unidade 6 — Power BI
- Desenvolvimento de dashboard para análise dos acidentes.
- Construção de medidas DAX.
- Organização dos indicadores e visualizações.

Arquivo principal: `medidas_dax_PRF.pbix`.

Pasta: `2modulo/Unidade 6_PowerBI/`

## Unidade 7 — Árvore de Decisão
- Auditoria da base modelável.
- Treinamento da árvore de decisão.
- Avaliação do modelo e análise das métricas.
- Interpretação da matriz de confusão.
- Análise e interpretação dos resultados.
- Comparação entre árvore de decisão e análise exploratória.

Pasta: `2modulo/Unidade 7_ArvoreDecisão/`

---

# Módulo 3: Relatório Gerencial

## Unidade 8 — Comunicação dos Resultados

Esta etapa trabalha a transformação dos resultados técnicos em informações compreensíveis para apoiar a tomada de decisão.

Atividades desenvolvidas:
- Conversão de resultados em mensagens analíticas.
- Elaboração do sumário comentado do relatório.
- Tradução das regras da árvore de decisão para linguagem gerencial.

Pasta: `3modulo/Unidade 8_RelatorioGerencial/`

## Unidade 9 — Fechamento e Apresentação

Etapa final dedicada à revisão e consolidação dos resultados do projeto.

Atividades:
- Inventário dos artefatos produzidos.
- Auditoria das bases de dados.
- Revisão das regras da árvore de decisão.
- Consolidação dos resultados.
- Preparação da apresentação executiva final.

Pasta: `3modulo/Unidade 9_Fechamentoeapresetação/`

---

## Estrutura de Pastas e Organização do Projeto

O repositório está organizado em três módulos, reunindo os materiais de planejamento, preparação, análise, modelagem e comunicação dos resultados.

```text
Projetos-FAP-APONTI/
│
├── README.md
├── LICENSE
├── .gitattributes
│
├── 1modulo/
│   ├── unidade 1_excel_previa/
│   ├── unidade 2_excel/
│   ├── unidade 3_sql/
│   └── unidade 4_python/
│
├── 2modulo/
│   ├── unidade 5_indicadores/
│   │   ├── Frequência, ranking e séries.pdf
│   │   ├── Frequência,_ranking_e_séries.ipynb
│   │   ├── Relatório analítico_análise exploratória de dados.pdf
│   │   ├── Slide - Novos KPI's.pdf
│   │   ├── base_analitica_prf_2025.csv
│   │   ├── base_modelavel_prf_2025.csv
│   │   └── dicionario_variaveis.csv
│   │
│   ├── Unidade 6_PowerBI/
│   │   ├── medidas_dax_PRF.pbix
│   │   ├── Ativ3_unid6_medidas_dax_prf.png
│   │   ├── ativ_unid6_prf.png
│   │   └── Planejamento_Estrategico_Geral_PRF_2025.pdf
│   │
│   └── Unidade 7_ArvoreDecisão/
│       ├── Ativ 1/
│       ├── Ativ 2/
│       ├── Ativ 3/
│       ├── Ativ 4/
│       └── Ativ 5/
│
└── 3modulo/
    ├── Unidade 8_RelatorioGerencial/
    │   ├── Ativ 1/
    │   ├── Ativ 2/
    │   └── Ativ 3/
    │
    └── Unidade 9_Fechamento_e_Apresentacao/
        ├── Inventário do Projeto_PRF.pdf
        ├── Auditoria das Bases_PRF.pdf
        ├── Revisão das Regras_PRF.pdf
        └── ApresentaçãoFinal_PRF.pptx
```

*Observação: a estrutura apresenta as pastas e os principais arquivos identificados no repositório. Os conteúdos internos das atividades foram organizados em suas respectivas pastas.*

---

### Guia de Navegação Rápida

- **Planejamento e fundamentos:** acesse `1modulo/`.
- **Exploração e preparação em Excel:** acesse as Unidades 1 e 2 do primeiro módulo.
- **Consultas e análises SQL:** acesse `1modulo/unidade 3_sql/`.
- **Preparação dos dados em Python:** acesse `1modulo/unidade 4_python/`.
- **Indicadores, bases e análise exploratória:** acesse `2modulo/unidade 5_indicadores/`.
- **Dashboard e medidas DAX:** acesse `2modulo/Unidade 6_PowerBI/`.
- **Árvore de decisão e avaliação do modelo:** acesse `2modulo/Unidade 7_ArvoreDecisão/`.
- **Relatório gerencial:** acesse `3modulo/Unidade 8_RelatorioGerencial/`.

---

## Resumo dos Módulos

| Módulo | Unidade | Ferramenta / Tema | Foco Prático |
|---|---|---|---|
| 1 | 1 | Fundamentos e CRISP-DM | Formulação do problema analítico |
| 1 | 2 | Excel | Inspeção, tabelas dinâmicas e gráficos |
| 1 | 3 | SQL | Consultas, agregações e indicadores |
| 1 | 4 | Python / Pandas | Limpeza, preparação e prevenção de Data Leakage |
| 2 | 5 | Indicadores e EDA | Frequências, rankings, séries temporais e KPIs |
| 2 | 6 | Power BI | Dashboard e medidas DAX |
| 2 | 7 | Árvore de Decisão | Treinamento, avaliação e interpretação do modelo |
| 3 | 8 | Relatório Gerencial | Comunicação dos resultados em linguagem gerencial |
| 3 | 9 | Fechamento e Apresentação | Inventário, auditoria, revisão e apresentação executiva |
