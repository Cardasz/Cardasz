<h1 align="center">
  Gabriel Cardoso de Moraes
</h1>

<p align="center">
  <b>Analista de BI Júnior · Automação de Dados (ETL/ELT) · Analytics Operacional</b><br>
  Transformando dados logísticos e operacionais em pipelines automatizados, modelos dimensionais e dashboards orientados à decisão.
</p>

<p align="center">
  <a href="#sobre">Sobre</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#tecnologias-e-ferramentas">Tecnologias</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#projetos-em-destaque">Projetos</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#detalhamento-dos-projetos">Detalhamento</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#competências-consolidadas">Competências</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#contato">Contato</a>
</p>

---

## Sobre

Analista de BI Júnior na **Transpanorama Transportes (Grupo G10)**, com atuação voltada a dados de logística e transporte rodoviário, e graduando em **Tecnologia em Ciência de Dados na UNINTER**.

Este perfil reúne soluções práticas de **Business Intelligence, automação de pipelines de dados (ETL/ELT), análise estatística e Machine Learning aplicado**. O foco dos projetos é substituir rotinas manuais por entregas reprodutíveis — combinando modelagem dimensional (Kimball), testes automatizados, CI/CD e governança de privacidade (*dados sintéticos, data masking e isolamento de credenciais*).

---

## Tecnologias e Ferramentas

<p align="center">
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" title="Power BI">
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" title="SQL Server">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" title="MySQL">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" title="Python">
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" title="Pandas">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" title="scikit-learn">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow" title="TensorFlow">
  <img src="https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white" alt="Microsoft Excel" title="Microsoft Excel">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" title="TypeScript">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" title="React">
  <img src="https://img.shields.io/badge/Git-E44C30?style=for-the-badge&logo=git&logoColor=white" alt="Git" title="Git">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" title="GitHub Actions">
</p>

---

## Projetos em Destaque

