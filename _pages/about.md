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

Today that mostly means analytics engineering and BI, and more recently building AI data agents with my team, so business users can ask questions of that data in plain language. Before that I built data systems at production scale, and I started out in a university research lab working on computer vision.

What I do
======
- **Analytics engineering & BI:** data warehouse architecture & modeling (Medallion layers, Kimball dimensional models), built as incremental, tested and version-controlled pipelines on BigQuery with Dataform. Executive and operational dashboards on top, with one agreed definition per KPI.
- **AI on top of data:** data agents that answer business questions in plain language, and turning customer feedback into usable insight.
- **Data engineering:** pipelines and lakehouse work with Airflow, Spark, Databricks and ClickHouse, including a merchant personalization system.
- **Machine learning:** turning images and documents into usable data. On-phone QR code detection (small-object detection, TensorFlow Lite / Edge TPU) and an MVP extracting key fields from Vietnamese documents (EasyOCR, CRF-based NER).

Currently
======
I'm a **Data Analyst at Pizza4Ps**. I own key business data domains (documentation, lineage, metric consistency) and mentor junior analysts. I also worked with my team to migrate our existing SQL pipelines to Dataform on BigQuery, and built most of the new ones. Together, we are now building AI data agents and rolling them out to business users, starting with operations.

Selected work
======
- **AI data agents, Pizza4Ps (2026).** Helping business teams get answers from company data by asking in plain language, instead of waiting for a report. Built with my team and now being rolled out.
- **Customer feedback intelligence, Pizza4Ps (2026, ongoing).** Turning guest comments into clear insight, so each team can see what matters to guests and act on it.
- **Analytics pipeline modernization, Pizza4Ps.** Reporting now runs on tested, version-controlled models. The team migrated the existing SQL pipelines to Dataform on BigQuery, and I built most of the new ones, using a layered data warehouse architecture and dimensional modeling (Medallion: Staging / ODS / Data Mart; Kimball facts and dimensions), SCD logic and data-quality checks.
- **KPI standardization & dashboards, Pizza4Ps.** Leadership and operations work from one agreed definition per KPI, delivered through executive and operational dashboards in Apache Superset.
- **On-device QR code detection, Spring Knowledge.** Small QR codes detected directly on the phone, using a small-object detector deployed on Android via TensorFlow Lite / Edge TPU.

Background
======
I hold a **B.S. in Data Science** from the University of Information Technology, VNU-HCM. During my studies I was a research assistant at the Information Systems Laboratory, working on optical camera communication and computer vision for vehicles. That work led to four peer-reviewed papers, listed on the [Publications](/publications/) page.

Contributing to
======
- [**sqlfluff/sqlfluff**](https://github.com/sqlfluff/sqlfluff) ![GitHub stars](https://img.shields.io/github/stars/sqlfluff/sqlfluff?style=flat&label=stars&color=f5c518): SQL linter and auto-formatter. Added parsing for BigQuery's `LIKE ANY`, `LIKE SOME` and `LIKE ALL`, fixing false lint violations and a parse error ([#9695](https://github.com/sqlfluff/sqlfluff/pull/9695)).
- [**GoogleCloudPlatform/BigQuery-Agent-Analytics-SDK**](https://github.com/GoogleCloudPlatform/BigQuery-Agent-Analytics-SDK) ![GitHub stars](https://img.shields.io/github/stars/GoogleCloudPlatform/BigQuery-Agent-Analytics-SDK?style=flat&label=stars&color=f5c518): Python SDK for analyzing AI agent traces in BigQuery. Added 10 golden questions for conversational analytics, with SQL, expected results and offline tests, then improved their docs and price checks ([merged PRs](https://github.com/GoogleCloudPlatform/BigQuery-Agent-Analytics-SDK/pulls?q=is%3Apr+is%3Amerged+author%3Athongvhoang)).
- [**dataform-co/dataform**](https://github.com/dataform-co/dataform) ![GitHub stars](https://img.shields.io/github/stars/dataform-co/dataform?style=flat&label=stars&color=f5c518): Framework for managing SQL pipelines in BigQuery. Reported duplicate errors for ambiguous `ref()` names ([#2665](https://github.com/dataform-co/dataform/issues/2665)) and proposed a fix, now in review ([#2667](https://github.com/dataform-co/dataform/pull/2667)).
- [**open-mmlab/mmocr**](https://github.com/open-mmlab/mmocr) ![GitHub stars](https://img.shields.io/github/stars/open-mmlab/mmocr?style=flat&label=stars&color=f5c518): Text detection and recognition toolbox. Reported an IndexError when training FCENet on a custom dataset ([#614](https://github.com/open-mmlab/mmocr/issues/614)), fixed by the maintainers in [#660](https://github.com/open-mmlab/mmocr/pull/660).

More
======
- [CV](/cv/) for my education and experience
- [GitHub](https://github.com/thongvhoang) for my code

Contact
======
For work, collaboration or a question about anything here, email is the best way to reach me:

- **Email:** <a href="#contact" class="js-mail js-mail-text">vhthongvn [at] gmail [dot] com</a>
- **LinkedIn:** [thongvhoang2161](https://www.linkedin.com/in/thongvhoang2161)
