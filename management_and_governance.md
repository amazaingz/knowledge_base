# Management & Governance

## AWS DevOps Agent helps you accelerate incident response and improve system reliability (preview)
*(Based on AWS News Blog)*

You can organize Agent Spaces based on your operational model. Some teams align an Agent Space with a single application, others create one per on-call team managing multiple services, and some organizations use a centralized approach.
This setup helps isolate investigations and resources for that specific application, making it easier to track and analyze incidents within its context.

**Configure the AWS DevOps web app for the operators**
The AWS DevOps Agent web app provides a web interface for on-call engineers to manually trigger investigations, view investigation details including relevant topology elements, steer investigations, and ask questions about an investigation.
I can access the web app directly from my Agent Space in the AWS console by choosing the Operator access link. Alternatively, I can use AWS IAM Identity Center to configure user access for my team. IAM Identity Center lets me manage users and groups directly or connect to an identity provider (IdP), providing a centralized way to control who can access the AWS DevOps Agent web app.

**Investigation Process**
You can configure AWS DevOps Agent to automatically start investigations when receiving such alerts.
You can also choose from several preconfigured starting points to quickly begin your investigation:
- **Latest alarm** to investigate your most recent triggered alarm and analyze the underlying metrics and logs to determine the root cause.
- **High CPU usage** to investigate high CPU utilization metrics across your compute resources and identify which processes or services are consuming excessive resources.
- **Error rate spike** to investigate the recent increase in application error rates by analyzing metrics, application logs, and identifying the source of failures.
In the AWS DevOps Agent web app, you can watch the investigation unfold in real time. The agent identifies the application stack. It correlates metrics from CloudWatch, examines logs from CloudWatch Logs or external sources, such as Splunk, reviews recent code changes from GitHub, and analyzes traces from AWS X-Ray.
It identifies the error patterns and provides a detailed investigation summary.

---

## Amazon CloudWatch introduces unified data management and analytics for operations, security, and compliance
*(Based on AWS News Blog)*

**1. Data discovery and management by data sources and types**
You can see a high-level overview of logs and all data sources with a new Logs Management View in the CloudWatch console. To get started, go to the CloudWatch console and choose Log Management under the Logs menu in the left navigation pane. In the Summary tab, you can observe your logs data sources and types, insights into how your log groups are doing across ingestion, and anomalies.
Choose the Data sources tab to find and manage your log data by data sources, types, and fields. CloudWatch ingests and automatically categorizes data sources by AWS services, third-party, or custom sources such as application logs.
Choose the Data source actions to integrate S3 Tables to make future logs for selected data sources. You have the flexibility to analyze the logs through Athena and Amazon Redshift and other query engines such as Spark using Iceberg compatible access patterns. With this integration, logs from CloudWatch are available in a read-only `aws-cloudwatch` S3 Tables bucket.

**2. Ingestion and transformation using CloudWatch pipelines**
You can create pipelines to streamline collecting, transforming, and routing telemetry and security data while standardizing data formats to optimize observability and security data management. The new pipeline feature of CloudWatch connects data from a catalogue of data sources, so that you can add and configure pipeline processors from a library to parse, enrich, and standardize data.

**3. Enhanced analytics and querying based on data sources**
You can enhance analytics with support for Facets and querying based on data sources. Facets enable interactive exploration and drill-down into logs and their values are automatically extracted based on the selected time period.
Choose the Facets tab in the Log Insights under the Logs menu in the left navigation pane. You can view available facets and values that appear in the panel. Choose one or more facets and values to interactively explore your data.

---

## New and enhanced AWS Support plans add AI capabilities to expert guidance
*(Based on AWS News Blog)*

Through comprehensive around-the-clock monitoring and AI-powered automation, this tier strengthens your mission-critical operations with proactive risk identification and contextual guidance. When critical incidents occur, you receive 5-minute response times with technical recommendations provided by Support engineers who understand your workloads. The team conducts systematic application reviews, helps validate operational readiness, and supports business-critical events, which means you can focus on innovation while maintaining the highest levels of operational excellence.

**Transforming your cloud operations**
AWS Support is evolving to help you build, operate, and optimize your cloud infrastructure more effectively. We maintain context of your account’s support history, configuration, and previous cases, so our AI-powered capabilities and AWS experts can deliver more relevant and effective solutions tailored to your specific environment.
Support plan capabilities will continuously evolve to add comprehensive visibility into your infrastructure, delivering actionable insights across performance, security, and cost dimensions with clear evaluation of business impact and cost benefits. This combination of AI-powered tools and AWS expertise represents a fundamental shift from reactive to proactive operations, helping you prevent issues before they impact your business.

**Things to know**
Business Support+, Enterprise Support, and Unified Operations are available in all commercial AWS Regions.
*   **Business Support+** starts at $29 per month, a 71% savings over the previous Business Support monthly minimum.
*   **Enterprise Support** starts at $5,000 per month, a 67% savings over the previous Enterprise Support minimum price.
*   **Unified Operations**, designed for organizations with mission-critical workloads and including a designated team of AWS experts, starts at $50,000 a month.
All new Support plans use pricing tiers, which rewards higher usage with lower marginal prices for Support.
For critical cases, AWS Support provides different target response times across the plans. Business Support+ offers a 30-minute response time, Enterprise Support responds within 15 minutes, and Unified Operations Support delivers the fastest response time at 5 minutes.
