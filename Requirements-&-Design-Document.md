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

1. **Displaying the Homepage**
   
   
    The entry point of the IE bank account, this is done by rendering the file HomePage.vue on the screen, which allows the user to interact with the features on the screen and give access to the other features (accessing the accounts pages). The output is all the homepage content and button to access Accounts page. An error message will be displayed if the homepage screen could not be accessed

2. **View Accounts page**


   The user will be taken to the Accounts page where they can view, edit, delete and add bank accounts through form submissions and interactions with an API from the backend. The input will be the code in AppAccounts.vue that will display all the current data which is retrieved from the database through API calls, and will then display the list of all the accounts present in the database successfully. Validity will be ensured by checking that all the fields are filled correctly and the current field is valid, ad if any field is missing or is incorrect, it will display an error message

3. **Create a New Account**


   The users can create a new account by filling in a form submission, that consists of their name, currency and country. The user should fill in all the information in the form, name, currency and country, where the name and currency are fill in the blank and the country is a drop down menu. Once the form is submitted, the newly created account is displayed on the Accounts page with a message describing the success of the account. The system will ensure that all the fields are filled correctly with no missing values and no invalid inputs and if any errors are to incur, the system will display an error message to the user

4. **Check Country Support**


   A dropdown menu is used in order to verify all the countries that are supported in the bank management system. In the submission form of creating an account or when editing an account, the user can select a country from up to 192 countries. The output is displaying the selected country as long as it is within the given list. There will be no output if the country is not supported in the dropdown menu and an error message will appear if the user does not add a country from the menu

5. **Check currency Support**


   The user can enter the currency they want to have their account in, and the system will only support currencies present in the documentation. When creating the account, the user will manually insert the currency they want their account in and then it will the inputted currency that is within the configuration of the bank management system. If the currency is not supported by the bank system, an error will occur and will request from the user to input a different currency 

6. **Account Activity Status Display**


   The users can view whether their account is active or not based on the display on the Accounts page. When the user presses the “View Accounts” button the homepage, the system will display all the user’s information, including the active/inactive status of each account in the bank management system. The system will ensure that the retrieved account status and that the associated account exists in the database. If the database fails in retrieving this data, an error message will appear

7. **Backend Communication with API**


   The backend will facilitate the communication between the frontend and the API, when the user first accesses the accounts page, the backend will send a POST request the information from the API then return the success or error messages. The user request from the homepage to access the accounts will result in the backend sending a POST request to the API. The API will then return either a success or error message, as the system will ensure that the API request returns a valid response with minimal network issues

8. **API Retrieval for all Existing Accounts** 


    When accessing the Accounts webpage, the API will retrieve all the information already existing in the database by sending a GET request to check if the account exists. The user requests to view all accounts and then the API will display all the accounts in a JSON file in the backend, and the system will ensure that the account exists. If the account does not exist, the system will display an error message or return an empty JSON section

9. **Updating an Account**


     To update any information using the edit button, which sends a PUT  request to the backend. The input will be updated account information from the user and consequently the new updated account information will be displayed on the webpage. The system will make sure that the account exists and ensures that all the edits made are valid and if any errors were incurred or invalid changes were made, an error message will be displayed

10. **Deleting an Account**


     To delete the information, once the user presses the delete button, the backend API will send a DELETE request and then delete the account. The user presses the delete button on the homepage. The output is displaying a message that the account has been deleted successfully. The system ensures that the account requested to be deleted exists before deleting it are valid, and if the account does not exist or cannot be deleted or is invalid, an error message will be displayed

11. **Display Transactions History**


      The system will allow users to display all of the transactions unique to their account and account ID and shows all of them from the last 30 days. The user selects their account to check transactions and the system displays the transaction history of the account. The system will ensure that the account exists and is valid, and if there were any errors in retrieving the data from the database, an error message will appear

12. **Make Deposits into Account**


     The user is able to deposit or add funds into the account. The input values are the user’s account ID and amount they want to deposit, and then output is adding the deposit to the account and displaying a success message. The system ensures that a valid deposit amount is inputted (has to be positive) and the account is valid and will display an error message if the account does not exist or the deposit amount is invalid

