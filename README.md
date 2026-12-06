# Oi, eu sou o Alysson 👋

Sou engenheiro de dados em Curitiba e construo pipelines de ponta a ponta que
rodam em produção.

Hoje cuido de um hub que construí do zero. Ele junta 6 fontes do **SAP Business
One** a APIs e planilhas em mais de 30 tabelas orquestradas no **Airflow**. Esse
hub alimenta 14 painéis na **Azure** e o agente de IA de um parceiro.

Gosto de dado em que dá para confiar. Contrato na entrada e teste antes da carga.
Publicação atômica para ninguém ler tabela pela metade. Reprocessar não duplica.

Assim roda o hub que eu construí:

```mermaid
flowchart LR
  subgraph SRC["fontes"]
    direction TB
    S1[("SAP Business One")]
    S2(["APIs · GA4 e CRM"])
    S3(["planilhas e CSVs"])
  end

  subgraph ING["ingestão em Python"]
    direction TB
    I1["1 · extrai por watermark"]
    I2["2 · confere o contrato"]
    I3["3 · upsert e reconcilia"]
    I1 --> I2 --> I3
  end

  subgraph DW["warehouse · MySQL + dbt"]
    direction LR
    B[("bronze")] -->|dbt test| SV[("silver")] -->|dbt test| G[("gold · Kimball")]
  end

  subgraph OUT["consumo"]
    direction TB
    P["14 painéis · Azure"]
    A["API · FastAPI"]
    IA["agente de IA · parceiro"]
  end

  S1 --> I1
  S2 --> I1
  S3 --> I1
  I3 --> B
  G --> P
  G --> A
  G --> IA

  AF{{"Airflow + Docker · 5 min · 30 min · diária"}}
  AF -.-> ING
  AF -.-> DW

  classDef src fill:#161b22,stroke:#58a6ff,color:#c9d1d9
  classDef ing fill:#161b22,stroke:#d29922,color:#c9d1d9
  classDef brz fill:#3d2a1a,stroke:#f0883e,color:#ffdfb6
  classDef slv fill:#21262d,stroke:#8b949e,color:#e6edf3
  classDef gld fill:#3b2f00,stroke:#e3b341,color:#fff2b3
  classDef out fill:#0f2a1a,stroke:#3fb950,color:#aff5b4
  classDef orq fill:#0d1117,stroke:#a371f7,color:#d2a8ff,stroke-dasharray:4 3
  class S1,S2,S3 src
  class I1,I2,I3 ing
  class B brz
  class SV slv
  class G gld
  class P,A,IA out
  class AF orq
  style SRC fill:#0d1117,stroke:#30363d,color:#8b949e
  style ING fill:#0d1117,stroke:#30363d,color:#8b949e
  style DW fill:#0d1117,stroke:#30363d,color:#8b949e
  style OUT fill:#0d1117,stroke:#30363d,color:#8b949e
```

```diff
+ 6 fontes num MySQL orquestradas no Airflow com Docker
+ warehouse em Bronze, Silver e Gold com dbt e star schema Kimball
+ 14 painéis com login e RBAC na Azure
+ carga do faturamento de 140 s para 76 s com 47x menos memória
+ R$ 84 mil por ano a menos ao internalizar a consultoria de dados
+ dado pronto às 8h com log de cada execução e alerta na falha
```

