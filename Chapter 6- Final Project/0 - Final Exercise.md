## Onboarding Final Exercise 🚀

This exercise focuses on **designing and presenting a complete data pipeline architecture** using the department’s stack: **Airflow, Spark, Trino, S3/HDFS, SQL DB**.  
The **pipeline and technologies are the core** of this exercise.  
The scenario/story exists **only to justify the usage of these technologies**, not the other way around. 
**Pay atention** , using ai tools or viewing past members project doucuments as example are forbidden. 

---
### 🏗 Core Exercise Requirements
1. **The pipeline must be the central component** – all stages of the process must be clearly shown.
2. **Technologies must be justified**:  
   - **Airflow**: orchestrate dependencies, retries, scheduling.  
   - **Spark**: distributed processing, transformations, aggregations.  
   - **Trino**: query analytics, joins, aggregations, partition pruning.  
   - **S3/HDFS**: scalable storage, partitioning, cost-performance balance.  
   - **SQL DB**: schema definition, querying.  
3. **Scenario/story** exists **only to justify pipeline design**.  
4. **Trade-offs & decisions** must be clearly documented: scaling, performance, operational complexity.  
5. **Operational considerations** must be included: monitoring, alerting, retries, failure handling.
---
### 🎯 User Story & Minimal Scenario

The scenario should provide **just enough business context** to justify the pipeline and the technologies used.

To define the scenario, you may:
- Identify a **fictional organization or business domain** where data plays a crucial role.
- Define a **problem or challenge** that requires a data pipeline solution.
- Describe **what data is generated**, how often it arrives, and why it needs to be processed or analyzed.

The goal is **not storytelling**, but rather providing a **clear motivation for the pipeline design**.

The scenario must still **remain minimal**, as the focus of the exercise is the **pipeline architecture and technology usage**, not the business narrative.

Example scenarios may include:
- Event analytics for a digital platform
- Daily ETL pipelines for reporting
- Operational monitoring or log analytics systems

Show the **data flow clearly**:  
**Ingestion → S3/HDFS → Spark → Trino → SQL queries**

Emphasize **technology choices and architectural reasoning**, not the story itself.
---
### ⏳ Timeline
Total Duration: 2 Weeks + 1 Day Presentation

#### **Week 1: Planning & Design**
  - Identify minimal business context that justifies each technology in the stack.  
  - Define data types, volume, arrival frequency, and latency requirements.
  - Sketch **end-to-end pipeline** including ingestion, storage, processing, orchestration, and query layers.  
  - Decide **Storage layout, partitioning, file formats**, and lifecycle policies.  
  - Define **Spark job structure**, transformations, dependencies, and failure handling.  
  - Draft Airflow DAGs: scheduling, dependencies, retries, and monitoring.  

#### **Week 2: Execution & Refinement**
  - Finalize pipeline architecture diagrams.  
  - Model **Trino tables and queries** with optimizations for partitioning, joins, and aggregations.  
  - Implement the core of the pipeline: simulate workflow orchestration, scaling, and failure scenarios.  
  - Document pros/cons of each design decision within the stack.  
  - Prepare **team-focused discussion points** emphasizing design choices and trade-offs.  

#### ** Last Day: Presentation**
- Create a presentation that includes the **complete pipeline architecture** to present to the team. 
- Lead **technical discussion**:
  - Explain why each technology is used and how it integrates.  
  - Show **data flow**, orchestration, and query execution.  
  - Discuss scalability, fault tolerance, and operational strategies.  
  - Highlight limitations, trade-offs, and future improvements.  

---

