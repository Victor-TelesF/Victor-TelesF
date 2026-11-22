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

Construo projetos que conectam **dados brutos a perguntas de negócio**. Meu foco é **Engenharia e Análise de Dados**, combinando **Python, SQL e PostgreSQL** para extrair informações, estruturar bases relacionais e desenvolver análises sobre receita, operações e séries meteorológicas.

Da leitura de arquivos do **INMET** à análise de contratos e recebimentos no **Nexus-Cloud**, trabalho com problemas concretos: preservar a origem dos dados, representar regras de negócio e transformar consultas em informações que possam ser interpretadas e verificadas.

Complemento essa base com **APIs REST em FastAPI**, ambientes com **Docker** e testes automatizados com **pytest e GitHub Actions** — ferramentas que aplico na validação, persistência e disponibilização de dados.

---

### 🛠️ Stack tecnológica

| Área | Tecnologias |
| :--- | :--- |
| **Linguagens e banco de dados** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| **Análise e exploração** | ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square) |
| **APIs e persistência** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) |
| **Ambiente e versionamento** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=astral&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |
| **Testes e integração contínua** | ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |

---

### 🚀 Projetos em destaque

#### 📊 [Nexus-Cloud](https://github.com/Victor-TelesF/Nexus-Cloud) · Inteligência de dados e análise financeira

**Da contratação ao dinheiro em caixa:** análise da operação de uma empresa fictícia de infraestrutura em nuvem B2B, com uma base sintética de **1.000 clientes e 5.000 contratos**.

- Modelo relacional em PostgreSQL com clientes, serviços, contratos, cobranças e servidores, utilizando chaves, restrições e tipos monetários decimais.
- **25 relatórios SQL**, com CTEs, funções de janela e agregações para investigar receita recebida, inadimplência, concentração de clientes e evolução mensal.
- Resultados exportados em CSV e exploração em notebooks com pandas e Matplotlib.
- Notebooks de diagnóstico comercial e receita em andamento; o painel Streamlit possui a página inicial, com indicadores ainda previstos.

🔗 [Modelo de dados](https://github.com/Victor-TelesF/Nexus-Cloud/blob/main/sql/models/model.sql) · [Consultas SQL](https://github.com/Victor-TelesF/Nexus-Cloud/tree/main/sql/analysis) · [Resultados](https://github.com/Victor-TelesF/Nexus-Cloud/tree/main/reports) · [Notebooks](https://github.com/Victor-TelesF/Nexus-Cloud/tree/main/notebooks)

#### 🌦️ [ClimateLab](https://github.com/Victor-TelesF/ClimateLab) · Engenharia de dados meteorológicos

**A análise começa na qualidade da leitura.** Laboratório de engenharia e análise de dados das estações automáticas do **INMET**, com foco atual na extração e preservação dos registros de origem.

- Descoberta e leitura de CSVs anuais, separando metadados, cabeçalho e observações.
- Preservação das medições como texto, incluindo zeros, campos vazios e sentinelas, para tratamento posterior.
- Leitura em lote com avisos para arquivos inválidos e continuidade para os próximos arquivos.
- Testes com pytest e CSVs sintéticos para exercitar formatos, contratos de leitura e cenários de erro.

**Próximas etapas:** tratar datas, sentinelas e lacunas; preparar as séries para investigar extremos térmicos e períodos secos.

🔗 [Arquitetura](https://github.com/Victor-TelesF/ClimateLab/blob/main/docs/arquitetura.md) · [Cenários e limites dos testes](https://github.com/Victor-TelesF/ClimateLab/blob/main/tests/README.md)

#### 📈 [API Performance Monitor](https://github.com/Victor-TelesF/api-performance-monitor) · Estatística aplicada a dados de latência

**Além da média:** uma API para explorar a distribuição dos tempos de resposta, identificar dispersão e investigar possíveis valores atípicos em datasets enviados pelo usuário.

- Persistência dos datasets em PostgreSQL e validação das medições.
- Cálculo de percentis, variância, desvio padrão e identificação de possíveis outliers pelo intervalo interquartil.
- Geração de histogramas, boxplots e outras visualizações em PNG com NumPy e Matplotlib.

A coleta automática de APIs externas está prevista como evolução do projeto.

🔗 [Documentação](https://github.com/Victor-TelesF/api-performance-monitor/tree/main/docs)

---

### ⚡ Back-end e APIs de suporte

- **[FinTrack API](https://github.com/Victor-TelesF/FinTrack):** modelagem de ativos, operações e posições de investimento, com FastAPI, PostgreSQL, Docker e testes automatizados no GitHub Actions.
- **[CotaFlow API](https://github.com/Victor-TelesF/CotaFlow-API):** registro de compras e vendas de ações e FIIs, autenticação JWT e avaliação de carteiras com cotações da brapi, sujeitas a cache e atraso.
- **[server-lab](https://github.com/Victor-TelesF/server-lab):** exercícios de Python e back-end envolvendo similaridade por cosseno, heurísticas de rotas e simulação de movimento de projéteis.

---

<div align="center">
  <p><strong>Vamos conversar sobre dados e tecnologia?</strong><br>
  Entre em contato pelo <a href="https://www.linkedin.com/in/victor-telesf/">LinkedIn</a> ou por <a href="mailto:victortf986@gmail.com">e-mail</a>.</p>
</div>
