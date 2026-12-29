# Inteligência da Qualidade | Data Analytics & BI

**Pipeline de dados, auditoria de qualidade, modelagem dimensional e dashboards gerenciais em Power BI.**

![Visão executiva do MVP com dados sintéticos](images/01_visao_executiva.png)

> **Projeto demonstrativo — MVP v1.0.** Todos os registros, identificadores, classificações e resultados apresentados são sintéticos, gerados por código. Não representam pessoas, chamadas ou resultados reais de uma organização.

## Problema de negócio

Como transformar registros de monitoria da qualidade de atendimento em informações confiáveis para acompanhamento operacional, identificação de dificuldades recorrentes e suporte ao desenvolvimento individual?

O projeto propõe um fluxo de ponta a ponta que integra geração de dados demonstrativos, auditoria, tratamento, reconciliação, modelagem analítica e visualização. O objetivo é oferecer uma base consistente para responder a perguntas como:

- Qual é a evolução dos indicadores de qualidade por competência?
- Quais critérios concentram a maior quantidade de erros?
- Como acompanhar o desempenho individual e subsidiar um plano de desenvolvimento?
- Como comprovar a qualidade e a integridade dos dados antes de utilizá-los no BI?

## Arquitetura da solução

```mermaid
flowchart TD
    A["Notebook 00 · Geração sintética"] --> B["Bronze · Registros brutos"]
    A --> R["Referência sintética / gabarito"]
    B --> C["Notebook 01 · Auditoria"]
    R --> C
    C --> D["Notebook 02 · Tratamento e reconciliação"]
    B --> D
    R --> D
    D --> E["Silver · Dados validados"]
    E --> F["Notebook 03 · Modelagem dimensional"]
    F --> G["Gold · Dimensões, fatos e agregações"]
    G --> H["Power BI · Dashboards"]
    C --> I["Relatórios de auditoria"]
    D --> J["Logs e relatórios de tratamento"]
    F --> K["Relatórios de validação analítica"]
```

### Tecnologias

| Tecnologia | Aplicação |
|---|---|
| Python, Pandas e NumPy | Geração, transformação e validação de dados |
| Matplotlib | Análise exploratória e visualizações nos notebooks |
| Jupyter Notebook | Desenvolvimento e documentação reproduzível |
| CSV | Intercâmbio de dados e persistência das camadas |
| Power Query, DAX e Power BI | Modelagem semântica, indicadores e dashboards |

## Resultados do MVP

O cenário experimental contempla novembro e dezembro de 2026, com 25 atendentes fictícios, três avaliações por pessoa a cada mês e nove critérios por avaliação.

| Indicador | Resultado sintético |
|---|---:|
| Registros brutos | 153 |
| Inconsistências simuladas detectadas | 17 |
| Avaliações reconciliadas | 150 |
| Atendentes fictícios | 25 |
| Critérios previstos | 1.350 |
| Critérios avaliados | 1.215 |
| Acertos | 970 |
| Erros | 245 |
| Critérios não avaliados | 135 |
| Taxa de acertos | 79,84% |
| Taxa de erros | 20,16% |
| Cobertura dos critérios | 90,00% |
| Reconciliações analíticas aprovadas | 39/39 |

### Insights demonstrativos

- A taxa de erros passou de **21,86% em novembro** para **18,44% em dezembro**, uma redução de **3,42 pontos percentuais** no cenário gerado.
- Escrita, Scripts e Comunicação efetiva concentram **147 dos 245 erros (60%)**, indicando como uma análise de Pareto pode orientar a priorização de ações.
- As avaliações foram reconciliadas após a remoção de três duplicidades e o tratamento das inconsistências. A conferência humana foi simulada usando o gabarito sintético conhecido.

Esses achados ilustram a aplicação da metodologia; não demonstram eficácia operacional real ou causalidade.

### Definição dos principais indicadores

| Indicador | Cálculo |
|---|---|
| Taxa de acertos | Acertos / critérios avaliados |
| Taxa de erros | Erros / critérios avaliados |
| Cobertura | Critérios avaliados / critérios previstos |
| Média de erros por avaliação | Total de erros / total de avaliações |

## Dashboards

O MVP possui seis páginas no Power BI, incluindo uma página de validação técnica. As cinco páginas analíticas são apresentadas abaixo em capturas estáticas, com a indicação de dados sintéticos.

### 01 · Visão executiva

Panorama consolidado de avaliações, taxas de qualidade, evolução mensal, classificação simulada e principais dificuldades. A imagem de abertura apresenta essa página.