13. **Withdraw Funds from Account**


    The user is able to withdraw funds from their account, where they input the amount of funds that they want to withdraw and then output the amount that they withdrew and the new account balance. The system ensures that a valid and positive amount are withdrawn from the account, and does not exceed the amount that is currently available in the account and that the account itself is valid, otherwise it will display an error message if the account does not exist or the withdraw amount is invalid

14. **Transfer Funds between Accounts**


     Transferring funds between accounts, such that the specified amount is deducted from the sender’s account and added to the receiver’s account. The amount of funds that will be transferred from one account to another and the account IDs of the sender and receiver will be the input, and the output will be the confirmation that the transfer is a success or if it is a failure, and changes in the account amount for both users. The system ensures that the sender does not transfer amounts more than is available in their account and that both accounts exist, otherwise it will send a message if their is invalidity in the transferred funds or the accounts associated with the transfer

15. **Search for an Account**


     The ability to look for an account based on specified information, whether account ID, name, country or currency. The user inputs the specific field that want to conduct a search for and then the database searches for what the user wants, and displays the search results on the screen or return that no account has been found. The system makes sure that the input fields are valid and they do exist in they database, and will provide an error message if there is incorrect input 

16. **Retrieve Account by ID**


     To retrieve all account details using the account ID, the user enters the account ID they want to fetch and want the information from and then the database searches for the account ID, fetches its information and displays the account details. The system makes sure that the account ID entered exists in the database and provides an error message if the account ID does not exist or an incorrect sequence or length was inputted by the user

17. **Sorting and Filtering**


     Allows the users to sort and filter their accounts based on different criteria, such as currency, status, country an balance. The user selects whether they want to filter or sort, and choose the criteria for their respective choice and depending on the user input, the database either performs the actions to sort the data within the account in a specific way (by date, by name, by kind) or filter it to show specific factors (currency, status). The system ensures that the criteria chosen for filtering and sorting is valid and any invalidities inputted will result in displaying an error message

18. **Timeout for the Session**


     If the user has not used the account for more than 5 minutes, the system will enter a timeout session, where they have to reenter the management account again to access the information. If the system detects inactivity from the user for at least 5 minutes, it will redirect the user to the homepage so they can sign in again into the account pages 

19. **View Account Statements**


     The user should select a date range and account ID for which they wish to view the statements for. The system retrieves and displays the detailed account statement, including deposits, withdrawals, transfers, and balances for the selected period. The system ensures that the selected date range is valid, and that the account exists in the system. If there are no transactions for the selected date range or if the account does not exist, the system displays an error message.

20. **Account Balance Inquiry**


    The user can request to check the balance of their account, or how much funds are currently in their request. The input will be the user requesting to access their balance, and then the database will render this request and gather this information and display the information for the user. The system will ensure that the account ID that is entered is valid or in the system, and will send an error message otherwise saying the account cannot be found.


