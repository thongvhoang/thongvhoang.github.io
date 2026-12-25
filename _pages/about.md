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

Today that mostly means analytics engineering and BI, and more recently working with my team to put AI agents to work on top of that data. Before that I built data systems at production scale, and I started out in a university research lab working on computer vision.

<!-- TODO (task tracker): name the AI agent use case(s) and your own role once confirmed. -->

What I do
======
- **Analytics engineering & BI:** data warehouse architecture & modeling (Medallion layers, Kimball dimensional models), built as incremental, tested and version-controlled pipelines on BigQuery with Dataform. Executive and operational dashboards on top, with one agreed definition per KPI.
- **Data engineering:** pipelines and lakehouse work with Airflow, Spark, Databricks and ClickHouse, including a merchant personalisation system.
- **Machine learning:** turning images and documents into usable data. On-phone QR code detection (small-object detection, TensorFlow Lite / Edge TPU) and an MVP extracting key fields from Vietnamese documents (EasyOCR, CRF-based NER).

Currently
======
I'm a **Data Analyst at Pizza4Ps**. I own key business data domains (documentation, lineage, metric consistency), led our move from ad-hoc SQL to Dataform-managed pipelines, and mentor junior analysts. I'm also part of the team rolling out AI agents across the company.

Selected work
======
- **Analytics pipeline modernisation, Pizza4Ps.** Reporting now runs on tested, version-controlled models instead of ad-hoc SQL, after moving it to Dataform on BigQuery with a layered data warehouse architecture and dimensional modeling (Medallion: Staging / ODS / Data Mart; Kimball facts and dimensions), SCD logic and data-quality checks.
- **KPI standardisation & dashboards, Pizza4Ps.** Leadership and operations work from one agreed definition per KPI, delivered through executive and operational dashboards in Apache Superset.
- **On-device QR code detection, Spring Knowledge.** Small QR codes detected directly on the phone, using a small-object detector deployed on Android via TensorFlow Lite / Edge TPU.

<!-- TODO (task tracker): add "AI agents for <use case>, Pizza4Ps (in progress)" with your role, stack, evaluation and results once available. -->

Background
======
I hold a **B.S. in Data Science** from the University of Information Technology, VNU-HCM. During my studies I was a research assistant at the Information Systems Laboratory, working on optical camera communication and computer vision for vehicles. That work led to four peer-reviewed papers, listed on the [Publications](/publications/) page.

Open-source bug reports
======
- [open-mmlab/mmocr](https://github.com/open-mmlab/mmocr): Reported an IndexError when training FCENet on a custom dataset ([#614](https://github.com/open-mmlab/mmocr/issues/614)), fixed by the maintainers in [#660](https://github.com/open-mmlab/mmocr/pull/660).

More
======
- [CV](/cv/) for my education and experience
- [Portfolio](/portfolio/) for research and earlier projects
- [GitHub](https://github.com/thongvhoang) and [LinkedIn](https://www.linkedin.com/in/thongvhoang2161) to connect
