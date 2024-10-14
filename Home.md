# IE Bank Account Management System Enhancement

The management of IE Bank Corp. has decided to enhance the bank account management system to improve functionality and user experience. The previous IT team initiated this project, and the new team is tasked with completing the remaining work to meet the bank's and its customers' needs.

## Key Features of the Project:
- The web application will display a home page upon opening the root URL of the current website, providing users with easy navigation.
- The application will allow users to add a new field for bank account data, specifically for the country, enabling users to submit the account country when creating a new account.

### Primary Objectives:
- Implementing a functional home page for the web application.
- Integrating a new field for account country submission during account creation.

---

## Assumptions and Constraints

### Assumptions
The successful development of the enhanced bank account management system depends on the key assumption that the existing IT infrastructure at IE Bank Corp. will remain stable and accessible, allowing for the continuation of previous work. Any changes to this assumption, such as existing code containing errors or being poorly written, could significantly impact the project's outcomes and requirements.

### Constraints
- The system must comply with banking industry regulations and security standards, including data privacy laws such as GDPR for the storage and handling of customer information.
- The front-end of the web application is built using Vue.js (a JavaScript framework), and the back-end uses Python APIs. To ensure consistency and seamless integration, all new features should be developed using these same technologies.

---

## General System Description

### System Context
The IE Bank Account Management System allows users to manage their bank accounts through a web interface. It consists of:
- **Frontend**: IE Bank Website.
- **Backend**: IE Bank API.
- **Database**: IE Bank Database (PostgreSQL).

### Infrastructure Architecture Design
The backend is responsible for processing user requests and interacting with the database. It communicates with the frontend through API calls.

---

## Environments Design
Three main environments have been created for this project:
1. **Local**: Used during the early stages of development for testing on local machines.
2. **Development**: Once stable, code moves to this environment for further integration and testing.
3. **UAT** (User Acceptance Testing): Used for end-user testing before deployment to production.

As of **Monday, October 14th, 2024**, the web application is being developed for the UAT environment. Afterward, users’ feedback will be reviewed to introduce new features, fix bugs, or proceed to production deployment.

---

## Release Strategy
The release strategy follows a structured approach across the three environments (local, development, UAT). Deployment to the **development** and **UAT** environments is automated using GitHub Actions. 

### Key Tools:
- **Azure App Service**: Used for hosting the web application.
- **PostgreSQL**: For database services.
- **CI/CD Pipelines**: Automated processes to build, test, and deploy the application.

---

## Functional Requirements
1. **Create Account**: Users can create an account by providing their name, selecting a currency, and choosing a country from a dropdown list.
2. **Error Handling on Account Creation**: Displays error messages if the account creation form is incomplete or invalid.
3. **Retrieve All Accounts**: Users can view a list of all accounts with details such as account number, status, country, and balance.
4. **Retrieve Account by ID**: Users can search for an account using the account number and retrieve account details.
5. **Check Currency Support**: Users can check supported currencies for each account.
6. **Account Balance Inquiry**: Users can check their current balance dynamically through a backend API call.
7. **Check Account Status**: Users can view the account status (active or inactive).
8. **Make Deposits**: Users can deposit funds, which updates the balance immediately.
9. **Withdraw Funds**: Users can withdraw funds, decreasing the account balance.
10. **Make Transfers Between Accounts**: Users can transfer funds between accounts, with real-time balance updates.
11. **Edit Account Name**: Users can edit their account’s name.
12. **Change Account Currency**: Users can change the currency supported by their account.
13. **Update Account Country**: Users can update their account’s country.
14. **Delete Account**: Users can delete an account by its unique ID.
15. **Display Account Activity (Log)**: Users can view account activity such as deposits, withdrawals, and transfers.
16. **Account Search**: Users can search for accounts by name, country, or account number.
17. **Real-time Balance Update After Transactions**: Updates are reflected immediately on the frontend.
18. **Form Validation**: Ensures correct inputs in forms for account creation and updates.
19. **Multiple Account Management**: Users can manage multiple accounts simultaneously.

---

## Non-Functional Requirements

### Security
- Ensure data transmission is secured with HTTPS and SSL certificates.
- Implement Azure Active Directory for user authentication.
- Store sensitive data in Azure Key Vault.
- Protect the app using Azure’s DDoS protection and firewalls.

### Availability and Reliability
- Ensure redundancy across multiple regions.
- Regular backups and automatic failover systems.
- Continuous monitoring with Application Insights.

### Recoverability
- Automated backups every 30 minutes.
- RTO (Recovery Time Objective) of under 30 minutes.
- Geographic redundancy for disaster recovery.

### Business Continuity
- Utilize redundant systems such as load balancers and failover servers.
- Regular disaster recovery drills.
- Clear communication plans during outages.

---

## Cost Management
- **PostgreSQL Database**: Approx. 140€/month for 10GB of storage.
- **Azure Application Insights**: 0.009€ per additional request beyond 1,000 free API calls.
- Overall Estimated Cost Per Day: 4.7€
- Overall Estimated Cost Per Month: 140€

---

## System Maintenance and Support
- Regular software updates and performance improvements.
- Monitoring system to track performance metrics and error logs.
- A dedicated help desk for user support.
- Updated documentation for system architecture and user procedures.
- A disaster recovery and incident response plan for unexpected outages.

---

## Software Modeling

### Use Case and Sequential Model
- **Use Case Diagram**: Shows key user interactions with the system.
- **Sequential Model Diagram**: Describes the sequence of interactions.

### Entity Relationship Diagram (ERD)
- Describes the **Accounts** table structure, including fields like account number, status, country, and balance.

### Data Flow Diagram (DFD)
- Outlines how data moves between the frontend, backend, and database.

---

## Software Quality Assurance (SQA) Requirements

### Test Plan
- **Functional Testing**: Automated tests for key functionalities, such as account creation and retrieval.
- **Unit Testing**: Verifies the integrity of individual components.
- **User Acceptance Testing (UAT)**: Involves real users to ensure the application meets their needs and expectations.