#### Requirements Traceability Matrix (RTM)
| **Requirement ID** | **Requirement Description**                         | **Priority** | **Verification**                                    | **Validation**                                      | **Output**                                                                                              |
|--------------------|------------------------------------------------------|--------------|----------------------------------------------------|----------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| R1                 | Displaying the Homepage                              | High         | Render the file on the screen                      | Homepage content and button displayed               | Display homepage content and error message if screen not accessed                                       |
| R2                 | View Accounts Page                                   | High         | Access the Accounts page                           | Verify all fields are filled correctly              | Display list of accounts and error message if any field is incorrect                                    |
| R3                 | Create a New Account                                 | High         | Form submission for name, currency, and country    | Ensure fields are filled correctly                  | Display new account on Accounts page, error message on invalid inputs                                   |
| R4                 | Check Country Support                                | Medium       | Select country from dropdown                       | Ensure selected country is within the given list    | Display selected country or error message if unsupported country is selected                           |
| R5                 | Check Currency Support                               | Medium       | Input currency and validate                        | Verify currency is supported by the system          | Display selected currency or error message if unsupported                                               |
| R6                 | Account Activity Status Display                      | High         | Display account status                             | Ensure account exists and status is retrieved       | Display active/inactive status, error message on failure                                                |
| R7                 | Backend Communication with API                       | High         | POST request to API on accounts access             | Validate API response                               | Success or error message from API                                                                       |
| R8                 | API Retrieval for all Existing Accounts              | High         | GET request to API                                 | Ensure accounts exist in the database              | Display list of accounts or error message on failure                                                    |
| R9                 | Updating an Account                                  | High         | PUT request to backend                             | Validate updated account information                | Display updated account or error message on invalid update                                              |
| R10                | Deleting an Account                                  | High         | DELETE request to backend                          | Ensure account exists and is valid                 | Display success message or error on failure                                                             |
| R11                | Display Transactions History                         | Medium       | Retrieve transaction history                       | Ensure account ID exists and transactions are valid | Display transaction history for the last 30 days or error message if data retrieval fails               |
| R12                | Make Deposits into Account                           | High         | Validate account ID and deposit amount             | Ensure account exists and amount is valid           | Display success message or error message on invalid account or amount                                   |
| R13                | Withdraw Funds from Account                          | High         | Validate account ID and withdrawal amount          | Ensure valid withdrawal amount and account          | Display new balance or error message if withdrawal fails                                                |
| R14                | Transfer Funds between Accounts                      | High         | Validate both account IDs and transfer amount      | Ensure valid transfer amount and accounts           | Display success or error message on invalid accounts or transfer                                        |
| R15                | Search for an Account                                | Medium       | Input search criteria (ID, name, country, currency)| Ensure search input is valid                       | Display search results or error message if no account found                                             |
| R16                | Retrieve Account by ID                               | Medium       | Fetch account details using account ID             | Ensure account ID exists in the database            | Display account details or error message if account not found                                           |
| R17                | Sorting and Filtering                                | Medium       | Sort/filter accounts based on chosen criteria      | Ensure valid input criteria                        | Display sorted/filtered accounts or error message on invalid input                                       |
| R18                | Timeout for the Session                              | Low          | Detect inactivity for 5 minutes                    | Ensure timeout logic triggers correctly             | Redirect to homepage for re-login after session timeout                                                  |
| R19                | View Account Statements                              | Medium       | Retrieve and display statements for date range     | Validate date range and account exists              | Display account statements or error message if no transactions or invalid account                       |
| R20                | Account Balance Inquiry                              | Medium       | Retrieve account balance                           | Ensure valid account ID                            | Display account balance or error message if account not found                                           |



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
1. Communication between the frontend, backend and database must be secured using HTTPS across both environments, Development and UAT. This ensures that all the data that is transmitted over the network is protected from unauthorized access and is encrypted and secure access to both environments
2. The management system will store the credentials securely and will provide them to the respective environments, Development and UAT, through the use of environment variables. The passwords are marked as secure in the Bicep files to prevent unauthorized access during deployment 
3. The use of role-based access control such as only authorized personnel can confirm actions such as creating, updating or deleting bank accounts. Access permissions must be assigned for both UAT and Development environments
4. The management system will use Azure PostgreSQL database firewall rules to prevent unauthorized IP addresses and services access, so that no one can access the database from an external network
5. Sensitive data, such as the users password and bank account information, should be stored in Azure Key Vault, which will keep it secure and safe.


<!-- TODO: describe 5 non functional requirements for application system security controls applied for each environment;

Reference links:
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview-security
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-security
-->