| # | Projeto | Foco e Recursos Principais | Stack Principal | Acesso |
| :-: | :--- | :--- | :--- | :---: |
| **01** | **Fleet Ops Dashboard** | Aplicação web modular para gestão de frota rodoviária (650 veículos sintéticos, zero PII), com regras em funções puras, testes e CI/CD. | TypeScript, React, Vite, Vitest, GitHub Actions | [Repo](https://github.com/Cardasz/fleet-ops-dashboard) · [Demo](https://cardasz.github.io/fleet-ops-dashboard/) |
| **02** | **Power BI ETL Pipeline** | Pipeline ponta a ponta em Python para automação de extração, transformação e carga de bases corporativas no Power BI. | Python, Pandas, Selenium, Requests, OpenPyXL | [Repo](https://github.com/Cardasz/powerbi_etl) |
| **03** | **Operational Stability Analysis** | Motor estatístico para classificação de estabilidade de máquinas em 3 níveis de risco via Coeficiente de Variação (CV) e variância. | Python, Pandas, NumPy, Matplotlib, pytest | [Repo](https://github.com/Cardasz/operational-stability-analysis) |
| **04** | **Portfólio de Projetos DIO** | Hub documentado reunindo 7 projetos de Power BI (Kimball/DAX), detecção de fraudes com SHAP, Transfer Learning (98,81%) e Agentes de IA. | Power BI, DAX, Python, scikit-learn, SHAP, TensorFlow | [Repo](https://github.com/Cardasz/dio-desafios) |

---

## Detalhamento dos Projetos

### Fleet Ops Dashboard (`fleet-ops-dashboard`)

Aplicação analítica de gestão de frota rodoviária reestruturada de um protótipo em arquivo único para uma arquitetura modular tipada, publicada automaticamente via GitHub Pages.

- **Destaques:**
  - Base sintética de **650 veículos** sem exposição de dados corporativos ou pessoais (zero PII).
  - Regras de negócio isoladas em funções puras, padronização com `Oxlint` e cobertura de testes automatizados com `Vitest`.
  - Fluxo contínuo de validação e deploy automatizado configurado em **GitHub Actions**.
- [Acessar repositório](https://github.com/Cardasz/fleet-ops-dashboard) · [Abrir demonstração ao vivo](https://cardasz.github.io/fleet-ops-dashboard/)

### Power BI ETL Pipeline (`powerbi_etl`)

Automação em Python voltada a eliminar coletas e tratamentos manuais de planilhas em rotinas corporativas de Business Intelligence, alimentando diretamente o fluxo do Power BI.

- **Destaques:**
  - Extração, higienização e preparação automatizada com `Pandas`, `Selenium`, `Requests` e `OpenPyXL`.
  - Isolamento estrito de credenciais e parâmetros sensíveis via variáveis de ambiente (`.env.example`).
  - Impacto operacional: [INSERIR MÉTRICA — EX.: REDUÇÃO DE X HORAS/SEMANA EM PREPARAÇÃO MANUAL].
- [Acessar repositório](https://github.com/Cardasz/powerbi_etl)

### Operational Stability Analysis (`operational-stability-analysis`)

Ferramenta de análise estatística aplicada à confiabilidade operacional, convertendo séries de desempenho em faixas objetivas de risco para apoio à decisão.

- **Destaques:**
  - Cálculo automatizado de média, variância amostral, desvio-padrão e **Coeficiente de Variação (CV)**.
  - Classificação de estabilidade em **3 níveis de risco** com visualização em `Matplotlib`.
  - Validação da lógica estatística assegurada por suíte de testes unitários em `pytest`.
- [Acessar repositório](https://github.com/Cardasz/operational-stability-analysis)

### Portfólio de Projetos e Desafios (`dio-desafios`)

Repositório central com documentação modular por trilha, reunindo entregas técnicas de Business Intelligence, Machine Learning, Agentes de IA e Análise de Dados.

- **Destaques:**
  - **Formação Power BI Analyst (7 projetos):** ETL em camadas no Power Query (`Staging`, `Dimensões`, `Fatos`), modelagem dimensional (*Star Schema* / Kimball), DAX, DBML e recursos avançados de *Analytics* (*Clusters*, *Outliers*, *Play Axis*, *Waterfall* e Sankey).
  - **Agentes de IA e Detecção de Anomalias:** pipeline de detecção de fraudes em 284.807 transações (0,17% de fraudes) com atributos temporais causais, prevenção de *data leakage* via `ImbPipeline`, ajuste de limiar (`0.5` vs. `0.3`) e explicabilidade com **SHAP** ([INSERIR PR-AUC / RECALL]), além de especificação de agente de atendimento com guardrails de privacidade.
  - **Machine Learning e Visão Computacional:** classificação de 23.422 imagens com **MobileNetV2** (*Transfer Learning* + *Fine-Tuning*) atingindo **98,81% de acurácia** em teste, e redução de dimensionalidade de imagens implementada em Python puro (sem dependências externas).
  - **Excel, IA e Dashboards Web:** painel interativo *Porsche Sales Intelligence* em arquivo único (`HTML/CSS/JS` + SVG nativo) com *cross-filtering* em 5 dimensões e *data masking*, publicado no GitHub Pages.
- [Acessar repositório](https://github.com/Cardasz/dio-desafios)

---

## Competências Consolidadas

- **Business Intelligence e Modelagem:** Microsoft Power BI, Power Query (M), DAX, Modelagem Dimensional (*Star Schema* / Kimball), DBML, *Data Storytelling*, UI/UX para dashboards e Microsoft Excel.
- **Automação e Engenharia de Dados:** SQL (SQL Server, MySQL), Python (`pandas`, `numpy`, `selenium`, `requests`, `openpyxl`) e estruturação de pipelines ETL/ELT.
- **Machine Learning e Estatística Aplicada:** `scikit-learn`, `XGBoost`, `LightGBM`, `SHAP`, `TensorFlow`/`Keras`, detecção de anomalias em bases desbalanceadas, *Transfer Learning* e análise de variabilidade operacional.
- **Engenharia de Software e Qualidade:** TypeScript, React, Git, GitHub Actions (CI/CD), testes automatizados (`pytest`, `Vitest`, `unittest`) e documentação técnica modular.
- **Governança e Privacidade de Dados:** geração de datasets sintéticos, *data masking*, prevenção de *data leakage* e gestão segura de credenciais via variáveis de ambiente.

---

## Contato

Aberto a conexões técnicas e discussões sobre **Business Intelligence, Analytics Operacional, Automação de Dados e Engenharia de Analytics**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gabriel-cardoso-de-moraes-9129451a7/)
[![Email](https://img.shields.io/badge/Email-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:gabriel_cardoso_moraes@hotmail.com)
[![Demo Fleet Ops](https://img.shields.io/badge/Demo_ao_Vivo-Fleet_Ops-100000?style=for-the-badge&logo=githubpages&logoColor=white)](https://cardasz.github.io/fleet-ops-dashboard/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Cardasz)
