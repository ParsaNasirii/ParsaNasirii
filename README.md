<h1 align="center">Hi, I'm Parsa Nasiri</h1>

<p align="center">
  <strong>Data Analyst · Data Engineering &amp; Backend Development</strong><br>
  Applied Mathematics &amp; Computer Science at Amirkabir University of Technology · Tehran, Iran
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

I work where **data analysis, data engineering, and backend development** meet.
With a background in applied mathematics and computer science, I like problems
that need both sides: rigorous analysis to find what's really going on in the
data, and solid engineering to build systems that keep producing trustworthy
answers — streaming pipelines, batch analytics, APIs, and dashboards.

Right now I'm especially interested in **aviation and fare-pricing data**:
comparing prices across sources, tracking how they move over time, and
separating genuine anomalies from noise.

- 🎓 Applied Mathematics &amp; Computer Science undergraduate at **Amirkabir University of Technology**
- 📊 Focused on **data analysis** — pricing, anomaly detection, and decision-ready reporting
- 🌊 Experienced with **streaming and batch data platforms** built on Kafka and Spark
- 🧑‍🏫 Teaching assistant for Advanced Programming; I care about clear, maintainable code

## What I work on

| Data Analysis | Data Engineering | Backend & DevOps |
| --- | --- | --- |
| Fare and pricing analysis, anomaly detection, exploratory analysis, dashboards | Lambda-style architectures, stream ingestion, Parquet archives, backfill & recovery | REST APIs, event-driven services, containerized deployment, observability |

## Featured projects

### ✈️ [Airfare Monitor](https://github.com/ParsaNasirii/airfare-monitor)
Compares airfare listings across agencies for the same flight, explores how
prices move with time to departure, and flags unusual offers. Quotes for the
same schedule and cabin are matched within a 60-minute window, fares at least
30% above the lowest competing quote are flagged, and an IQR rule on log
prices separates outliers by route and cabin. Across 1,050 listings, the
analysis showed most flagged gaps came from unusually *low* reference fares —
a reminder to check which side of a comparison is actually strange. Ships
with a Streamlit dashboard, a CLI, and a written analysis of the method and
its limits.

`Python` · `pandas` · `Streamlit` · `Plotly` · `Anomaly Detection`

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

## Background

- **Data &amp; DevOps engineering** — streaming ingestion with Kafka and Schema
  Registry, batch processing and recovery with Spark, HDFS, and Parquet, and
  deployment and observability with Kubernetes, Helm, Ansible, Jenkins,
  Prometheus, and Grafana
- **Backend development** — team-based web projects with Python/Django and
  Java/Spring, from server-side logic and APIs to frontend integration
- **Product-minded** — experience shaping products as well as building them,
  which keeps my analysis tied to the decision it is meant to support
- **Teaching** — teaching assistant for Advanced Programming, helping students
  with problem solving and code quality

Also explored: rule-based automated trading, origin–destination matrix
estimation and fleet-routing optimization, rate-limiter strategies
(token bucket, leaky bucket, fixed/sliding window), and exploratory analysis
of the Titanic dataset.

## Tech stack

**Data analysis**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)

**Data engineering**

![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![StarRocks](https://img.shields.io/badge/StarRocks-0891B2?style=for-the-badge)
![HDFS](https://img.shields.io/badge/HDFS-FFCA28?style=for-the-badge&logo=apachehadoop&logoColor=black)
![Apache Avro](https://img.shields.io/badge/Avro-ED1C24?style=for-the-badge&logo=apacheavro&logoColor=white)

**Backend**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=white)

**Infrastructure &amp; observability**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

<p align="center">
  Open to conversations about data analysis, pricing and aviation data, and
  the engineering that makes analysis trustworthy.<br>
  <a href="https://www.linkedin.com/in/parsanasiri">LinkedIn</a> ·
  <a href="mailto:parsa.nasiri514@gmail.com">parsa.nasiri514@gmail.com</a>
</p>