#### Availability and reliability
1. As per Azure Services’ Service Level Agreements (SLA), the system will maintain availability of 99.9% in both the Development and UAT environments, which ensures that the application is available to the users almost at all times
2. The windows for maintenance and system updates will be scheduled during off-peak hours, between 00:00 and 04:00, this will minimize disruption and ensure that users will not be influenced from the downtime
3. The management system will use Azure PostgreSQL flexible servers which have built-in high availability features that ensure when a failure happens, there is a standby server ready for automatic failover, to ensure that there are minimal times where the system is not available. It will take the standby features 15 minutes before they fully come into effect.
4. Azure ensures that the product is available globally, and that the application and database services are available in multiple regions, in my case, the services are deployed in the North Europe region.
5. Regular stress tests should be carried out on the software, especially as the database and services start to expand in size, to ensure that the system maintains high reliability by testing its ability to handle high loads and user traffic efficiently.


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
1. The system will automatically perform daily backups of the SQL database, and it will retain the backups for a minimum of 7 days, so that in the case of system failure, the database is restored to the most recent backup with minimal loss of data.
2. The system will implement a disaster recovery plan for Azure App Services, ensuring that if the primary region experiences any failures, the services can be restored from a secondary region within 2 hours.
3. The system will also implement a point-in-time recover (PITR) for the PostgreSQL database, such that if any data losses occur, the system can be restored to any specific point in within the retention period, which would be every 14 days
4. The system will define a Recovery Time Objective of 1 hour, meaning that if any system failures occur, it would take 1 hour for the system to be restored to its last saved operational state, and an RTO will ensure that this will be done smoothly
5. Implementing monitoring systems that monitor performance, detect any issues or failure, and then consequently send alerts to the support team to resolve them, ensuring a 10-minute response time

<!-- TODO: describe 5 non functional requirements for system recoverability, which is the ability to restore the system to a specified operational level after a disaster or other failure. Recoverability aims to minimize the time and data lost during a system failure.

Reference links:
- Disaster recovery overview: https://learn.microsoft.com/en-us/azure/reliability/disaster-recovery-overview
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server
-->

#### Business Continuity
1. The system will automatically failover to a pre-configured backup infrastructure, meaning that copies of the Azure infrastructure and PostgreSQL are stored in a secondary region so that if failures occur in the primary region, it can fall back to copies stored in other regions
2. The system should employ real time data replication between the primary region and all other secondary regions, since unexpected failures or errors can happen at any time, so it ensures that no data loss is carried on in case of disasters. 
3. IE Bank Corp should conduct disaster recovery and test drills twice a year (or every 6 months) to ensure the business continuity plan is effective and all the plans set in action are ready to work in case of disaster 
4. The system will have a high availability architecture implemented which ensures business continuity as it ensures that the essential software, which is the bank management system, will continue to operate uninterrupted in the case of any failures
5. The system will implement a Recovery Time Objective of 1 hour, which is the time frame in which all the critical functions must be restored and operational after a disaster event occurs.

<!-- TODO: describe 5 non functional requirements for business continuity, which is the ability of an organization to maintain essential functions during, as well as after, a disaster has occurred. Business continuity aims to minimize the impact of a disaster on the organization.

Reference links:
- Business Continuity Management Program: https://learn.microsoft.com/en-us/azure/reliability/business-continuity-management-program
-->

#### Cost management
1. The system will use PostgreSQL’s database, which is more cost effective in comparison with Azure’s Business Crtifical database tier, as it provides all its services for a range between 110-140 euros for 10 GB of storage in Spain, which is suitable for the bank management system as it has a medium to high workload. This ensures that the system uses the most cost effective option and it will prevent the company from overspending on database storage. For example, despite its storage effectiveness and its ability to ensure that there are multiple replicas stored separately, Azure’s Business Critical database tier will be more resilient but less cost efficient as it will cost approximately 800 euros per month for 10 GB of storage in Spain, which is about 5 times more than the cost of PostgreSQL.
2. It is essential that this system leverages auto-scaling so that it ensure that there isn’t any over-provisioning of resources, which will ultimately reduce costs during periods of lower demand
3. The system will implement a cost alert and budgeting tools using Azure’s cost management features, that notifies us of any unexpected spending spikes (such as excessive unexpected deployments of the software on to Azure)
4. We can consider batching API requests or adjusting polling intervals to minimize the number of API calls, which will reduce the costs. This is because even though Azure’s Application Insights provides up to 1000 free API calls, and charges 0.009 euros for each additional request, but in the case of the bank management system, there is an expected of 7000 daily API calls, which increases the daily costs of 0.06 euros, so implementing batching will reduce daily costs
5. The team can implement right-sizing of company resources, such that we will assess the utilization of company resources every two weeks and adjust them to match the actual usage of such resources, this includes CPU, memory and database storages.

Sides notes:


