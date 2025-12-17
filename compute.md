# Compute

## AWS introduces Graviton5: the company’s most powerful and efficient CPU
*(Based on AWS press release)*

**Key takeaways**
*   New AWS Graviton5-based Amazon EC2 M9g instances deliver up to 25% higher performance than the previous generation.
*   With 192 cores per chip and 5x larger cache, customers can scale up workloads and improve application performance while reducing infrastructure cost.
*   For the third year in a row, more than half of new CPU capacity added to AWS is powered by Graviton, and 98% of the top 1,000 EC2 customers, including Adobe, Airbnb, Atlassian, Epic Games, Formula 1, Pinterest, SAP, Siemens, Snowflake, and Synopsys, have already benefited from Graviton's price performance advantages.

---

## Trainium3 UltraServers now available: Enabling customers to train and deploy AI models faster at lower cost
*(Based on AWS press release)*

**Key takeaways**
*   Trainium3 UltraServers deliver high performance for AI workloads with up to 4.4x more compute performance, 4x greater energy efficiency, and almost 4x more memory bandwidth than Trainium2 UltraServers—enabling faster AI development with lower operational costs.
*   Trn3 UltraServers scale up to 144 Trainium3 chips, delivering up to 362 FP8 PFLOPs with 4x lower latency to train larger models faster and serve inference at scale.
*   Customers including Anthropic, Karakuri, Metagenomi, NetoAI, Ricoh, and Splash Music are reducing training and inference costs by up to 50% with Trainium, while Decart is achieving 4x faster inference for real-time generative video at half the cost of GPUs, and Amazon Bedrock is already serving production workloads on Trainium3.

---

## Introducing AWS Lambda Managed Instances: Serverless simplicity with EC2 flexibility
*(Based on AWS News Blog)*

**Working with Lambda Managed Instances**
Now that we’ve seen the basic setup, let’s explore how Lambda Managed Instances works in more detail. The feature organizes EC2 instances into capacity providers that you configure through the Lambda console, AWS Command Line Interface (AWS CLI), or infrastructure as code (IaC) tools such as AWS CloudFormation, AWS Serverless Application Model (AWS SAM), AWS Cloud Development Kit (AWS CDK) and Terraform. Each capacity provider defines the compute characteristics you need, including instance type, networking configuration, and scaling parameters.

When creating a capacity provider, you can choose from the latest generation of EC2 instances to match your workload requirements. For cost-optimized general-purpose compute, you could choose AWS Graviton4 based instances that deliver excellent price performance. If you’re not sure which instance type to select, AWS Lambda provides optimized defaults that balance performance and cost based on your function configuration.

After creating a capacity provider, you attach your Lambda functions to it through a straightforward configuration change. Before attaching a function, you should review your code for programming patterns that can cause issues in multiconcurrency environments, such as writing to or reading from file paths that aren’t unique per request or using shared memory spaces and variables across invocations.

Lambda automatically routes requests to preprovisioned execution environments on the instances, eliminating cold starts that can affect first-request latency. Each execution environment can handle multiple concurrent requests through the multiconcurrency feature, maximizing resource utilization across your functions. When additional capacity is needed during traffic increases, AWS automatically launches new instances within tens of seconds and adds them to your capacity provider. The capacity provider can absorb traffic spikes of up to 50% without needing to scale by default, but built-in circuit breakers protect your compute resources during extreme traffic surges by temporarily throttling requests with 429 status codes if the capacity provider reaches maximum provisioned capacity and additional capacity is still being spun up.

The operational and architectural model remains serverless throughout this process. AWS handles instance provisioning, OS patching, security updates, load balancing across instances, and automatic scaling based on demand. AWS automatically applies security patches and bug fixes to operating system and runtime components, often without disrupting running applications. Additionally, instances have a maximum 14-day lifetime to align with industry security and compliance standards. You don’t need to write automatic scaling policies, configure load balancers, or manage instance lifecycle yourself, and your function code, event source integrations, AWS Identity and Access Management (AWS IAM) permissions, and Amazon CloudWatch monitoring remain unchanged.

**Now available**
You can start using Lambda Managed Instances today through the Lambda console, AWS CLI, or AWS SDKs. The feature is available in US East (N. Virginia), US East (Ohio), US West (Oregon), Asia Pacific (Tokyo), and Europe (Ireland) Regions.

---

## Build multi-step applications and AI workflows with AWS Lambda durable functions
*(Based on AWS News Blog)*

New Lambda capability lets you build applications that coordinate multiple steps reliably over extended periods—from seconds to up to one year—without paying for idle compute time when waiting for external events or human decisions.

*   First, `validate_order()` checks order data to ensure all required fields are present.
*   Next, `send_for_approval()` sends the order for external human approval and waits for a callback response, suspending execution without compute charges.
*   Then, `process_order()` completes order processing.
*   Throughout the workflow, try-catch error handling distinguishes between terminal errors that stop execution immediately and recoverable errors inside steps that trigger automatic retries.

(Note: Code examples were provided in the original text demonstrating the use of `durable_step` and `durable_execution` decorators to implement this workflow in Python.)

---

## Introducing Amazon EC2 X8aedz instances powered by 5th Gen AMD EPYC processors for memory-intensive workloads
*(Based on AWS News Blog)*

**What is it?**
New memory-optimized instances featuring the highest CPU frequency in the cloud (5 GHz) and strictly designed for high-performance memory-intensive workloads.

**Key Features:**
- **Performance**: 5 GHz clock speed, up to 2x higher compute performance than previous X2iezn instances.
- **Specs**: 32:1 high memory-to-vCPU ratio. 64 GiB to 3,072 GiB of memory. Top specs include 96 vCPUs and 8 TB of local NVMe SSD.
- **Workloads**: Ideal for Electronic Design Automation (EDA) (floor planning, logic placement) and relational databases with per-core licensing.
- **Throughput**: Up to 75 Gbps network bandwidth (EFA supported) and 60 Gbps EBS bandwidth.

**Availability:**
Available in US West (Oregon) and Asia Pacific (Tokyo), with more regions coming soon.
