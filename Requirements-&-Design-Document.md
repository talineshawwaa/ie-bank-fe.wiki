## Introduction

### General System Description

IE Bank Corp has initially developed a bank account management system, but it requires extra  development to help enhance its functionality and features. They are planning to update their software in order to improve its functionality and features, this is done through the addition of the country feature when filling in the bank account data and to be able to submit this data when filling in information regarding the account. The addition of the country feature also results in a more detailed record-keeping system. Furthermore, the software is going to be more user-friendly and easier to navigate by the addition of a homepage that includes all their data that is present in the bank management system. 

The most important features and capabilities of this bank system and its enhancements:
* A homepage that includes all the user’s information when they enter the root URL of the website
* Consists of a database with all the information, and the interaction with the database to extract needed information 
* Security features to ensure no one hacks or accesses someone else’s account

The objective of this software is to be able to maintain a more detailed record of the users by adding the “country” features. Also, this software project will become more user-friendly with its user page. Another objective includes enhancing the system’s reliability through the addition of the new features.


<!-- TODO: Provide a Product Description.

- Describe why the software (or upgrade) is being developed,  
- List the most important features and capabilities,  
- What is the software project intended to accomplish (objectives) 

This section should also summarize the decision to develop software of a particular type. 
For some software types, certain sections are not applicable
 -->

### System Context

In order for the software to run successfully, it will consist of a frontend, backend and infrastructure. The frontend will consist of the homepage and the interactive webpage of the bank management system. The bankend is the IE bank’s API, which lists all the accounts that are currently active in the bank management system, which fetch any information from the API based on the actions in the frontend. Finally, it will consist of a database, using PostgreSQL, to store all the bank accounts’ information. Also, the software will run on Microsoft Azure, with the aid of Bicep, which provides a secure platform to store data, and will be integrated with the SQL database. Furthermore, since we are dealing with a bank management system, having high security and reliability is crucial to ensure users' information are stored safely and securely. 

<!-- TODO: Describe the context where this software product will run. Does it require other software? Expected number of users? Any other context relevant for the document
 -->


### Assumptions
* **Whether the users have access or sufficient access to the softwares** to access the bank management system (internet, digital devices)
* **Availability of Azure** might be affected, because sometimes it will be down for maintenance and this will affect the entire system, so it needs to be ensured that despite all of this, that the system will be available 24/7
* **The rate at which the number of users increases**, due to the scalability of Azure, it will be able to accommodate the increase in number of users, but the rate at which they increase will not be determined easily 
* The use of Azure (specifically bicep), SQL and all other coding languages requires a diverse range of skills, and **any weaknesses in them will result in setbacks throughout the project.**

In general, any changes made to these assumptions, as well as poorly written code or errors deployment to Azure, could significantly impact the outcome of the project.


<!-- TODO: Provide a list of assumptions that are made in the design of the software.

Assumptions are statements about future situations, beyond the control of the project, 
whose outcome influence the success of a project. Identify basic assumptions upon which 
the specific software requirements depend such that if the assumptions change, the 
requirements also change.

Assumptions include:  
- Availability of a hardware / software platform  
- Developments in technology  
- Availability of personnel 
- Availability of specific equipment
 -->

### Constraints

* **Standards**
   * Must comply with Microsoft Azure and SQLAlchemy guidelines as this ensures that the bank management system adheres to the best cloud computing and database platforms.

* **Schedule** 
   * It is planned that the entire project should be completed by October 13th, 2024, with the following short-term deadlines to ensure efficiency of each step according to the software development lifecycle:

      Design → 25/9/2024

      Development → 7/10/2024

      Testing → 7/10/2024

      Deployment → 9/10/2024

      Maintenance 12/10/2024

* **Budget**
   * The plan is to use the free plans available for Azure, SQL, Python and any other softwares required, therefore the aim is to spend zero euros

* **Preferred Software Programming Language**
  * The preferred programming language is going to be Python for all the backend development of the software (primarily Flask) and using Azure as the cloud platform. Javascript will be used to aid in the frontend development of the management system

* **Required Development Tools** 
  * Visual Studio Code is going to be the main tool where all the programming and development is going to be carried out, and once the work is complete, it is going to be merged into the main branch on GitHub.

