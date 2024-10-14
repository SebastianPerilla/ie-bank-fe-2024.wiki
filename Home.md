# Project Overview: IE Bank Corp. Account Management System Enhancement

The leadership at IE Bank Corp. has prioritized upgrading the bank account management system to enhance both its functionality and the user experience. A previous IT team had already initiated the project, and the current team has been tasked with finishing the remaining components to meet both the bank’s internal requirements and customer expectations.

## Key Project Features

The application will provide users with the following key features:

- Upon accessing the root URL, a home page will be displayed, giving users easy navigation through the web interface.
- A new feature will be added that allows users to input the country associated with their bank account during the account creation process.

The primary goals of this project are:

- Implementing a fully functional home page for the web interface.
- Adding functionality for users to submit the account country during the account setup process.

## Assumptions and Constraints

### Assumptions  
The completion of this project is based on the assumption that the current IT infrastructure at IE Bank Corp. remains stable and accessible. Any unexpected issues with the existing codebase, such as bugs or poorly written sections, could hinder progress and affect overall project timelines.

### Constraints  
The main constraints for this system include adherence to banking regulations and security standards, particularly around data privacy (e.g., GDPR). Furthermore, the front-end of the system is built using Vue.js, while the back-end relies on Python APIs. Any new features added must align with these technologies for smooth integration.

## General System Description

### System Context  
The IE Bank Account Management System is designed to allow users to manage their bank accounts through a web-based interface. It consists of a front-end (IE Bank Website), a back-end API, and a PostgreSQL database to store account details.

- The front-end is what users interact with, allowing them to view, manage, and perform operations on their accounts.
- The back-end processes user requests, communicates with the API, and manages interactions with the database to handle all data operations behind the scenes.

### Infrastructure Architecture  
The infrastructure is built to support multiple environments, each serving a distinct role in the software development lifecycle: local, development, and UAT (User Acceptance Testing). The project is currently focused on developing for the UAT environment, where end-user feedback will be gathered to refine features, address bugs, and prepare for production deployment.
![image](https://github.com/user-attachments/assets/9cae89d2-d11e-498c-aa7a-56131ea6eaa2)


## Release Strategy

The release process follows a structured pipeline across the three environments. Development begins locally, where developers test and refine code on their machines. Once stable, the code moves to the development environment for further testing and integration.

Deployments to both the development and UAT environments are automated using GitHub Actions. These actions use workflows consisting of multiple jobs, each broken down into individual steps executed sequentially. Automated runners handle the execution of these workflows whenever they are triggered.

The development environment uses CI/CD pipelines to automatically build, test, and deploy the application using Azure App Services and PostgreSQL. After stability is ensured, the application is moved to UAT, where stakeholders perform acceptance testing.

## Functional Requirements

- **Create Account:** Users can create new accounts by inputting details such as name, currency, and country. The new account appears on the page after successful creation.
- **Account Error Handling:** Users receive an error message if account creation fails due to missing or invalid details.
- **Retrieve Accounts:** Users can fetch and view a list of all accounts, including relevant details like country, account status, and balance.
- **Retrieve by Account ID:** Users can search for specific accounts using their account number.
- **Check Currency Support:** Users can view supported currencies directly on the interface.
- **Balance Inquiry:** Users can check their current balance, updated dynamically via API.
- **Account Status Check:** Users can verify whether their account is active or inactive.
- **Deposits:** Users can add funds to their accounts, with the balance updated instantly.
- **Withdrawals:** Users can withdraw funds, and the balance adjusts in real-time.
- **Fund Transfers:** Users can transfer funds between accounts, with both account balances updated immediately.
- **Account Edits:** Users can modify account names, currencies, or the country of registration, with changes reflected on the frontend after a backend update.
- **Account Deletion:** Users can delete accounts via a unique ID, with updates reflected on the web page.

## Non-Functional Requirements

### Security  
All data must be transmitted securely via HTTPS, with SSL certificates enabled to prevent insecure HTTP traffic. User authentication will be handled using Azure Active Directory, and sensitive information will be stored in Azure Key Vault. Further security measures will include restricting access to the application via IP whitelisting, along with enabling Azure’s DDoS protection and firewall capabilities.

### Availability and Reliability  
The system must provide redundancy across multiple geographic regions to prevent single points of failure, with automated failovers tested regularly. Continuous monitoring will track system health, and alerts will be configured to notify the support team in case of any issues. Backups must be done daily, with recovery times kept under 30 minutes.

### Recoverability  
Recoverability is critical to maintaining business continuity. Regular backups should occur every 30 minutes to minimize potential data loss. The system should target a Recovery Time Objective (RTO) of under 30 minutes and should employ geographic redundancy to ensure swift failover during failures.

### Business Continuity  
To ensure service continuity during disasters, the system should store account data across multiple geographically distributed data centers. The architecture should include redundant systems such as load balancers and failover servers. Regular disaster recovery drills will be conducted to ensure readiness.

## Cost Management

For cost-efficiency, Azure’s Business Critical database tier and PostgreSQL database services will be leveraged, with auto-scaling features in place to optimize costs during periods of lower demand. GitHub Actions and Azure Application Insights will be utilized, with efforts made to minimize unnecessary API calls and optimize storage costs.

- **Estimated Daily Cost:** €4.7
- **Estimated Monthly Cost:** €140

## System Maintenance and Support

### Sequential Model
![image](https://github.com/user-attachments/assets/b40eb121-776e-4f07-9b08-da19b6f43650)

#### Entity Relationship Diagram
![image](https://github.com/user-attachments/assets/a5984026-019b-4d1a-9871-9541a1cc6702)

#### Data Dictionary
![image](https://github.com/user-attachments/assets/6c4264df-db20-4feb-8652-0e7338f904d6)

#### Data Flow Diagram
![image](https://github.com/user-attachments/assets/cf6f1572-a5b8-47f1-8d1c-eefbb5dcecc1)






System maintenance will involve regularly scheduled software updates and security patches to prevent disruptions. A dedicated monitoring system will track key performance metrics, error logs, and other indicators of system health. Users will have access to support through a help desk, with documentation maintained for both developers and users.

## Software Quality Assurance

### Test Plan  
The testing strategy includes a robust suite of automated functional tests to ensure the application works as intended. Unit tests will validate the integrity of individual components, particularly account creation and balance management. Finally, User Acceptance Testing (UAT) will ensure that real users can effectively interact with the system in a production-like environment before the final deployment.
