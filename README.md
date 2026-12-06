# Oi, eu sou o Alysson 👋

Engenheiro de dados em Curitiba, com foco em system design.

Onde trabalho, numa empresa sem time de dados, sou a referência como
profissional de dados. Construí a plataforma do zero, do **SAP Business One**
até o painel que o vendedor abre de manhã.

O que me interessa é dado que chega na hora certa e com o número certo.

Algumas coisas que saíram disso:

- **6 fontes** num MySQL na VPS, orquestradas no **Airflow**
- warehouse em Bronze, Silver e Gold com **dbt** e star schema Kimball
- hub de BI na **Azure** com **14 painéis**, login e RBAC
- carga do faturamento de **140 s para 76 s**, com 47x menos memória
- **R$ 84 mil por ano** a menos, ao internalizar a consultoria de dados
- **dado pronto às 8h**, com log de cada execução e alerta quando falha

Conto tudo com diagramas rodando no meu portfólio:
**[alyssoncaputti.github.io](https://alyssoncaputti.github.io)**

---

## Stack

| | |
|---|---|
| **Linguagens** | Python, SQL |
| **Orquestração e transformação** | Apache Airflow, dbt Core |
| **Bancos e formatos** | MySQL, PostgreSQL, DuckDB, Parquet, PyArrow |
| **Cloud e infra** | Azure, Docker, GitHub Actions, Linux |
| **Também uso** | FastAPI, Power BI |

Nos projetos pessoais uso também **PySpark**, Delta Lake e **BigQuery**
(FinFlow e frota-brasil-pipeline).

---

## Projetos

Três que valem a visita. A descrição de verdade está em cada repositório.

### [frota-brasil-pipeline](https://github.com/AlyssonCaputti/frota-brasil-pipeline)

Cruzei a frota circulante do SENATRAN com as specs da FIPE: 22M de linhas por
mês, 730M no histórico desde 2019, tudo de fonte aberta. A arquitetura é essa:

```mermaid
flowchart LR
  subgraph SRC["🌐 Source"]
    direction TB
    S1(["SENATRAN · dump CKAN"])
    S2(["FIPE · API pública"])
  end

  subgraph ING["⬇ Ingestion"]
    L["Python<br/>download + COPY em lote"]
  end

  subgraph STO["🗄 Storage"]
    RAW[("PostgreSQL<br/>schema raw")]
  end

  subgraph PRC["⚙ Processing · dbt"]
    direction TB
    STG["staging"]
    INT["intermediate"]
    MRT["marts"]
    STG --> INT --> MRT
  end

  subgraph CON["📊 Consumption"]
    Q["SQL · Power BI"]
  end

  S1 --> L
  S2 --> L
  L --> RAW --> STG
  MRT --> Q

  AF{{"Airflow · DAG mensal"}}
  AF -. orquestra .-> L
  AF -. orquestra .-> STG

  classDef src   fill:#FFF1EA,stroke:#E05A2B,stroke-width:1.5px,color:#2B2B2B
  classDef ing   fill:#FCDCCB,stroke:#C24020,stroke-width:1.5px,color:#2B2B2B
  classDef store fill:#2B2B2B,stroke:#9E3318,stroke-width:2px,color:#FFFFFF
  classDef proc  fill:#FDE8DE,stroke:#C24020,stroke-width:1.5px,color:#2B2B2B
  classDef out   fill:#EDEDED,stroke:#6B6B6B,stroke-width:1.5px,color:#2B2B2B
  classDef orch  fill:#FFFFFF,stroke:#9E3318,stroke-width:1.5px,stroke-dasharray:5 3,color:#9E3318

  class S1,S2 src
  class L ing
  class RAW store
  class STG,INT,MRT proc
  class Q out
  class AF orch

  style SRC fill:none,stroke:#D5D5D5,stroke-dasharray:3 3,color:#8A8A8A
  style ING fill:none,stroke:#D5D5D5,stroke-dasharray:3 3,color:#8A8A8A
  style STO fill:none,stroke:#D5D5D5,stroke-dasharray:3 3,color:#8A8A8A
  style PRC fill:none,stroke:#D5D5D5,stroke-dasharray:3 3,color:#8A8A8A
  style CON fill:none,stroke:#D5D5D5,stroke-dasharray:3 3,color:#8A8A8A
```

No repositório eu cobri `DAG mensal no Airflow` · `testes de granularidade e de
cobertura` · `backfill mês a mês sem estourar disco` · `CI que sobe Postgres e
roda o pipeline` · `limitações documentadas`.

### [sap-mysql-etl](https://github.com/AlyssonCaputti/sap-mysql-etl)

ETL que roda todo dia sobre uma origem que muda de formato sem avisar. Cobri
`contrato de schema` · `4 estratégias de carga idempotentes` · `reconciliação
transacional` · `falha alta, nunca silenciosa` · `suíte que roda em ~1s, sem
banco e sem rede`.

Tem uma história boa de bug lá dentro, que custou 33% da base e eu achei
investigando lentidão, não erro.

### [sql-agent](https://github.com/AlyssonCaputti/sql-agent)

Pergunta em português vira SQL via tool use da API da Anthropic, executa em modo
somente leitura e responde com base no resultado. Cobri `tool use` ·
`execução read-only` · `resposta ancorada no dado`.

Os outros ficam em
[todos os repositórios](https://github.com/AlyssonCaputti?tab=repositories),
incluindo o [cs-data-roadmap](https://github.com/AlyssonCaputti/cs-data-roadmap),
onde eu registro meu estudo.

---

**Bora conversar?**
[LinkedIn](https://www.linkedin.com/in/alyssoncaputti) ·
[alyssoncaputti@gmail.com](mailto:alyssoncaputti@gmail.com) ·
[LeetCode](https://leetcode.com/AlyssonCaputti)