* **Handling of Security Requirements**
  * This will be done by adding a security feature (such as encryption, an extra login code or multi-factor authentication) to ensure that the user’s credentials and confidential information is kept safe, especially since this is a bank management software


* **Potential Risks** 
  * The biggest risk one could face is the integration between Azure and any other programs that will be used, as compatibility issues may arise between them, which will add an extra time cost to the project

* **Policy and regulation** 
  * While developing the software and interacting with databases that consist of such personal data, one must comply with EU policies and regulations that relate to storing and dealing with banking issues, and ensure that the users’ privacies are protected at all costs.


<!-- TODO: Provide a list of constraints that are imposed on the design of the software.

Constraints are conditions outside the control of the project that limit the design 
alternatives. Describe any high level items that limit the developer's options for designing 
the software such as: 
- Standards (including hardware and software) Imposed on the Solution  
- Schedule  
- Budget  
- Preferred Software Programming Language(s)  
- Required Development Tools  
- Handling of Security Requirements (if any)  
- Potential Risks 
- Policy and Regulation
 -->

## Software Requirements
### Functional requirements

<!-- TODO: describe 20 functional requirements. These requirements should describe high-level business functions performed by the system. Each requirement should be uniquely numbered and identified for traceability.  
- Describe engineering algorithms and business rules to be used in general terms  
- Describe sources of inputs (manual data entry, read files, etc.) 
- Describe the range of validity of input and validation  
- Describe any processing requirements: such as validity checks, sequence of operations, error handling, or responses to abnormal situations and degraded operations  
- Describe the outputs required: such as report formats, plotting, etc. 
- Requirements Traceability Matrix: A Requirements Traceability Matrix (RTM) helps track the requirements and features of the software throughout the software process.
-->

### Non-functional requirements

#### Security

<!-- TODO: describe 5 non functional requirements for application system security controls applied for each environment;

Reference links:
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview-security
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-security
-->

#### Availability and reliability

<!-- TODO: describe 5 non functional requirements for system availability, which is the time when the application must be available for use and times that are most acceptable for maintenance; and for system reliability, which is the probability that the system will operate without failure over a specified time period. Reliability aims to minimize system failures and downtime, while availability aims to maximize operational time.

Reference links:
- Service Level Agreements (SLA) for Azure Services: https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services?lang=1
- Product availability: https://azure.microsoft.com/en-us/explore/global-infrastructure/products-by-region/
- Azure reliability documentation: https://learn.microsoft.com/en-us/azure/reliability/overview
- Reliability guides by service: https://learn.microsoft.com/en-us/azure/reliability/overview-reliability-guidance
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server

-->

#### Recoverability

<!-- TODO: describe 5 non functional requirements for system recoverability, which is the ability to restore the system to a specified operational level after a disaster or other failure. Recoverability aims to minimize the time and data lost during a system failure.

Reference links:
- Disaster recovery overview: https://learn.microsoft.com/en-us/azure/reliability/disaster-recovery-overview
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server
-->

#### Business Continuity

<!-- TODO: describe 5 non functional requirements for business continuity, which is the ability of an organization to maintain essential functions during, as well as after, a disaster has occurred. Business continuity aims to minimize the impact of a disaster on the organization.

Reference links:
- Business Continuity Management Program: https://learn.microsoft.com/en-us/azure/reliability/business-continuity-management-program
-->

#### Cost management

<!-- TODO: describe 5 non functional requirements for cost management, which is the process of planning and controlling the budget of a project or business. Cost management aims to minimize the cost of the project or business.

Reference links:
- Gets started: Manage cloud costs: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/get-started/manage-costs
- Azure App Service: https://azure.microsoft.com/en-us/pricing/details/app-service/linux
- PostgreSQL: https://azure.microsoft.com/en-us/pricing/details/postgresql/flexible-server/
-->

#### System maintenance and support

<!-- TODO: describe 5 non functional requirements for system maintenance and support, which is the process of maintaining and supporting the system for end users in production. System maintenance and support aims to minimize the time and effort required to maintain and support the system.

