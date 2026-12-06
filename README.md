# Oi, eu sou o Alysson 👋

Criei do zero o hub de dados de uma empresa. Hoje 14 painéis e um agente de IA
começam o dia lendo o que ele entrega às 8h.

<p align="center">
  <img src="assets/painel.svg" width="100%" alt="Painel do pipeline em produção: R$ 84 mil por ano economizados, faturamento de 140 s para 76 s, dado pronto às 8h, 14 painéis na Azure, 6 fontes em mais de 30 tabelas e 257 testes na ingestão.">
</p>

Sou engenheiro de dados em Curitiba e referência do squad de dados onde
trabalho. Além do hub criei outras plataformas da empresa. Migrei as cargas de
Tarefas Agendadas do Windows para o **Airflow** com Docker e internalizei a
consultoria de dados.

### Como o dado anda no hub

<p align="center">
  <img src="assets/hub-de-dados.svg" width="100%" alt="Hub de dados: fontes passam pela ingestão com watermark, contrato e upsert, seguem para Bronze, Silver e Gold com dbt e chegam à API na Azure, aos painéis e ao agente de IA. O Airflow orquestra tudo.">
</p>

<details>
<summary><b>O que acontece em cada etapa</b></summary>

- **watermark** com janela de sobreposição traz só o que mudou e pega o dado atrasado
- **data contracts** conferem colunas e tipos e avisam quando o SAP muda o layout
- **medallion** com Bronze, Silver e Gold e `dbt test` entre as camadas
- **star schema Kimball** na Gold com o grão declarado antes de somar
- **idempotência** com upsert para reprocessar sem duplicar
- **publicação atômica** por RENAME para ninguém ler tabela pela metade
- **observabilidade** com log de cada execução, alerta na falha e SLA às 8h
- **LGPD** com PII mascarada na Silver e RBAC nos painéis

</details>

### Stack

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

- **[FinFlow](https://github.com/AlyssonCaputti/fintec-project)** · lakehouse de fundos da CVM em Delta Lake com PySpark. Em construção. Já tem 6,59 milhões de linhas reais na Bronze e MERGE com CDC na Silver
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