Overall Estimated Cost Per Day →  4.6 euros


Overall Estimated Cost Per Month → 138 euros


<!-- TODO: describe 5 non functional requirements for cost management, which is the process of planning and controlling the budget of a project or business. Cost management aims to minimize the cost of the project or business.

Reference links:
- Gets started: Manage cloud costs: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/get-started/manage-costs
- Azure App Service: https://azure.microsoft.com/en-us/pricing/details/app-service/linux
- PostgreSQL: https://azure.microsoft.com/en-us/pricing/details/postgresql/flexible-server/
-->

#### System maintenance and support
1. The system will utilize Azure Monitor which provides real-time monitoring of the application performance, infrastructure health and will present all the usage metrics. If any issues arise within the system, alerts will be sent to notify the support team, which will allow instant and proactive solutions before they affect the users, with an aim of attending to the issue within a maximum of 10 minutes
2. To provide continuous user support, an online help desk that is available 24/7 or a support ticketing system, which allows the users to report any issues incurred, request further assistance when using the management system and even track the status of their requests or questions. The ticketing system will have a maximum waiting time of 1 day (24 hours)
3. The system will use the Log Analytics in the Azure Monitor to collect, analyze and query logs from the applications, its infrastructure and security events. This will allow the support team to identify any performance issues and address them as soon as possible, which will minimize the downtime it will take for system maintenance in such instances.
4. The support team should have a disaster and recovery plan set in place, such as if any failures or disasters are incurred, this plan shuold outline how the services are to be stored and ensures data integrity maintenance.
5. To keep up with system maintenance, regular software updates will be deployed to ensure that any security issues are resolved and performance improvements are done so that the user’s experience is not disrupted. Such updates should be done weekly, preferably on Sundays from 00:00 - 04:00, as it will provide minimal disruptions to the users. 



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

**Case 1: Create Account**

| **Use Case Name**       | Create Account |
|-------------------------|----------------|
| **Summary**             | Creating a new account allows a user to add an account to the bank management system by filling out a form with required fields. |
| **Basic Flow**          | 1. User navigates to the "Create Account" page. <br> 2. System requests user input for account details (e.g., name, currency, country). <br> 3. User enters account information into the form. <br> 4. System validates the input to ensure all required fields are filled and correct. <br> 5. System creates the new account in the database. <br> 6. System displays a confirmation message showing that the account was successfully created. |
| **Alternative Flows**   | Step 4: If required fields are missing or invalid, the system displays an error message and the user must correct the form inputs before resubmitting. |
| **Extension Points**    | None |
| **Preconditions**       | User must be logged in. |
| **Postconditions**      | The account is successfully created and stored in the database, and it becomes accessible through the Accounts page. |
| **Business Rules**      | The system must ensure that account names are unique for each user. <br> Supported countries and currencies must be selected from predefined lists. |


**Sequential Diagram 1**