Reference links:
- Azure Monitor overview: https://learn.microsoft.com/en-us/azure/azure-monitor/overview
- Azure Application Insights overview: https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview
- Overview of Log Analytics in Azure Monitor: https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview
- Apply design principles and advanced operations: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/design-principles
- Workload operations in cloud management: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/considerations/workload

-->

## Software modelling

### Use Case and Sequential model

<!-- TODO: Add at least 3 use case and sequence diagram/s and explain each use case. This sample table can be useful to qualify each use case.

Case and Sequence Diagram for New Registrations 

![User Registration Use Case Diagram](https://github.com/talineshawwaa/ie-bank-fe/blob/main/Sequence.png?raw=true)

![Login Sequence Diagram](https://github.com/user-attachments/assets/58208972-e860-4de7-be5e-7b2cedebff8e)


| Use Case Name | Register User |
| --- | --- |
| Summary | In order to get personalized or restricted information, place orders or do other specialized transactions a new user must register a username and password.
| Basic Flow |  <ol><li> The use case start when a user indicates that he wants to register.</li><li>The system requests a username and password.</li><li>The user enters a username and password.</li><li>The system checks that the username does not duplicate any existing registered usernames.</li><li>The system requests a name (*), street, city, state, zipcode(*), phone and email address. Items marked by (*) are required.</li><li>The user enters the information.</li><li>The system determines the user's location and access level and stores all user information.</li><li>The system executes use case Register Preferences.</li><li>The system starts a login session and displays a welcome message based on the user's preferences.</li></ol>
| Alternative Flows | <ul><li>Step 4: If the username duplicates an existing username the system displays a message and the use case goes back to step 2.</li><li>Step 5: If the user does not enter a required field, a message is displayed and the use case repeats step 4.
| Extension Points | Register Preferences
| Preconditions | none |
| Postconditions | The user can now obtain data and perform functions according to his registered access level.
| Business Rules | <ul><li>A registered user's location is the SBE location nearest his zip code.</li><li>Access levels are</li><ul><li>0: A user can access only data classification 0</li><li>1: The user can access data classification <= 1</li><li>2: The user can access data classification <= 2</li></ul></li></ul><br/>The default access level is 0

Reference links:
- Visual paradigm: https://online.visual-paradigm.com/app/diagrams/

-->

### Entity relationship diagram

<!-- TODO: Add an entity relationship diagram that represents the data model of the system. -->

### Data flow diagram

<!-- TODO: Add a data flow diagram that represents the data flow of the system. -->

## Design

### Infrastructure Architecture design

<!-- TODO: Draw a diagram that depicts the infrastructure architecture design of the system for each environment. Below, provide a description of all the necessary components, include a description of the configuration that will be enabled for each infrastructure component.

Reference links:
- Basic web application: https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/basic-web-app
- Scalable web and mobile applications using Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/scalable-web-and-mobile-applications-using-azure-database-for-postgresql
- Azure Well-Architected Framework perspective on Azure App Service (Web Apps): https://learn.microsoft.com/en-us/azure/well-architected/service-guides/app-service-web-apps
- Azure Well-Architected Framework review - Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/well-architected/service-guides/postgresql
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/service-overview
-->

### GUI mockups
<!-- TODO: Provide sketches of how the User Interface would be structured, along with any styling details(fonts, color palette, etc).

There should be a mockup for every different view in the application
-->

### Environments design

<!-- TODO: Describe the environments the proposed system requires: local development environment, cloud  development environment and user acceptance test environment.

Describe the purpose of each environments and the components they are made of.
-->

### Release strategy

<!-- TODO: Describe how you have designed your release strategy. Include a description of the elements you need in order to deploy your code and infrastructure to each of the environments you have defined.
-->

## Software Quality Assurance (SQA)

### Test plan

<!-- TODO: The following Test Plan sections contain a project-specific description of testing for this project.
- Testing Approach: A general overview of the plan for testing the entire system is given here. Included are how each major group of software features will be tested, major testing activities, techniques, and testing tools to be used.
- Tests to be Performed: This describe a detailed explanation of the tests that have been planned for the product.

Given the limited time and resources available for testing in this assignment, limit the scope to the tests to be performed on the backend API
-->
