# Migration & Modernization

## Introducing AWS Transform custom: Crush tech debt with AI-powered code modernization
*(Based on AWS News Blog)*

**Infrastructure and enterprise-scale transformations**
The challenge of keeping up with evolving APIs and SDKs becomes particularly acute in cloud-based environments where services are continuously improving. AWS Transform custom supports AWS SDK updates across a broad spectrum of programming languages that enterprises use including Java, Python, and JavaScript. The service understands not only the mechanical aspects of API changes, but also recognizes best practices and optimization opportunities available in newer SDK versions.

Infrastructure as Code transformations represent another critical capability, especially as organizations evaluate different tooling strategies. Whether you’re converting AWS Cloud Development Kit (AWS CDK) templates to Terraform for standardization purposes, or updating AWS CloudFormation configurations to access new service features, AWS Transform custom understands the declarative nature of these tools and can maintain the intent and structure of your infrastructure definitions.

Beyond these common scenarios, AWS Transform custom excels at addressing the unique, organization-specific code patterns that accumulate over years of development. Every enterprise has its own architectural conventions, utility libraries, and coding standards that need to evolve over time. It can learn these custom patterns and help refactor them systematically so that institutional knowledge and best practices are applied consistently across the entire application portfolio.

AWS Transform custom is designed with enterprise development workflows in mind, enabling center of excellence teams and system integrators to define and execute organization-wide transformations while application developers focus on reviewing and integrating the transformed code. DevOps engineers can then configure integrations with existing continuous integration and continuous delivery (CI/CD) pipelines and source control systems. It also includes pre-built transformations for Java, Node.js and Python runtime updates which can be particularly useful for AWS Lambda functions, along with transformations for AWS SDK modernization to help teams get started immediately.

**Getting started**
AWS Transform makes complex code transformations manageable through both pre-built and custom transformation capabilities.
You can explore available transformation definitions. You can also access this functionality through a conversational interface by typing only `atx` instead of issuing the command directly.
This displays all available transformations, including both AWS-managed defaults and any existing custom transformations created by users in my organization. AWS-managed transformations are identified by the AWS/ prefix, indicating they’re maintained and updated by AWS. In the results, I can see several options such as AWS/java-version-upgrade for Java runtime modernization, AWS/python-boto2-to-boto3-migration for updating Python AWS SDK usage, AWS/nodejs-version-upgrade for Node.js runtime updates.

---

## AWS Transform for mainframe introduces Reimagine capabilities and automated testing functionality
*(Based on AWS News Blog)*

AWS Transform provides new advanced data analysis capabilities that are essential for successful mainframe modernization, including data lineage analysis and automated data dictionary generation. These features work together to define the structure and meaning to accompany the usage and relationships of mainframe data. Customers gain complete visibility into their data landscape, enabling informed decision-making for modernization. Their technical teams can confidently redesign data architectures while preserving critical business logic and relationships.

The Reimagining strategy follows the principle of human in the loop validation, which means that AI-generated application specifications and code such as AWS Transform and Kiro are continuously validated by domain experts. This collaborative approach between AI capabilities and human judgment significantly reduces transformation risk while maintaining the speed advantages of AI-powered modernization.

The pathway has a three-phase methodology to transform legacy mainframe applications into cloud-native microservices:
1.  **Reverse engineering** to extract business logic and rules from existing COBOL or job control language (JCL) code using AWS Transform for mainframe.
2.  **Forward engineering** to generate microservice specification, modernized source code, infrastructure as code (IaC), and modernized database.
3.  **Deploy and test** to deploy the generated microservices to Amazon Web Services (AWS) using IaC and to test the functionality of the modernized application.

**Automated testing in action**
The new automated testing feature supports IBM z/OS mainframe batch application stack at launch, which helps organizations address a wider range of modernization scenarios while maintaining consistent processes and tooling.
Here are the new mainframe capabilities:
*   **Plan test cases** – Create test plans from mainframe code, business logic, and scheduler plans.
*   **Generate test data collection scripts** – Create JCL scripts for data collection from your mainframe to your test plan.
*   **Generate test automation scripts** – Generate execution scripts to automate testing of modernized applications running in the target AWS environment.
