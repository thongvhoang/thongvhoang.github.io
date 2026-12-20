---
permalink: /
title: "About me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

Hi, I'm **Hoang-Thong Vo** (Thong Vo). I work on the whole path from raw data to decisions: modeling and testing the data, defining the metrics, and building the dashboards and models that people actually trust and use.

Today that mostly means analytics engineering and BI, and more recently working with my team to put AI agents to work on top of that data. Before that I built recommendation and data systems at production scale, and I started out in a university research lab working on computer vision.

<!-- TODO (task tracker): name the AI agent use case(s) and your own role once confirmed. -->

What I do
======
- **Analytics engineering & BI:** layered (Medallion) and dimensional (Kimball) data models, built as incremental, tested and version-controlled pipelines on BigQuery with Dataform. Executive and operational dashboards on top, with one agreed definition per KPI.
- **Data engineering:** pipelines and lakehouse work with Airflow, Spark, Databricks and ClickHouse, including a merchant personalisation system handling 10M+ records.
- **Machine learning:** recommendation systems (a hybrid recommender serving 3M+ users), computer vision (an on-device QR code detector with over 90% mAP) and document understanding, taken from prototype to production.

Currently
======
I'm a **Data Analyst at Pizza4Ps**. I own key business data domains (documentation, lineage, metric consistency), led our move from ad-hoc SQL to Dataform-managed pipelines, and mentor junior analysts. I'm also part of the team rolling out AI agents across the company.

Selected work
======
- **Analytics pipeline modernisation, Pizza4Ps.** Moved reporting from ad-hoc SQL to Dataform-managed models on BigQuery, with Medallion layers (Staging / ODS / Data Mart), Kimball facts and dimensions, SCD logic and data-quality checks.
  <!-- TODO: add verifiable scope/results, e.g. number of models, refresh time before/after, data incidents, dashboards or users served. Do not estimate. -->
- **KPI standardisation & dashboards, Pizza4Ps.** Executive and operational dashboards in Apache Superset, built on shared KPI definitions used by leadership and operations.
  <!-- TODO: number of KPIs standardised, teams using them. -->
- **Hybrid recommender, VUI.** Collaborative filtering combined with content-based recommendations for a user base of over 3 million, on a data platform built with Airflow, Spark, MongoDB and Google Cloud.
- **On-device QR code detection, Spring Knowledge.** A small-object detector with over 90% mAP, deployed on Android with TensorFlow Lite / Edge TPU.

<!-- TODO (task tracker): add "AI agents for <use case>, Pizza4Ps (in progress)" with your role, stack, evaluation and results once available. -->

Background
======
I hold a **B.S. in Data Science** from the University of Information Technology, VNU-HCM. During my studies I was a research assistant at the Information Systems Laboratory, working on optical camera communication and computer vision for vehicles. That work led to four peer-reviewed papers, listed on the [Publications](/publications/) page.

More
======
- [CV](/cv/) for my education and experience
- [Portfolio](/portfolio/) for research and earlier projects
- [GitHub](https://github.com/thongvhoang) and [LinkedIn](https://www.linkedin.com/in/thongvhoang2161) to connect
