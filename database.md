# Databases

## Introducing Database Savings Plans for AWS Databases
*(Based on AWS News Blog)*

**Key Features:**
- **Cost Efficiency**: New pricing model helping to maintain cost efficiency while providing flexibility.
- **Recommendations**: Automatically generated from recent on-demand usage to identify the hourly commitment with the highest savings.
- **Purchase Analyzer**: Models custom commitment levels to simulate the impact on Cost, Coverage, and Utilization.
- **Flexibility**: Applies to database services and deployment options, allowing you to change instance families, regions, or database engines without losing the benefit.

**Availability:**
Available in all AWS Regions outside of China.

---

## New capabilities to optimize costs and improve scalability on Amazon RDS for SQL Server and Oracle
*(Based on AWS News Blog)*

**Hardware & Licensing Optimization:**
- **Optimize CPU**: Select specific vCPU counts on M7i or R7i instances to reduce vCPU-based licensing costs while maintaining high memory and IOPS.
- **Performance**: Disable hyperthreading automatically while maintaining instance performance.

**Extended Storage:**
- **Capacity**: Support for up to 256 TiB storage size per database instance (4x increase).
- **Additional Volumes**: Add up to three additional storage volumes (io2 or gp3) to an existing instance.
- **Use Cases**: Use high-performance io2 for frequently accessed data and cost-effective gp3 for historical data.
- **Flexibility**: Add/remove volumes with zero downtime.

**Availability:**
Available in all commercial AWS Regions and AWS GovCloud (US) Regions where RDS for Oracle/SQL Server are offered.

---

## Amazon OpenSearch Service improves vector database performance and cost with GPU acceleration and auto-optimization
*(Based on AWS News Blog)*

**GPU Acceleration:**
- **Performance**: Up to 13.8x faster vector indexing compared to CPU-based methods.
- **Cost**: Build large-scale vector databases at a quarter of the cost.
- **Tech**: GPU acceleration applied to indexing and force-merge operations.

**Auto-Optimization:**
- **Ingestion**: Automatically generates recommendations for vector field settings (latency vs. recall) during S3 ingestion.
- **Ease of Use**: Reduces manual configuration of index mappings.

**Availability:**
GPU acceleration available in select regions (N. Virginia, Oregon, Sydney, Tokyo, Ireland). Auto-optimization available in additional regions.