![Create Account Sequence Diagram](https://github.com/talineshawwaa/ie-bank-fe/blob/main/images/Sequence1.png)


**Case 2: Updating Account**

| **Use Case Name**       | Edit Account |
|-------------------------|--------------|
| **Summary**             | Allowing the user to edit account information, such as their name, the currency chosen, or the country chosen. |
| **Basic Flow**          | 1. User navigates to the edit button displayed on the Accounts page. <br> 2. System displays the account information in an editable form. <br> 3. User updates the field they want. <br> 4. User submits changes. <br> 5. System validates the updated information. <br> 6. System saves the changes and displays the changes alongside the new changes made to the account. |
| **Alternative Flows**   | Step 4: If any of the fields are missing or filled incorrectly, the system will display an error message and the user must correct such input before submitting. |
| **Extension Points**    | None |
| **Preconditions**       | The user must be logged in and the account they are editing must exist. |
| **Postconditions**      | The user’s changes are successfully added to the system’s database and will be displayed on the Accounts page. |
| **Business Rules**      | The user must ensure all the fields are complete. |


**Sequential Diagram 2**
![Create Account Sequence Diagram](https://github.com/talineshawwaa/ie-bank-fe/blob/main/images/Sequence2.png)


**Case 3: Deleting Account**

| **Use Case Name**       | Delete Account |
|-------------------------|----------------|
| **Summary**             | Allowing the user to delete one of their accounts from the management system. |
| **Basic Flow**          | 1. User navigates to the delete button displayed on the Accounts page. <br> 2. System displays a confirmation prompt asking if the user is sure they want to delete the account. <br> 3. User confirms deletion. <br> 4. System validates the account exists. <br> 5. System deletes the account. <br> 6. System saves changes and displays a success message on the screen. |
| **Alternative Flows**   | Step 4: If the account does not exist or cannot be deleted, the system will display an error message and the user must correct such input before submitting. |
| **Extension Points**    | None |
| **Preconditions**       | The user must be logged in, and the account they are deleting must exist. |
| **Postconditions**      | The user’s changes are successfully added to the system’s database and will no longer be displayed on the Accounts page. |
| **Business Rules**      | The user must ensure that only existing accounts are deleted. |


**Sequential Diagram 3**
![Create Account Sequence Diagram](https://github.com/talineshawwaa/ie-bank-fe/blob/main/images/Sequence3.png)

<!-- TODO: Add at least 3 use case and sequence diagram/s and explain each use case. This sample table can be useful to qualify each use case.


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

![Create Account Sequence Diagram](https://github.com/talineshawwaa/ie-bank-fe/blob/main/images/ER.png)

<!-- TODO: Add an entity relationship diagram that represents the data model of the system. -->

### Data flow diagram

![Create Account Sequence Diagram](https://github.com/talineshawwaa/ie-bank-fe/blob/main/images/DataFlow2.png)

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

**LOCAL DEVELOPMENT ENVIRONMENT**

This environment was used in the early stages of development, where it was mainly used to edit code, work or add the different features (to add the homepage and add the country section) and testing the functionality of the frontend and backend. This was carried out on Visual Studio Code, and all of the testings were run locally using the links provided when running npm serve build for the frontend and running the main file in the backend. As for the local servers, the frontend heavily relied on Vue.js servers, and for the bankend the Flask development server was used. It was important to start on a local environment because it is not expensive (basiclaly for free) and we can ensure that the management system works efficiently before deploying it or connecting it to a cloud environment. Every change made locally was then pushed to the main branch on my forked GitHub repository. The configurations for this environment were stored in the infrastructure repository under the file .dev.paramaters.json, so that when it is deployed we can ensure successful deployment.

**CLOUD DEVELOPMENT ENVIRONMENT**

This environment was hosted on Azure, and was used for shared testing and development integration. This environment enables more collaboration as once all the changes are made and deployed, tehse changes can be seen by all developers and the affect of any changes made to the code can be witnesses in a real-life context. The Azure App Service hosted the frontend and backend services within the cloud, GitHub actions were used for continuous integration and continuous deployment to automatically deploy the changes made to the frontend, backend and infrastructure to the cloud environment, and any pushes to the branch will result in an automatic deployment. This is important to ensure that all the changes are automatically saved to the cloud so that if any local failures are incurred, there is always a backup. This environment is essential so that we can form the UAT environment. To ensure successful deployment, the environment variables and secrets for the development and UAT environments were inputted into GitHub actions, so that it can facilitate the deployment to the cloud.

**USER ACCEPTANCE TEST (UAT) ENVIRONMENT**

This environment is created to have a controlled environment where the system undergoes validation and verification from the stakeholders so that they make sure it meets the business requirements. The system runs in isolation from the development environments. Similar to the development environment, it will have its own Azure App Services under the UAT name, and even the GitHub actions are made to be UAT-specific and triggers for this environment to deploy its pipeline. This is important to as it will help test the system from the perspective of the user and ensures that all the codes are running effectively without any errors or setbacks. It will also have its own environment, variables and secrets on GitHub, such that it is similar to the development environment, but runs in isolation, especially for the frontend where the UAT build is also done in isolation so that both frontends do not collide. The configurations for this environment were stored in the infrastructure repository under the file .uat.paramaters.json, so that when it is deployed we can ensure successful deployment.


<!-- TODO: Describe the environments the proposed system requires: local development environment, cloud  development environment and user acceptance test environment.

Describe the purpose of each environments and the components they are made of.
-->

### Release strategy

The release strategy was determined in such a way that ensures smooth, incremental deployment of both the code (frontend and backend) and infrastructure across all the environments, local, cloud and UAT environments. 

In terms of the deployment, we had to deploy three sections, the frontend which allows the users to interact with the system, the backend (handles API requests) and the infrastructure which defines the cloud infrastructure in a Bicep file. For each environment, development and UAT, the frontend stored the database connections and names in .env.dev and .env.uat files. Once these files are ready, all the changes were pushed onto a branch on GitHub, and deployment started from infrastructure to ensure all the for the cloud are available, then we deployed the backend and frontend. The infrastructure consists of the environment configurations for both the development and UAT environments in the form of JSON files. 

The release strategy started with the development environment, where all the changes to the codes and any debugging was done locally on an isolated branch from the main branch, and was then pushed onto GitHub. Unit and functional tests were carried out before pushing the edits to ensure everything was running smoothly. Once this is complete, the deployment of the development environment began, which started with developing manually triggering the workflow to ensure its deployment without any failures. Then, the code was integrated and tested in the cloud development environment with automatic deployments triggered via CI/CD. Once these were successful, we could move to the deployment of the UAT

The deployment of the UAT required to first copy all the configurations made for the development environment, but now make them specific for the UAT environment. Once all the variables are configured, formal deployment is carried out. The deployment was made automatically such that whenever changes were made on my branch, it will only trigger actions on the development environment. Once all the changes are made, a pull request is made to merge my branch with the main branch, and this will allow the automatic deployment of the edits to the UAT environment for testing. Any bug fixes that need to be made are sent to the development environment and the cycle repeats.



<!-- TODO: Describe how you have designed your release strategy. Include a description of the elements you need in order to deploy your code and infrastructure to each of the environments you have defined.
-->

## Software Quality Assurance (SQA)

### Test plan

Testing is an integral part of the process and it ensures the functionalities of the software are operating correctly outside the development environment. I conduced three types of test, unit tests and functional tests, which primarily focused on the backend and ensured correct retrieval from the database, as well as using a User Acceptance Test (UAT) environment. 

**Testing approaches**

1.  Unit Tests
    A unit test’s main aim is to test the smallest, isolated pieces of code in a software, and this ensures that the “unit” of code selected behaves correctly under different conditions.

I performed two types of unit test:
* **Creating an account**
  This is where a new account is added and is tested to ensure that every unit of code is implemented correctly, and checks that the name, account_number, balance, currency, status, and country are defined correctly. Below is the implementation of this test: 

```python def test_create_account(): """ GIVEN an Account model WHEN a new Account is created THEN check the name, account_number, balance, currency, status, country, and created_at fields are defined correctly """ account = Account('John Doe', '€', 'Spain') assert account.name == 'John Doe' assert account.currency == '€' assert account.account_number != None assert account.balance == 0.0 assert account.status == 'Active' assert account.country == 'Spain' ```


* **Ensure that the activity status is set to its default value**
  Given an Account model, when a new Account is created we have to check to make sure that the the status is defaulted to 'Active', and its implementation can be seen below:

```python def test_default_status(): """ GIVEN an Account model WHEN a new Account is created THEN check the status is defaulted to 'Active' """ account = Account('Jane Doe', '€', 'Germany') assert account.status == 'Active' ```

When conducting the unit tests, it can be seen that both tests passed successfully, showing us that both units of code ran successfully and behave correctly when any information is given to them


2. **Functional Tests**
A functional test focuses on testing specific features in the software as a whole. It checks the system’s functionality against specific behavior and makes sure it runs correctly from the user perspective. In my test cases, it heavily relied on ensuring the backend communication with the API runs correctly, and retrieves the data from the user as needed.

I performed the following functional tests
* **test_get_accounts()**
  This is for retrieving an account, such that when when the '/accounts' page is requested (GET), we check the response is valid

  ```python def test_get_accounts(testing_client): """ GIVEN a Flask application WHEN the '/accounts' page is requested (GET) THEN check the response is valid """ response = testing_client.get('/accounts') assert response.status_code == 200 ```

* **test_dummy_wrong_path()**
  When a wrong path is selected, a GET request is sent to the backend and then we check if the response is valid

  ```python def test_dummy_wrong_path(): """ GIVEN a Flask application WHEN the '/wrong_path' page is requested (GET) THEN check the response is valid """ with app.test_client() as client: response = client.get('/wrong_path') assert response.status_code == 404 ```
  
* **test_create_account(testing_client)**
  Tests the creation of a new account when the '/accounts' page is posted to (POST)  then check the response is valid and the account is created correctly

  ```python def test_create_account(testing_client): """ GIVEN a Flask application WHEN the '/accounts' page is posted to (POST) THEN check the response is valid and the account is created correctly """ response = testing_client.post('/accounts', json={'name': 'John Doe', 'currency': '€', 'country': 'Spain'}) assert response.status_code == 200 data = response.get_json() assert data['name'] == 'John Doe' assert data['currency'] == '€' assert data['country'] == 'Spain' assert data['status'] == 'Active' ```

* **test_update_account(testing_client)**
  This is related to editing the information on the account, when an account is updated (PUT) on '/accounts/<id>', we check that the response is valid and contains the updated data

  ```python def test_update_account(testing_client): """ GIVEN a Flask application WHEN an account is updated (PUT) on '/accounts/<id>' THEN check the response is valid and contains the updated data """ # Create an account first response = testing_client.post('/accounts', json={'name': 'John Doe', 'currency': '€', 'country': 'Spain'}) data = response.get_json() account_id = data['id']

# Update the account
response = testing_client.put(f'/accounts/{account_id}', json={'name': 'John Smith'})
assert response.status_code == 200
updated_data = response.get_json()
assert updated_data['name'] == 'John Smith'
```




* **test_delete_account(testing_client)**
  When an account is deleted (DELETE) on '/accounts/<id>', then check the account is successfully deleted

* **test_get_single_account(testing_client)**
   When an account is retrieved (GET) on '/accounts/<id>' then check that the response is valid and contains the correct data

As you can see, all the tests have passed successfully, ensuring our codes does exactly what it is intended to do, without any errors


To run the tests
All the test
``python -m pytest -v --cov=iebank_api``


If you want to run them individuall
``pytest \tests\functional\test\routes``

``pytest \tests\unit\test\routes``


The outcome of the tests



3. **Dev and UAT testing**
After making sure all the tests above passed, I had to conduct actual tests for the functionality of the codes in the development and UAT environment, to see if any features needed any editing and to see if any bugs were encountered so they could be edited.


In order to ensure the success of these tests, I updated and configured the GitHub workflow conditions to align with the GitHub flow and Git feature branch workflow strategies:
The development branch will run on any branch but the main branch as it is continuously being edited
The UAT environment is only triggered after merging the branch to the main branch and will deploy the main branch only
If the workflow was triggered manually, both deployments occurring at the same time

I started with the Dev environment, since this environment is specific to the developers, and any bug fixes can be done instantly, without deploying it for the UAT environment. This was carried on my own branch to avoid any bug fixes, and the following tests were carried out:
Creating an account
Filling in the “submission form”, which helped in ensuring that the country dropdown functions correctly
Editing an account
Deleting an account 
Checking the backend and database to ensure any additions, edits or deletions are reflected in the database

The UAT environment is used before the web application is deployed, allowing clients to verify that all requirements are met and test different functionalities.The UAT deployment was done after all the bug fixes were carried out with the development environment, and the same tests done in the Dev environment were carried out in the UAT environment. However, when rerunning the UAT it starts from the beginning as it is just a testing platform.



<!-- TODO: The following Test Plan sections contain a project-specific description of testing for this project.
- Testing Approach: A general overview of the plan for testing the entire system is given here. Included are how each major group of software features will be tested, major testing activities, techniques, and testing tools to be used.
- Tests to be Performed: This describe a detailed explanation of the tests that have been planned for the product.

Given the limited time and resources available for testing in this assignment, limit the scope to the tests to be performed on the backend API
-->
