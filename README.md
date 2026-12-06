<p align="center">
  <img src="assets/terminal.svg" width="100%" alt="Terminal: Alysson Caputti, engenheiro de dados em Curitiba. Foco em system design e dado que chega na hora certa com o número certo.">
</p>

## Oi, eu sou o Alysson 👋

Sou engenheiro de dados em Curitiba e construo pipelines de ponta a ponta que
rodam em produção.

Hoje cuido de um hub que construí do zero. Ele junta 6 fontes do **SAP Business
One** a APIs e planilhas em mais de 30 tabelas orquestradas no **Airflow**. Esse
hub alimenta 14 painéis na **Azure** e o agente de IA de um parceiro.

Gosto de dado em que dá para confiar. Contrato na entrada e teste antes da carga.
Publicação atômica para ninguém ler tabela pela metade. Reprocessar não duplica.

### `$ git log --oneline entregas`

```diff
+ 6 fontes num MySQL orquestradas no Airflow com Docker
+ warehouse em Bronze, Silver e Gold com dbt e star schema Kimball
+ 14 painéis com login e RBAC na Azure
+ carga do faturamento de 140 s para 76 s com 47x menos memória
+ R$ 84 mil por ano a menos ao internalizar a consultoria de dados
+ dado pronto às 8h com log de cada execução e alerta na falha
```

### `$ cat stack.yml`

**linguagens**<br>
<img src="https://img.shields.io/badge/Python-161b22?style=for-the-badge&logo=python&logoColor=3776AB" alt="Python">
<img src="https://img.shields.io/badge/SQL-161b22?style=for-the-badge&logo=postgresql&logoColor=7AA7E8" alt="SQL">

**orquestração e transformação**<br>
<img src="https://img.shields.io/badge/Apache_Airflow-161b22?style=for-the-badge&logo=apacheairflow&logoColor=00C7D4" alt="Apache Airflow">
<img src="https://img.shields.io/badge/dbt_Core-161b22?style=for-the-badge&logo=dbt&logoColor=FF694B" alt="dbt Core">

**bancos e formatos**<br>
<img src="https://img.shields.io/badge/MySQL-161b22?style=for-the-badge&logo=mysql&logoColor=5FB3E8" alt="MySQL">
<img src="https://img.shields.io/badge/PostgreSQL-161b22?style=for-the-badge&logo=postgresql&logoColor=7AA7E8" alt="PostgreSQL">
<img src="https://img.shields.io/badge/DuckDB-161b22?style=for-the-badge&logo=duckdb&logoColor=FFF000" alt="DuckDB">
<img src="https://img.shields.io/badge/Parquet-161b22?style=for-the-badge&logo=apacheparquet&logoColor=50ABF1" alt="Parquet">
<img src="https://img.shields.io/badge/PyArrow-161b22?style=for-the-badge&logo=apachearrow&logoColor=D22128" alt="PyArrow">

**cloud e infra**<br>
<img src="https://img.shields.io/badge/Azure-161b22?style=for-the-badge&logo=icloud&logoColor=0078D4" alt="Azure">
<img src="https://img.shields.io/badge/GCP_BigQuery-161b22?style=for-the-badge&logo=googlecloud&logoColor=4285F4" alt="GCP BigQuery">
<img src="https://img.shields.io/badge/Docker-161b22?style=for-the-badge&logo=docker&logoColor=2496ED" alt="Docker">
<img src="https://img.shields.io/badge/GitHub_Actions-161b22?style=for-the-badge&logo=githubactions&logoColor=4FA3FF" alt="GitHub Actions">
<img src="https://img.shields.io/badge/Linux-161b22?style=for-the-badge&logo=linux&logoColor=FCC624" alt="Linux">

**integração**<br>
<img src="https://img.shields.io/badge/SAP_Business_One-161b22?style=for-the-badge&logo=sap&logoColor=0FAAFF" alt="SAP Business One">
<img src="https://img.shields.io/badge/APIs_REST-161b22?style=for-the-badge&logo=openapiinitiative&logoColor=6BA539" alt="APIs REST">
<img src="https://img.shields.io/badge/FastAPI-161b22?style=for-the-badge&logo=fastapi&logoColor=009688" alt="FastAPI">

**projetos pessoais**<br>
<img src="https://img.shields.io/badge/PySpark-161b22?style=for-the-badge&logo=apachespark&logoColor=E25A1C" alt="PySpark">
<img src="https://img.shields.io/badge/Delta_Lake-161b22?style=for-the-badge&logo=databricks&logoColor=00ADD4" alt="Delta Lake">
<img src="https://img.shields.io/badge/BigQuery-161b22?style=for-the-badge&logo=googlebigquery&logoColor=669DF6" alt="BigQuery">

**também uso**<br>
<img src="https://img.shields.io/badge/Power_BI-161b22?style=for-the-badge&logo=powerbi&logoColor=F2C811" alt="Power BI">

### `$ ls projetos/`

<table>
<tr>
<td width="50%" valign="top">

**[`fintec-project/`](https://github.com/AlyssonCaputti/fintec-project)** · FinFlow<br>
Lakehouse de fundos da CVM em Delta Lake com PySpark. Em construção. Já tem
6,59 milhões de linhas reais na Bronze com MERGE e CDC.<br>
<sub>`PySpark` `Delta Lake` `dbt` `DuckDB` `Airflow`</sub>

</td>
<td width="50%" valign="top">

**[`frota-brasil-pipeline/`](https://github.com/AlyssonCaputti/frota-brasil-pipeline)**<br>
Frota do SENATRAN cruzada com a FIPE. 22,4 milhões de linhas por mês com
PySpark, dbt, Airflow e BigQuery.<br>
<sub>`PySpark` `dbt` `Airflow` `BigQuery` `Parquet`</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[`sap-mysql-etl/`](https://github.com/AlyssonCaputti/sap-mysql-etl)**<br>
ETL para uma origem SAP que muda de formato sem avisar. Contrato de schema e
4 estratégias de carga idempotentes com 257 testes.<br>
<sub>`Python` `MySQL` `pytest`</sub>

</td>
<td width="50%" valign="top">

**[`fieldwise/`](https://github.com/AlyssonCaputti/fieldwise)** · NASA Space Apps 2026<br>
30 anos de clima e solo para decidir a rotação de culturas.<br>
<sub>`Python` `NASA POWER` `Next.js`</sub>

</td>
</tr>
</table>

Também tem o [`sql-agent`](https://github.com/AlyssonCaputti/sql-agent). Pergunta
em português vira SQL e roda só em leitura.

### `$ contato --bora-conversar`

<a href="https://alyssoncaputti.github.io"><img src="https://img.shields.io/badge/Portfólio-161b22?style=for-the-badge&logo=githubpages&logoColor=3fb950" alt="Portfólio"></a>
<a href="https://www.linkedin.com/in/avcaputti"><img src="https://img.shields.io/badge/LinkedIn-161b22?style=for-the-badge&logo=linkedin&logoColor=0A66C2" alt="LinkedIn"></a>
<a href="mailto:alyssoncaputti@gmail.com"><img src="https://img.shields.io/badge/alyssoncaputti@gmail.com-161b22?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="E-mail"></a>
<a href="https://leetcode.com/AlyssonCaputti"><img src="https://img.shields.io/badge/LeetCode-161b22?style=for-the-badge&logo=leetcode&logoColor=FFA116" alt="LeetCode"></a>