<details>
<summary><strong>02 · Acompanhamento operacional</strong> — volume, distribuição e histórico de avaliações</summary>

![Acompanhamento operacional](images/02_acompanhamento_operacional.png)

</details>

<details>
<summary><strong>03 · Análise qualitativa</strong> — taxas por critério, evolução mensal e Pareto</summary>

![Análise qualitativa](images/03_analise_qualitativa.png)

</details>

<details>
<summary><strong>04 · Desempenho individual e PDI</strong> — histórico e perfil de dificuldades de um atendente fictício</summary>

![Desempenho individual e PDI](images/04_desempenho_individual.png)

</details>

<details>
<summary><strong>05 · Qualidade e integridade dos dados</strong> — inconsistências, tratamento e reconciliação</summary>

![Qualidade e integridade dos dados](images/05_qualidade_dados.png)

</details>

## Modelagem dimensional

A camada Gold disponibiliza três dimensões e duas tabelas fato, além de oito tabelas analíticas e duas fontes de consumo BI.

| Tabela | Granularidade |
|---|---|
| `dim_atendentes` | Um registro por atendente fictício |
| `dim_calendario` | Um registro por competência mensal |
| `dim_criterios` | Um registro por critério de avaliação |
| `fato_avaliacoes` | Um registro por avaliação |
| `fato_criterios` | Um registro por avaliação e critério |

A integridade é avaliada por testes de unicidade, granularidade, chaves, presença de registros e reconciliação de totais.

## Como reproduzir o pipeline

Pré-requisitos: Python 3.12 recomendado (versão usada na validação das células) e Git, caso queira clonar o repositório.

Abra um terminal PowerShell na raiz do projeto:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip install jupyterlab
.\.venv\Scripts\python.exe -m jupyterlab
```

Execute todas as células de cada notebook, na sequência:

1. [00 — Geração de dados sintéticos](notebooks/00_geracao_dados_sinteticos.ipynb)
2. [01 — Auditoria da qualidade dos dados](notebooks/01_auditoria_qualidade_dados.ipynb)
3. [02 — Tratamento e padronização](notebooks/02_tratamento_padronizacao_dados.ipynb)
4. [03 — Modelagem dimensional Gold](notebooks/03_modelagem_dimensional_gold.ipynb)

Os notebooks foram adaptados para execução a partir da raiz do projeto ou da pasta `notebooks/`, sem depender do Google Drive. A execução regenera os CSVs e os relatórios nas pastas correspondentes.

**Validação:** os quatro notebooks foram executados célula a célula, em sequência, em Python 3.12, reproduzindo 150 avaliações, 1.350 critérios e 39/39 verificações analíticas aprovadas. As saídas armazenadas nos notebooks foram removidas da versão distribuída.

## Estrutura do repositório

```text
inteligencia-qualidade-analytics/
├── data/
│   ├── bronze/
│   ├── silver/
│   ├── gold/
│   ├── reference/
│   └── sandbox/
├── notebooks/
├── docs/
├── reports/
│   ├── auditoria/
│   ├── tratamento/
│   └── modelagem/
├── images/
├── requirements.txt
├── .gitignore
└── README.md
```

- [Dicionário inicial de dados](docs/dicionario_dados.csv)
- [Indicadores de qualidade](reports/auditoria/03_indicadores_qualidade.csv)
- [Indicadores do tratamento](reports/tratamento/07_indicadores_tratamento.csv)
- [Reconciliação analítica](reports/modelagem/validacao_gold.csv)
- [Resumo executivo Gold](data/gold/analytics/gold_resumo_executivo.csv)

## Limitações e evolução

- Os dados e as classificações são simulados; as inconsistências foram inseridas de forma controlada.
- As taxas de qualidade e os resultados do experimento não devem ser generalizados para ambientes reais. O dicionário inicial ainda contém descrições pendentes.
- O arquivo PBIX não integra esta publicação inicial; o dashboard é apresentado por capturas de tela. A disponibilização do arquivo editável depende de revisão específica dos dados, conexões e metadados.
- A versão demonstrativa não contém dados operacionais, informações pessoais reais ou arquivos de uso institucional restrito.
- Possíveis evoluções: documentação integral das variáveis, testes automatizados e atualização parametrizada.

## Autor

**Eduardo Gabriel Reis Farias** — Sistemas de Informação | Data Analytics · Business Intelligence · Engenharia de Dados

[LinkedIn](https://www.linkedin.com/in/eduardo-reis-fari/) · [Portfólio profissional](https://lkyohei.github.io/portfolio/)
