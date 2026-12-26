<div align="center">

  <h1>Victor Teles</h1>

  <p>
    <strong>Engenharia de Dados · Análise de Dados · Python e SQL</strong><br>
    Graduando em Ciência da Computação · Uninter
  </p>

  <p>
    <a href="https://victor-teles-portfolio.vercel.app/">
      <img src="https://img.shields.io/badge/Portfólio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfólio" />
    </a>
    <a href="https://www.linkedin.com/in/victor-telesf/">
      <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="mailto:victortf986@gmail.com">
      <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail" />
    </a>
  </p>

</div>

---

### 👨‍💻 Sobre mim

Construo projetos de **Engenharia e Análise de Dados** com **Python, SQL e PostgreSQL**: pipelines que leem e tipam dados públicos, modelos relacionais e análises que respondem a perguntas de negócio.

Hoje trabalho em três frentes: um pipeline com as séries históricas do **INMET**, uma análise financeira completa com dashboard publicado (**Nexus Cloud**) e um laboratório de SQL com fontes públicas reais (**SQL Lab**).

Também desenvolvo **APIs REST em FastAPI**, com **Docker**, testes em **pytest** e integração contínua no **GitHub Actions**.

---

### 🛠️ Stack tecnológica

| Área | Tecnologias |
| :--- | :--- |
| **Linguagens e banco de dados** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| **Análise e exploração** | ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) |
| **APIs e persistência** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) |
| **Ambiente e versionamento** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=astral&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |
| **Testes e integração contínua** | ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |

---

### 🚀 Projetos em destaque

#### 🌦️ [INMET Weather Pipeline](https://github.com/Victor-TelesF/INMET-Weather-Pipeline) · Engenharia de dados

Pipeline para as séries históricas das estações meteorológicas automáticas do **INMET**, dos CSVs originais até o PostgreSQL. **Download, extração, tipagem e gravação em Parquet prontos; regras de qualidade e carga no banco são as próximas etapas.**

- **Extract:** valida nome, estrutura e código da estação, e isola arquivos inválidos sem parar o lote. No ano de 2024, foram **565 arquivos e 4,96 milhões de linhas**.
- **Transform:** unifica os formatos de 2000 a 2024 em um só esquema, com tipos definidos, horário em UTC e ausências (`-9999` ou vazio) convertidas em nulo.
- **Monitoramento:** cada execução registra no log os arquivos aceitos, rejeitados e duplicados.
- Suíte de testes em pytest com dados sintéticos, sem depender de banco ou de arquivos reais.

🔗 [Etapas do pipeline](https://github.com/Victor-TelesF/INMET-Weather-Pipeline#pipeline) · [Código](https://github.com/Victor-TelesF/INMET-Weather-Pipeline/tree/main/src/inmet_weather_pipeline) · [Testes](https://github.com/Victor-TelesF/INMET-Weather-Pipeline/tree/main/tests)

#### 📊 [Nexus Cloud](https://github.com/Victor-TelesF/Nexus-Cloud) · Análise financeira e de negócio

Da contratação ao dinheiro em caixa em uma empresa fictícia de nuvem B2B, com base sintética de **1.000 clientes, 5.000 contratos e 30.000 cobranças**.

- **28 consultas em PostgreSQL** em cinco domínios de negócio, com CTEs e funções de janela.
- **Dashboard em Streamlit** publicado, com seis seções: visão geral, receita, contratações, clientes, risco e operação.
- **O que os dados mostram:** 46,6% da receita vem de Banco de dados, e 15,4% do valor cobrado está em atraso.
- Resultados reproduzíveis, com semente e data-base fixas, manifesto de hashes e 60 testes automatizados.

🔗 [**Abrir o dashboard**](https://nexus-cloud-ykkthgg3bgcgwa4js88hjr.streamlit.app/) · [Consultas SQL](https://github.com/Victor-TelesF/Nexus-Cloud/tree/main/sql/analysis) · [Notebooks](https://github.com/Victor-TelesF/Nexus-Cloud/tree/main/notebooks) · [Resumo executivo](https://github.com/Victor-TelesF/Nexus-Cloud/blob/main/reports/executive_summary.md)

#### 🧪 [SQL Lab](https://github.com/Victor-TelesF/sql-lab) · Prática de SQL com dados reais

Ambiente aberto que sobe um **PostgreSQL 17** no Docker já preenchido, com **mais de 230 desafios de SQL**.

- Fontes públicas como USGS (terremotos), EIA (energia), GHCN (clima) e, na carga completa, **41 milhões de corridas de táxi** de Nova York.
- Oito domínios sintéticos, entre eles comércio, finanças, telemetria e logística.
- Cada fonte tem dicionário de dados, procedência e termos de uso documentados.

🔗 [Como começar](https://github.com/Victor-TelesF/sql-lab#começar) · [Desafios](https://github.com/Victor-TelesF/sql-lab/blob/main/challenges/README.md) · [Catálogo de fontes](https://github.com/Victor-TelesF/sql-lab/blob/main/docs/datasets/README.md)

---

### ⚡ APIs e back-end

- **[API Performance Monitor](https://github.com/Victor-TelesF/api-performance-monitor):** estatísticas e gráficos de latência (percentis, dispersão e possíveis outliers) a partir de medições enviadas. [Swagger](https://api-performance-monitor-0vke.onrender.com/docs)
- **[CotaFlow API](https://github.com/Victor-TelesF/CotaFlow-API):** compras, vendas e avaliação de carteiras de ações e FIIs, com JWT e cotações da brapi. [Swagger](https://cotaflow-api.onrender.com/docs) · [Frontend](https://cota-flow-web.vercel.app)
- **[FinTrack API](https://github.com/Victor-TelesF/FinTrack):** rentabilidade de renda fixa, ações, FIIs e cripto em uma única carteira. [Swagger](https://fintrack-ye2t.onrender.com/docs)
- **[server-lab](https://github.com/Victor-TelesF/server-lab):** exercícios de Python e back-end envolvendo similaridade por cosseno, heurísticas de rotas e simulação de movimento de projéteis.

---

<div align="center">
  <p><strong>Vamos conversar sobre dados e tecnologia?</strong><br>
  Entre em contato pelo <a href="https://www.linkedin.com/in/victor-telesf/">LinkedIn</a> ou por <a href="mailto:victortf986@gmail.com">e-mail</a>.</p>
</div>
