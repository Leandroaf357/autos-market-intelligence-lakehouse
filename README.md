# 🚗 Autos Lakehouse Pipeline — Databricks & Power BI

![Databricks](https://img.shields.io/badge/Databricks-Unity%20Catalog%20%7C%20Lakeflow%20SDP-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-Structured%20Streaming-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-Medallion%20Architecture-003366?style=for-the-badge)
![Power BI](https://img.shields.io/badge/Power%20BI-Business%20Intelligence-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

Pipeline completo de Engenharia de Dados construído no **Databricks** utilizando **Unity Catalog**, **Lakeflow / Delta Live Tables** e **Arquitetura Medalhão** (*Bronze → Silver → Gold*), integrado a um dashboard executivo e interativo no **Power BI** com componentes dinâmicos em **DAX + HTML5/CSS3**.

---

## 🏗️ Arquitetura e Orquestração do Pipeline

Orquestração ponta a ponta executada via Databricks Workflows Serverless (**`job_autos_lakehouse_e2e`**):

![Grafo do Pipeline](assets/pipeline_graph.png)

| Etapa | Task / Camada | Responsabilidade Técnica |
| :--- | :--- | :--- |
| **1. Bronze** | `01_ingest_bronze` | Ingestão bruta do dataset original com metadados de rastreabilidade (`pipeline_autos_lakehouse`). |
| **2. Silver** | `02_clean_silver_quality` | Saneamento, tipagem, remoção de outliers e deduplicação (**357.654 veículos** \| **96,19%** aprovados). |
| **3. Auditoria** | `03_audit_quality_quarantine` | Leitura de *event logs* de qualidade e isolamento de registros inconsistentes em quarentena. |
| **4. Gold** | `04_validate_gold_tables` | Validação de integridade e disponibilização das tabelas analíticas em **Star Schema**. |
| **5. Consumo BI** | `Power BI Semantic Model` | Medidas DAX ponderadas e **Showroom Interativo 3D** customizado em HTML5/CSS3. |

### 📂 Estrutura do Repositório
```text
├── assets/          # Capturas do dashboard, diagrama do pipeline e modelo Star Schema
├── config/          # Arquivos de configuração de parâmetros e ambientes
├── governance/      # Scripts de qualidade, quarentena e validação das camadas (01 a 03)
├── pipeline/        # Notebooks e definições das camadas Bronze, Silver e Gold
├── regras/          # Regras de validação e qualidade de dados (Data Quality)
└── README.md        # Documentação técnica do projeto