<p>
<img src="https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=3776AB" alt="Python">
<img src="https://img.shields.io/badge/SQL-161b22?style=flat-square&logo=postgresql&logoColor=7AA7E8" alt="SQL">
<img src="https://img.shields.io/badge/Airflow-161b22?style=flat-square&logo=apacheairflow&logoColor=00C7D4" alt="Airflow">
<img src="https://img.shields.io/badge/dbt_Core-161b22?style=flat-square&logo=dbt&logoColor=FF694B" alt="dbt Core">
<img src="https://img.shields.io/badge/MySQL-161b22?style=flat-square&logo=mysql&logoColor=5FB3E8" alt="MySQL">
<img src="https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=7AA7E8" alt="PostgreSQL">
<img src="https://img.shields.io/badge/DuckDB-161b22?style=flat-square&logo=duckdb&logoColor=FFF000" alt="DuckDB">
<img src="https://img.shields.io/badge/Parquet-161b22?style=flat-square&logo=apacheparquet&logoColor=50ABF1" alt="Parquet">
<img src="https://img.shields.io/badge/PyArrow-161b22?style=flat-square&logo=apachearrow&logoColor=D22128" alt="PyArrow">
<img src="https://img.shields.io/badge/Azure-161b22?style=flat-square&logo=icloud&logoColor=0078D4" alt="Azure">
<img src="https://img.shields.io/badge/GCP_BigQuery-161b22?style=flat-square&logo=googlecloud&logoColor=4285F4" alt="GCP BigQuery">
<img src="https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker">
<img src="https://img.shields.io/badge/GitHub_Actions-161b22?style=flat-square&logo=githubactions&logoColor=4FA3FF" alt="GitHub Actions">
<img src="https://img.shields.io/badge/Linux-161b22?style=flat-square&logo=linux&logoColor=FCC624" alt="Linux">
<img src="https://img.shields.io/badge/SAP_Business_One-161b22?style=flat-square&logo=sap&logoColor=0FAAFF" alt="SAP Business One">
<img src="https://img.shields.io/badge/APIs_REST-161b22?style=flat-square&logo=openapiinitiative&logoColor=6BA539" alt="APIs REST">
<img src="https://img.shields.io/badge/FastAPI-161b22?style=flat-square&logo=fastapi&logoColor=009688" alt="FastAPI">
<img src="https://img.shields.io/badge/Power_BI-161b22?style=flat-square&logo=powerbi&logoColor=F2C811" alt="Power BI">
<img src="https://img.shields.io/badge/PySpark-161b22?style=flat-square&logo=apachespark&logoColor=E25A1C" alt="PySpark">
<img src="https://img.shields.io/badge/Delta_Lake-161b22?style=flat-square&logo=databricks&logoColor=00ADD4" alt="Delta Lake">
<img src="https://img.shields.io/badge/BigQuery-161b22?style=flat-square&logo=googlebigquery&logoColor=669DF6" alt="BigQuery">
</p>

<sub>PySpark, Delta Lake e BigQuery eu uso nos projetos pessoais.</sub>

### Projetos

- **[FinFlow](https://github.com/AlyssonCaputti/fintec-project)** · lakehouse de fundos da CVM em Delta Lake com PySpark. Em construção. Já tem 6,59 milhões de linhas reais na Bronze com MERGE e CDC
- **[frota-brasil-pipeline](https://github.com/AlyssonCaputti/frota-brasil-pipeline)** · frota do SENATRAN cruzada com a FIPE. 22,4 milhões de linhas por mês com PySpark, dbt, Airflow e BigQuery
- **[sap-mysql-etl](https://github.com/AlyssonCaputti/sap-mysql-etl)** · ETL para uma origem SAP que muda de formato sem avisar. Contrato de schema e 4 estratégias de carga idempotentes com 257 testes
- **[FIELDWISE](https://github.com/AlyssonCaputti/fieldwise)** · NASA Space Apps Challenge 2026. 30 anos de clima e solo para decidir a rotação de culturas
- **[sql-agent](https://github.com/AlyssonCaputti/sql-agent)** · pergunta em português vira SQL e roda só em leitura

<p>
<a href="https://alyssoncaputti.github.io"><img src="https://img.shields.io/badge/Portfólio-161b22?style=flat-square&logo=githubpages&logoColor=3fb950" alt="Portfólio"></a>
<a href="https://www.linkedin.com/in/avcaputti"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square" alt="LinkedIn"></a>
<a href="mailto:alyssoncaputti@gmail.com"><img src="https://img.shields.io/badge/alyssoncaputti@gmail.com-161b22?style=flat-square&logo=gmail&logoColor=EA4335" alt="E-mail"></a>
<a href="https://leetcode.com/AlyssonCaputti"><img src="https://img.shields.io/badge/LeetCode-161b22?style=flat-square&logo=leetcode&logoColor=FFA116" alt="LeetCode"></a>
</p>
