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
   * Must comply with Microsoft Azure and SQLAlchemy guidelines as this ensures that the bank management system adheres to the best cloud computing and database platforms.
  * The preferred programming languages are going to be Python for all the backend development of the software (primarily Flask and Python APIs) and using Azure as the cloud platform, which heavily relies on using Bicep. Javascript, Vue in specific, will be used to aid in the frontend development of the bank management system.
  * Visual Studio Code is going to be the main tool where all the programming and development is going to be carried out, and once the work is complete, it is going to be merged and deployed onto the main branch on GitHub. 
* Deploying the development and UAT of the frontend, backend, and infrastructure onto Azure resource groups are going to be time consuming, and any potential errors or incorrect syntax might result in no deployment.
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

1. Displaying the Homepage
   The entry point of the IE bank account, this is done by rendering the file HomePage.vue on the screen, which allows the user to interact with the features on the screen and give access to the other features (accessing the accounts pages).
Inputs: None, as it just a display
Output: Homepage content and button to access Accounts page 
Validation: None
Error Handling: will display an error message if the homepage screen could not be accessed
View Accounts page
The user will be taken to the Accounts page where they can view, edit, delete and add bank accounts through form submissions and interactions with an API from the backend.
Inputs: The code in AppAccounts.vue will display all the current data which is retrieved from the database through API calls.
Outputs: displays the list of all the accounts present in the database successfully 
Validation: Ensuring that all the fields are filled correctly and the current field is valid
Error handling: if an field is missing or is incorrect, display an error message
Create a New Account
The users can create a new account by filling in a form submission, that consists of their name, currency and country 
Inputs: The user should fill in all the information in the form, name, currency and country, where the name and currency are fill in the blank and the country is a drop down menu
Output: once the form is submitted, the newly created account is displayed on the Accounts page with a message describing the success of the account
Validation: the system will ensure that all the fields are filled correctly with no missing values and no invalid inputs
Error handling: if any errors are to incur, the system will display an error message to the user
Check Country Support
A dropdown menu is used in order to verify all the countries that are supported in the bank management system
Input: in the submission form of creating an account or when editing an account, the user can select a country from up to 192 countries
Output: the output is displaying the selected country as long as it is within the given list
Validation: there will be no output if the country is not supported in the dropdown menu
Error handling: an error message will appear if the user does not add a country from the menu
Check currency Support
The user can enter the currency they want to have their account in, and the system will only support currencies present in the documentation
Input: when creating the account, the user will manually insert the currency they want their account in
Output: is showing the inputted currency that is within the configuration of the bank management system
Validation: if the currency is not supported by the bank system, an error will occur and will request from the user to input a different currency 
Account Activity Status Display
The users can view whether their account is active or not based on the display on the Accounts page.
Inputs: When the user presses the “View Accounts” button the homepage
Output: the system will display all the user’s information, including the active/inactive status of each account in the bank management system
Validation: the system will ensure that the retrieved account status and that the associated account exists in the database
Error handling: If the database fails in retrieving this data, an error message will appear
Backend Communication with API
The backend will facilitate the communication between the frontend and the API, when the user first accesses the accounts page, the backend will send a POST request the information from the API then return the success or error messages.
Input: user request from the homepage to access the accounts will result in the backend sending a POST request to the API
Output: The API will be return either a success or error message
Validation: the system will ensure that the API request returns a valid response with minimal network issues
Error handling: if the API sends an error, the backend will prompt the frontend to display an error message. 
API Retrieval for all Existing Accounts 
When accessing the Accounts webpage, the API will retrieve all the information already existing in the database by sending a GET request to check if the account exists
Input: User requests to view all accounts
Output: the API will display all the accounts in a JSON file in the backend
Validation: the system will ensure that the account exists
Error handling: if the account does not exist, the system will display an error message or return an empty JSON section
Updating an Account
To update any information using the edit button, which sends a PUT  request to the backend 
Input: updated account information from teh user
Output: the new updated account information
Validation: make sure the account exists and ensures that all the edist made are valid
Error handling: if any errors were incurred or invalid changes were made, an error message will be displayed
Deleting an Account
To delete the information, once the user presses the delete button, the backend API will send a DELETE request and then delete the account
Input: the user presses the delete button on the homepage
Output: displaying a message that the account has been deleted successfully 
Validation: ensures that the account requested to be deleted exists before deleting it
Error handling: if the account does not exist or cannot be deleted, an error message will be displayed
Display Transactions History
The system will allow users to display all of the transactions unique to their account and account ID and shows all of them from the last 30 days
Input: the user selects their account to check transactions
Output: display of the transaction history of the account 
Validation: the system will ensure that the account exists 
Error handling: if there were any errors in retrieving the data from the database, an error message 
Make Deposits into Account
The user is able to deposit or add funds into the account
Input: the user’s account ID and amount they want to deposit 
Output: adding the deposit to the account and displaying a success message
Validation: ensure that a valid deposit amount is inputted (has to be positive) and the account is valid
Error handling: will display an error message if the account does not exist or the deposit amount is invalid
Withdraw Funds from Account
The user is able to withdraw funds from their account
Input: the amount of funds that they want to withdraw
Output: the amount that they withdrew and the new account balance
Validation: ensures that a valid and positive amount are withdrawn from the account, and does not exceed the amount that is currently available in the account and that the account itself is valid
Error handling: will display an error message if the account does not exist or the withdraw amount is invalid
Transfer Funds between Accounts
Transferring funds between accounts, such that the specified amount is deducted from the sender’s account and added to the receiver’s account
Input: the amount of funds that will be transferred from one account to another, and the account IDs of the sender and receiver 
Output: confirmation that the transfer is a success or if it is a failure, and changes in the account amount for both users
Validation: ensure that the sender does not transfer amounts more than is available in their account and that both accounts exist
Error handling: sending a message if their is invalidity in the transferred funds or the accounts associated with the transfer
Search for an Account
The ability to look for an account based on specified information, whether account ID, name, country or currency
Input: the user inputs the specific field that want to conduct a search for
Output: the database searches for what the user wants, and displays the search results on the screen or return that no account has been found
Validation: makes sure that the input fields are valid and they do exist in they database
Error handling: provide an error message if there is incorrect input 
Retrieve Account by ID
To retrieve all account details using the account ID
Input: the user enters the account ID they want to fetch and want the information from
Output: the database searches for the account ID, fetches its information and displays the account details
Validation: make sure that the account ID entered exists in the database
Error handling: provides an error message if teh account ID does not exist or an incorrect sequence or length was inputted by the user
Sorting and Filtering
Allows the users to sort and filter their accounts based on different criteria, such as currency, status, country an balance 
Input: the user selects whether they want to filter or sort, and choose the criteria for their respective choice
Output: depending on the user input, the database either performs the actions to sort the data within the account in a specific way (by date, by name, by kind) or filter it to show specific factors (currency, status)
Validation: ensures that the criteria chosen for filtering and sorting is valid  
Error handling: any invalidities inputted will result in displaying an error message
Timeout for the Session
If the user has not used the account for more than 5 minutes, the system will enter a timeout session, where they have to reenter the management account again to access the information
Input: inactivity of the user for 5 minutes 
Output: redirects the user to the homepage so they can sign in again into the account pages 
Validation: ensures that the user is logged out completely 
 View Account Statements
Input: the user should select a date range and account ID for which they wish to view the statements for
Output: The system retrieves and displays the detailed account statement, including deposits, withdrawals, transfers, and balances for the selected period.
Validation: Ensures that the selected date range is valid, and that the account exists in the system.
Error handling: If there are no transactions for the selected date range or if the account does not exist, the system displays an error message.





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
