<h1 align="center">Hi, I'm Parsa Nasiri</h1>

<p align="center">
  <strong>Software Engineer · Data Engineering &amp; Distributed Systems</strong><br>
  B.Sc. student at Amirkabir University of Technology · Tehran, Iran
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/parsanasiri">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="mailto:parsa.nasiri514@gmail.com">
    <img src="https://img.shields.io/badge/Email-Get_in_touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
</p>

---

## About me

I build systems that **move, store, and analyze data at scale** — from real-time
event streaming and log monitoring to batch analytics over archived datasets.
My recent work sits at the intersection of backend engineering and data
infrastructure: designing pipelines that stay reliable when data is messy,
late, or malformed, and exposing the results through clean APIs and dashboards.

- 🎓 B.Sc. student at **Amirkabir University of Technology**
- 🔭 Currently focused on **distributed data platforms** and stream processing
- 🛠️ Most at home with **Java, Kafka, and the tools around them**
- 📊 Also interested in data analysis and turning raw records into decisions

## What I work on

| Streaming & Backend | Data Platforms | Analytics |
| --- | --- | --- |
| Event-driven services, real-time rule evaluation, REST APIs | Lambda-style architectures, Parquet archives, backfill & recovery | Price and traffic analysis, anomaly detection, dashboards |

## Featured projects

### 🌊 [Pana Big Data](https://github.com/ParsaNasirii/pana-big-data)
A distributed data platform for network-traffic analytics. NetFlow records are
consumed from Kafka as Avro events, made queryable in StarRocks on the live
path, archived as Parquet on HDFS, and aggregated with Spark on the batch
path — with a backfill job to restore archived windows. Deployed with Helm
and Ansible, observed with Prometheus and Grafana.

`Java` · `Kafka` · `Spark` · `StarRocks` · `HDFS` · `Kubernetes` · `Helm` · `Ansible`

### 📡 [Log Monitoring System](https://github.com/ParsaNasirii/log-monitoring-system)
A high-throughput log monitoring and alerting system built on core Java —
no heavy frameworks. Kafka decouples ingestion from real-time anomaly-rule
evaluation, malformed messages are routed to a dead-letter queue instead of
blocking the pipeline, and alerts are stored in PostgreSQL and served through
a REST API with Swagger UI.

`Java 17` · `Kafka` · `PostgreSQL` · `Docker Compose` · `OpenAPI`

### ✈️ [Airfare Monitor](https://github.com/ParsaNasirii/airfare-monitor)
Compares airfare listings across agencies for the same flight, explores how
prices move with time to departure, and flags unusual offers using IQR-based
outlier detection on log prices. Ships with a Streamlit dashboard, a CLI, and
a written analysis of the method and its limits.

`Python` · `pandas` · `Streamlit` · `Plotly` · `Anomaly Detection`

## Tech stack

**Languages**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)

**Data & streaming**

![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![StarRocks](https://img.shields.io/badge/StarRocks-0891B2?style=for-the-badge)
![HDFS](https://img.shields.io/badge/HDFS-FFCA28?style=for-the-badge&logo=apachehadoop&logoColor=black)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

**Backend & storage**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

**Infrastructure & observability**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

<p align="center">
  Open to conversations about data engineering, distributed systems, and
  interesting problems in between.<br>
  <a href="https://www.linkedin.com/in/parsanasiri">LinkedIn</a> ·
  <a href="mailto:parsa.nasiri514@gmail.com">parsa.nasiri514@gmail.com</a>
</p>
