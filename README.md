# Oi, eu sou o Alysson 👋

Sou engenheiro de dados em Curitiba e construo pipelines de ponta a ponta que
rodam em produção.

Hoje cuido de um hub que construí do zero. Ele junta 6 fontes do **SAP Business
One** a APIs e planilhas em mais de 30 tabelas orquestradas no **Airflow**. Esse
hub alimenta 14 painéis na **Azure** e o agente de IA de um parceiro.

Gosto de dado em que dá para confiar. Contrato na entrada e teste antes da carga.
Publicação atômica para ninguém ler tabela pela metade. Reprocessar não duplica.

Meu foco é system design e dado que chega na hora certa com o número certo.

<table>
<tr>
<td valign="top" width="50%">

**Algumas coisas que eu fiz**

- 6 fontes num **MySQL** orquestradas no **Airflow** com Docker
- warehouse em Bronze, Silver e Gold com **dbt** e star schema Kimball
- **14 painéis** com login e RBAC na **Azure**
- carga do faturamento de **140 s para 76 s** com 47x menos memória
- **R$ 84 mil por ano** a menos ao internalizar a consultoria de dados
- **dado pronto às 8h** com log de cada execução e alerta na falha

</td>
<td valign="top" width="50%">

**Stack**

| | |
|---|---|
| **Linguagens** | Python, SQL |
| **Orquestração** | Apache Airflow, dbt Core |
| **Bancos e formatos** | MySQL, PostgreSQL, DuckDB, Parquet, PyArrow |
| **Cloud e infra** | Azure, GCP (BigQuery), Docker, GitHub Actions, Linux |
| **Integração** | SAP Business One, APIs REST, FastAPI |
| **Projetos pessoais** | PySpark, Delta Lake, BigQuery |
| **Também uso** | Power BI |

</td>
</tr>
</table>

---

## Projetos

- **[FinFlow](https://github.com/AlyssonCaputti/fintec-project)** · lakehouse
  de fundos da CVM em Delta Lake com PySpark. Em construção. Já tem 6,59
  milhões de linhas reais na Bronze com MERGE e CDC
- **[frota-brasil-pipeline](https://github.com/AlyssonCaputti/frota-brasil-pipeline)** ·
  frota do SENATRAN cruzada com a FIPE. 22,4 milhões de linhas por mês com
  PySpark, dbt, Airflow e BigQuery
- **[sap-mysql-etl](https://github.com/AlyssonCaputti/sap-mysql-etl)** · ETL
  para uma origem SAP que muda de formato sem avisar. Contrato de schema e 4
  estratégias de carga idempotentes com 257 testes
- **[FIELDWISE](https://github.com/AlyssonCaputti/fieldwise)** · NASA Space
  Apps Challenge 2026. 30 anos de clima e solo para decidir a rotação de
  culturas

Também tem o [sql-agent](https://github.com/AlyssonCaputti/sql-agent). Pergunta
em português vira SQL e roda só em leitura.

---

**Bora conversar?**
[Portfólio](https://alyssoncaputti.github.io) ·
[LinkedIn](https://www.linkedin.com/in/avcaputti) ·
[alyssoncaputti@gmail.com](mailto:alyssoncaputti@gmail.com) ·
[LeetCode](https://leetcode.com/AlyssonCaputti)