### 📚 Resources
Utilize the resources listed below and master the skill of searching the internet for questions that are not answered by the added documentation.
- [Project Template](./asstes/Project%20-%20Template.md)
- [Presentation Template](./asstes/Presentation%20Template.pptx)
- [Apache Spark Documentation](https://spark.apache.org/docs/latest/) – distributed data processing, transformations, and performance tuning  
- [Apache Airflow Documentation](https://airflow.apache.org/docs/) – DAG design, scheduling, retries, and monitoring  
- [Trino Documentation](https://trino.io/docs/current/) – distributed SQL engine, query optimization, partition pruning  
- [AWS S3 Docs](https://docs.aws.amazon.com/s3/index.html) 
- [HDFS Design Docs](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html) – data lake storage, partitioning, lifecycle  

> **Tip:** Focus on **design, trade-offs, and pipeline operation** 

> **Note⚠️**: Another resource **you must use** is `Trino-Compose` and `AIRFLOW-COMPOSE`, ask your mentor about it.
---

## 🧩 Required Deliverables & Action Items
The final submission must include **clear artifacts demonstrating the full pipeline implementation and design**.  
All deliverables should follow the structure described in the **Project Template**.

---

### 1️⃣ Pipeline Architecture

Provide a **Pipeline Diagram** that clearly illustrates:

- **End-to-end data flow**
- Interactions between the main components in the stack:
  - Airflow
  - Spark
  - Storage layer (S3 / HDFS)
  - Trino
  - SQL DB layer / analytics consumers

The diagram must include the following stages:

- Data ingestion
- Storage layer
- Processing layer
- Orchestration layer
- Query / analytics layer

Clearly differentiate between **data flow** and **control flow** where applicable.

---

### 2️⃣ Airflow Orchestration

Provide an **Airflow DAG design** that includes:

- DAG structure and task dependencies
- Scheduling configuration
- Retry policies
- Failure handling strategy
- Backfill strategy
- Monitoring / alerting considerations

The DAG must orchestrate **at least one Spark application** within the pipeline.

---

### 3️⃣ Spark Processing Layer

Implement or design a **Spark application** that demonstrates:

- Data ingestion from the storage layer
- Transformations and aggregations
- Writing processed data back to S3/HDFS
- Handling failures and retries
- Justification for distributed processing

Explain the **logic of the transformations** and how the Spark job fits into the overall pipeline.

---

### 4️⃣ Storage Layer Design

Define how data is stored within **S3 or HDFS**:

- File formats (e.g., Parquet, ORC, etc.)
- Partitioning strategy
- Data layout within the data lake
- Retention or lifecycle policies

Explain how these choices impact **performance, scalability, and cost**.

---

### 5️⃣ Query Layer (Trino)

Design the **analytics/query layer** using Trino:

- Trino table definitions
- Example analytical queries
- Query optimization strategies such as:
  - Partition pruning
  - Join strategies
  - Aggregation design

Explain how Trino interacts with the underlying storage layer.

---

### 6️⃣ Operational Considerations

Describe how the pipeline would be **operated in a production environment**:

- Monitoring
- Alerting
- Logging
- Failure recovery

---

### 7️⃣ Trade-offs & Design Decisions

Document the key architectural decisions made during the design process:

- Why each technology in the stack is used
- Alternative approaches that were considered
- Trade-offs between:
  - Performance
  - Maintainability
  - Operational complexity
  - Scalability

Explain the **reasoning behind the final design choices**.

---

### 🔎 Technical Discussion Focus
- **Explain why each technology is mandatory** for this pipeline.  
- **Show data flow** from ingestion to query.  
- **Discuss scalability** and **fault tolerance**.  
- **Highlight trade-offs** between performance, maintainability, and operational complexity.  
- **Show failure handling**: retries, backfills, monitoring.

---

### 🎨 Presentation Tips
- Diagrams should illustrate **data flow and component interactions**.  
- Focus on **design decisions and architecture**, not scenario narrative.  
- Prepare for questions on:
  - Spark transformations and distributed processing  
  - Airflow DAG orchestration and failure handling  
  - Trino query optimizations and partition pruning  
  - S3/HDFS partitioning, cost, and performance  
  - Pipeline scaling and operational complexity
[Template for Presentation](./asstes/Presentation%20Template.pptx)


Questions:

1. What are cons of using Spark as the first process?

לוקח זמן להרים את Spark, עד שהדרייבר עולה עובר הרבה זמן. במקרה שלנו בגלל שהמידע לא כזה גדול ומוגבל בטרה, אנחנו יכולים לעבוד עם מנועי עיבוד קלים יותר כמו Polaris על מחשב אחד.

2. Why can't we write directly to the DB with Jira, why have an airflow process each minute and not archive?

בכנות אפשר. הסקייל שלנו מספיק קטן שאפשר לעבוד רק עם DB אחד. את התהליך archiving שאנחנו בעצם עושים כדי לשמור מספיק מידע לא צריך לעשות עם airflow אם אנחנו עדיין עובדים עם Iceberg, בעיקר אם מדובר על כל דקה שבכלל לא מובטח. אם אנחנו נשארים עם Iceberg שנראה שעדיף שלא, מספיק archive processing שדוגם לבד כל כמה זמן. השימוש בairflow לא נועד למרווחים כאלו קטנים ויווצר לחץ.

3. Should you have retention on the kafka that is size based?

במקרה הזה אני חושב שלא. אני גם ככה מגביל את השליחה של הeventים בbackend של הUI של כולם, ואם אני אוסיף מגבלת גודל אני עלול לאבד מידע חשוב. המקרה היחיד שבו זה מתחיל להיות הגיוני זה בdead letter queue אבל אז אני לא GDPR Compliant שזו בעיה, אז פה כנראה אוותר. 

4. Why handle micro batching using airflow and not just spark only?

לפעמים עדיף להשתמש בSpark structured streaming שעושה לנו את המרווחים בעצמו במקום לתזמן כל פעם עם Airflow והתקורה שבאה עם להרים איתו. אבל זה תלוי באיזה מרווחים אני רוצה לעבור על המידע שבKafka כי יש לי תקורה של spark structured streaming שכל הזמן יש לי spark cluster בפעולה. אם אני באמת מתקרב לקצב של streaming, אז כן, זה עדיף.

5. How long does compaction take?

בסקייל שאני עובד איתו מבחינת הקבצים ולעשות sort partition, יצא לי בחישוב שבערך 50 דקות.

6. Why save a json in SQL and update it? When should you save structs in a DB? When should you not?

לרוב משתמשים בזה בשביל מידע אמצע. אני אוסף מידע עם סכמות שונות ושומר כjson ולבסוף אני מעבד את זה ושומר את זה רגיל. הסיבה לא לשמור את זה כjson זה חוסר יעילות ושכפול במידע מאשר אם הייתי שומר את זה בעמודה נפרדת שגם הייתה מאפשרת לי חיפוש מהיר יותר כנראה. 

7. What can be changed in the schema?

בגלל שיש לי את הtimezone בזמן המשלוח אין צורך שתהיה לי עמודה נוספת, בiceberg אפשר לעשות partition לפי הtimezone עדיין, זה לא חייב להיות לפי כל העמודה. תכל'ס אפשר להחליף את הcommitים בstate. אפשר לעשות טבלה של בהינתן הstate הנוכחי וevent איך אמור להראות הstate החדש. יהיה לנו שם reached_office, sorted, delivered, cancelled, misorted, אחד מהם.

8. Why save the statistics in the % query and not just the number?

באמת אפשר לשמור רק את המספר כי מעניין אותי עבור העונה הנוכחית ולכן מספיק לי לבדוק בהתחלה כמה הזמנות התקבלו בכל timezone ומשם רק לספור מה הגיע. אני גם אפילו יכול לעשות את העדכון הזה דרך שכבת העיבוד שלי שעוברת על ידי הeventים ולחסוך לעצמי queries על המידע עצמו, כי אשמור את העדכונים האלו כבר בטבלה בעיבוד. 

9. What should you do when your data provider sucks?

חשוב שיהיה adapter באמצע שיעבד את המידע ויתרגם אותו למידע שנוח לי לעבוד איתו מבחינת הצורה שלו ותדירות הקבלה, וככה אני יכול להתאים את איך שאני מקבל את המידע במערכת הפנימית שלי לבעיה שלי במקום להיות תלוי בספק. 

10. What if the API crashes since there's a DDOS?

יש את הפתרון של לבצע את ניסיון הפנייה אליו בעוד פעמים כשמזהים שהוא למעלה. אבל זה לא פתרון אלא רק נותן עוד הזדמנויות. מעניין מה זה פתרון אמיתי, אולי הוא ממש בשאלה הבאה:

11. What can replace the location service that already exists within Spark?

זה לא בדיוק קשור לספארק האמת (אבל וידאתי עם נתי והוא כן התכוון למה שחשבתי עליו וזה עונה על השאלה הקודמת). אנחנו נקבל קורדינטות ויהיה שמור לנו את הקורדינטות של כל המשרדים שלנו (יש באזור ה200) ופשוט נחשב איזה משרד הכי קרוב בתהליך עיבודי, אפשר לדוגמה עם spark. שם הבעיה הזו כבר פתורה לחלוטין אז כן יש את הנוחות והקישור לspark. 



