# Hi, I'm Manas Nikte

**Software, data, and AI engineer. I build the systems, and read what they say.**

Boston, MA · MS Business Analytics, Northeastern University (Dec 2026) · BE Computer Engineering, University of Mumbai<br>
Open to full-time software, data, and AI engineering roles from February 2027, anywhere in the US.<br>
F-1 OPT with the STEM extension: no sponsorship needed to start.

[![Portfolio](https://img.shields.io/badge/Portfolio-manasnikte.netlify.app-00C7B7?style=flat-square&logo=netlify&logoColor=white)](https://manasnikte.netlify.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-manasnikte-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/manasnikte)
[![Email](https://img.shields.io/badge/Email-nikte.m@northeastern.edu-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:nikte.m@northeastern.edu)

---

### What I do

I build software end to end: the web apps and APIs people use, the data pipelines behind them, and the AI and ML systems on top. For three years I built, shipped, and maintained web apps for paying clients, from the first requirements call to post-launch support. After that I built AWS data infrastructure as a data engineer. Today most of my work is LLM applications, agents, and applied ML.

### Featured projects

| Project | What it is | Built with |
|---|---|---|
| **[Job Autopilot](https://github.com/ManasNikte/job-autopilot)** | Local AI job pipeline: sweeps ~160K postings from ~4,000 boards in ~4 minutes, filters with rules before any model call, screens with schema-validated Claude verdicts, and renders tailored PDFs. A person presses Submit. | Python, Flask, SQLite, Claude API, Chrome MV3 |
| **[InterviewMax](https://github.com/ManasNikte/interviewmax)** · [live](https://manasnikte.github.io/interviewmax/) | Interview prep across 7 subjects: 140 lessons, each with a narrated 3D video, exercises, an assignment, and a LeetCode-style problem with hidden tests. | JavaScript, three.js, Pyodide, sql.js |
| **[Computer-Use Automation](https://github.com/ManasNikte/computer-use-automation-system)** | An LLM learns a legacy UI once; production replays a versioned capability with no model in the loop, and a human can take over the live session. 97 tests. | Python, Playwright, LLM APIs |
| **[corn-nir-drift](https://github.com/ManasNikte/corn-nir-drift)** | Tested Python package for spectral ML: PLS from scratch vs a PyTorch CNN, drift detection with 0% false alarms, and calibration transfer. | Python, PyTorch, scikit-learn |
| **[NYC Taxi Lakehouse](https://github.com/ManasNikte/nyc-taxi-lakehouse-databricks)** | Bronze/silver/gold Lakehouse over 9.5M+ trips as a scheduled Databricks Workflow, with Delta time travel used to prove a real data fix. | Databricks, PySpark, Delta Lake |
| **[Streaming Order Pipeline](https://github.com/ManasNikte/streaming-order-pipeline)** | Producer → Kafka-API broker → validating consumer → DuckDB, with a dead-letter table and a live dashboard. | Redpanda, Python, DuckDB, Docker |
| **[Olist Analytics](https://github.com/ManasNikte/olist-dbt-snowflake-analytics)** | dbt on Snowflake: 9 raw tables modeled into a star schema with 33 passing data tests. | dbt, Snowflake, SQL |
| **[Portfolio Genie](https://github.com/ManasNikte/portfolio-rag-chatbot)** · [live](https://manasportfolio.streamlit.app/) | RAG chatbot over my project READMEs, with function calling and cited sources. | LangChain, Chroma, Llama 3.3 |

More in my [portfolio](https://manasnikte.netlify.app), including Heat Ledger, my MS capstone for an industry partner (private repository, client data under NDA).

### How I do it

- **Cheap checks first.** Rules and validation run before a model, or a person, is ever needed.
- **Measure instead of assuming.** Ablations, tests, and timing logs make the call. One ablation showed the textbook preprocessing recipe more than doubled the error.
- **Structured and testable.** LLM output comes back as validated JSON, results follow typed contracts, and the code ships with real test suites.
- **People decide what matters.** Irreversible steps wait for human approval, and every system reports its status honestly.

### Experience

- **Graduate Teaching Assistant**, Northeastern University (Sep 2025 – Dec 2026): supported 101 online students in Introduction to Business Analytics
- **Data Engineer**, NM Infocom (Jan 2025 – Aug 2025): built AWS data infrastructure that merged 50+ sources and cut a 3-day processing cycle to under 10 minutes
- **Full Stack Developer**, WitJab Technologies (Jan 2022 – Dec 2024): shipped 12+ production web apps for 15+ paying clients; one client liked its CRM enough to hire me onto its data team

### Recognition

- Published "OvaCare in Machine Learning" at the ICTMT-25 International Conference (Apr 2025)
- First Prize, Nirmaan National Hackathon (Feb 2023)
- President, Coding Club (Sep 2023 – Apr 2024)

---

### Tech stack

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**Backend & Web**
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![three.js](https://img.shields.io/badge/three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Chrome Extensions](https://img.shields.io/badge/Chrome_Extensions-4285F4?style=flat-square&logo=googlechrome&logoColor=white)

**AI & ML**
![Claude](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=flat-square)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

**Data & Cloud**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Apache Spark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka_API_(Redpanda)-231F20?style=flat-square&logo=apachekafka&logoColor=white)

**Databases**
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)

**Tools**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)
