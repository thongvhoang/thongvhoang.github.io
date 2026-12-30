---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* **B.S. in Data Science**, University of Information Technology, VNU-HCM, 2018 – 2022
  * GPA: 3.5 / 4
  * Thesis: *An LED Detection Method Based on Deep Learning in Vehicle Optical Camera Communication* (grade 9.3 / 10)

Work experience
======
* **Data Analyst**, Pizza4Ps — Jun 2024 – Present
  * Cover multiple roles in the data team, taking data all the way from raw sources to business decisions; completed nearly 400 data requests and projects, serving teams across the business (Operations, Delivery, Marketing, Finance, Product, Supply Chain, FMCG).
  * **Build the foundation:** Worked with the team to migrate existing SQL pipelines to Dataform on BigQuery, built most of the new pipelines, and design the layered data models (Medallion: Staging / ODS / Data Mart; Kimball facts and dimensions, SCD, incremental builds) that reporting builds on.
  * **Keep it trusted:** On that foundation, act as data owner for key business domains, responsible for data quality (validation, deduplication, source-to-dashboard reconciliation), metric consistency, documentation, and lineage.
  * **Turn it into decisions:** Use this trusted data to standardize core KPIs and own the executive and operational dashboards (Apache Superset: sales, delivery, kitchen, loyalty, guest feedback) that leadership and operations rely on.
  * **Extend it with AI (2026):** Go beyond dashboards by building AI data agents with the team (sales, guest feedback, loyalty), so business users can query the same data in plain language, and developing a customer feedback solution (sentiment, topic, severity) that adds the guest's voice to the numbers.
  * **Connect it to people:** Throughout, work directly with senior stakeholders from these teams to turn their questions into data solutions, and mentor junior analysts (SQL best practices, data modeling, analytical thinking) to work to the same standards.

* **Business Intelligence Analyst**, Liberty Technology (subsidiary of Khai Hoan Holdings) — Sep 2023 – May 2024
  * Proposed a data lakehouse to consolidate data from multiple sources for operational reporting to stakeholders and the board.
  * Built merchant profiling and segmentation reports that supported data-driven decisions across departments.
  * Built global car-brand and sales-lead databases supporting the sales team's annual planning.

* **Data Scientist**, VUI Viet Nam Trading Co., Ltd. — 2022 – 2023
  * Built a data storage and retrieval system for merchant personalization with Airflow, Spark, MongoDB and Google Cloud.
  * Ran a Databricks lakehouse proof of concept and built a client dataset with ClickHouse and Superset.

* **Data Scientist**, Spring Knowledge Global JSC — 2021 – 2022
  * Developed an MVP for Vietnamese document understanding (EasyOCR + CRF for POS tagging and NER).
  * Trained a small-object (QR code) detector and deployed it on Android with TensorFlow Lite / Edge TPU.

Research experience
======
* **Research Assistant**, Information Systems Laboratory, UIT – VNU-HCM — Jul 2020 – Aug 2022
  * Visible light communication, vehicle communication and sensing, and optical camera communication.
  * Applied deep learning for object detection, image classification and regression; designed experiments and wrote papers.

Open-source contributions
======
* **[SQLFluff](https://github.com/sqlfluff/sqlfluff):** Added parsing for BigQuery's `LIKE ANY`, `LIKE SOME` and `LIKE ALL` ([merged](https://github.com/sqlfluff/sqlfluff/pull/9695), 2026).
* **[BigQuery Agent Analytics SDK](https://github.com/GoogleCloudPlatform/BigQuery-Agent-Analytics-SDK) (Google Cloud):** Added 10 golden questions for conversational analytics, with SQL and tests, then improved their docs and price checks ([merged PRs](https://github.com/GoogleCloudPlatform/BigQuery-Agent-Analytics-SDK/pulls?q=is%3Apr+is%3Amerged+author%3Athongvhoang), 2026).
* **[Dataform](https://github.com/dataform-co/dataform):** Reported duplicate errors for ambiguous `ref()` names and proposed a fix ([in review](https://github.com/dataform-co/dataform/pull/2667), 2026).

Skills
======
* **Data & BI:** SQL, BigQuery, Dataform, Data Modeling (Medallion, Kimball), Apache Superset, Dashboard Design, Report Automation, Google Apps Script, Google Sheets, Microsoft Excel, Git
* **Business:** Requirements Gathering, KPI Standardization, Executive Reporting, Sales & Delivery Analytics, Customer Journey Analysis, Customer & Merchant Segmentation, Loyalty & Guest Feedback Analysis, Sales Strategy Support, Data Governance, Business Model Analysis
* **AI & LLM:** AI Data Agents (Conversational Analytics, Semantic Layer), LLM Text Classification, Sentiment Analysis, Prompt Engineering, LLM Evaluation
* **Machine Learning:** Python, scikit-learn, TensorFlow, Computer Vision, Natural Language Processing (NLP), Optical Character Recognition (OCR)
* **Data Engineering:** Apache Airflow, Apache Spark, Databricks, ClickHouse, MongoDB, Google Cloud Platform (GCP)
* **Soft Skills:** Stakeholder Management, Cross-functional Collaboration, Problem Solving, Mentoring, Presentation Skills, Technical Documentation

Publications
======
Four peer-reviewed papers (IEEE and Springer, 2021 – 2022) from my undergraduate research on deep learning for vehicle communication, autonomous vehicles and traffic forecasting, including one as first author. Full list on the [Publications](/publications/) page.
