# Introduction
## General System Description
### Dev Environment
- **Dev App Service Plan**: Hosts the development version of the web app.
- **Dev Web App Frontend**: The frontend using Vue Framework that interfaces with users.
- **Dev Web App Backend**: Handles business logic and API communication with the frontend and the database.
- **Dev Postgres Database**: Development database instance used for testing data storage and retrieval.

### UAT Environment
- **UAT App Service Plan**: Mirrors the production environment for User Acceptance Testing.
- **UAT Web App Frontend**: The frontend for UAT, used for testing UI and user interactions.
- **UAT Web App Backend**: Handles backend logic during UAT. API communication is tested here for stability.
- **UAT Postgres Database**: Database instance containing realistic (or anonymized) data for UAT.

### Production Environment
- **Production App Service Plan**: The production hosting environment for live users, scalable for high traffic.
- **Production Web App Frontend**: Frontend used by live users in the production environment.
- **Production Web App Backend**: Handles the main business logic and API interactions in production.
- **Production Postgres Database**: The production database, handling all live data with appropriate redundancy and backups.

### GitHub Workflow
- CI/CD pipeline that automates deployments across Dev, UAT, and Production environments.
## System Context
### External Actors
- **Developers**: Interact with the **Dev Environment** to develop, test, and deploy code. They push code through GitHub, which triggers automated CI/CD pipelines.
- **Business Analysts**: Use the **UAT Environment** to test and validate the system features before moving to production. They simulate end-user scenarios.
- **End Users**: Interact with the **Production Environment**, accessing the frontend to create and manage bank accounts. They interface indirectly with the backend and database via the frontend.

### System Components
1. **Frontend**: A web interface that allows users to interact with the system, deployed in all three environments.
2. **Backend**: A REST API that handles business logic, data validation, and communication with the PostgreSQL database.
3. **Database**: A PostgreSQL instance used to store user and account data, deployed separately in each environment (Dev, UAT, and Production).


## Assumptions

1. **Consistent Environments**:  
   The Dev, UAT, and Production environments are consistent in their infrastructure setup (App Service Plans, Web Apps, and PostgreSQL databases) to ensure smooth transitions during deployment and testing.

2. **Automated CI/CD Pipeline**:  
   The GitHub workflow is fully configured to handle automated builds, tests, and deployments across all environments without manual intervention.

3. **PostgreSQL Availability**:  
   PostgreSQL databases in each environment (Dev, UAT, Production) are available and properly configured with relevant schemas, allowing seamless data storage and retrieval.

4. **User Roles and Permissions**:  
   Appropriate user roles (developers, business analysts, end users) are set up with proper access control to ensure secure interactions with the Dev, UAT, and Production environments.

5. **Valid Data in UAT Environment**:  
   The UAT environment contains valid or anonymized data that accurately reflects production-like scenarios for testing purposes.

6. **Network Connectivity**:  
   There is stable and secure API communication between frontend, backend, and databases across all environments, with proper network configurations in place.

7. **Azure Resource Availability**:  
   All necessary Azure resources (App Service, PostgreSQL, etc.) are available and provisioned in each environment, allowing the application to run as intended.

8. **Scaling Configurations**:  
   Auto-scaling configurations, especially in production, are assumed to be correctly configured to handle variable traffic loads.

9. **GitHub Feature-Based Version Control**:  
   The development is assumed to follow a GitHub-based **feature version control strategy** (e.g., GitHub Flow), where new features are developed in feature branches. Appropriate rulesets, such as pull request requirements and code reviews, are assumed to be in place to prevent direct changes to the main or production branches, minimizing the risk of damaging critical environments.

## Constraints
### 1. Resource Constraints

- **Time and Budget**: 
  - The project must be completed within a fixed timeline of **3 weeks** (1 week for development, 2 weeks for testing). 
  - The budget is limited, which restricts the addition of new tools or services that may incur extra costs, such as third-party APIs or premium cloud services.
  
- **Personnel**: 
  - A limited number of developers and testers are available for the project. 
  - Key personnel (e.g., DevOps and database administrators) are only available part-time for support during the UAT deployment.

### 2. Technological Constraints

- **Frontend Technologies**: 
  - The project uses **Vue.js, JavaScript, and HTML** for the frontend. This imposes constraints on the frameworks and libraries that can be used. No major frontend technology changes (e.g., switching to React) are allowed due to existing codebase dependencies.

- **Backend Technologies**: 
  - The backend must continue using **Flask** for web development and **PostgreSQL** for the database.
  - The system must adhere to Python 3.x compatibility and avoid using frameworks or libraries that conflict with Flask or SQLAlchemy.

- **Database**: 
  - The PostgreSQL database schema is fixed, and the only modification allowed is the addition of a **"country"** field to the accounts table.
  - No major migrations or database changes (such as switching to another database system) are permitted during this phase.

- **Infrastructure**: 
  - The application must be deployed on **Microsoft Azure**, using Azure App Services for hosting both the frontend and backend.
  - The project must use **GitHub Actions** for CI/CD, limiting the flexibility of integrating other CI/CD platforms.

- **Browser Compatibility**: 
  - The frontend must support modern browsers, including **Chrome, Firefox, Safari, and Edge**. Older browsers are not supported.

### 3. External Constraints

- **Regulatory Compliance**: 
  - The system must comply with **GDPR** and **PCI-DSS** for handling user data and financial transactions, ensuring data privacy and security are upheld.
  - The software must meet industry-specific regulations for banking, including secure handling of sensitive information such as customer accounts and transaction data.

- **Security Requirements**: 
  - All data transferred between the frontend, backend, and database must be encrypted using **SSL/TLS**.
  - The system must implement **role-based access control (RBAC)** to enforce user permissions and access restrictions.

### 4. Operational Constraints

- **Existing Organizational Processes**: 
  - All software development must follow the organization’s **GitHub flow** branching strategy, requiring code reviews and pull requests before merging into the main branch.
  - The deployment process must adhere to **company-approved CI/CD pipelines**, limiting manual deployment steps.

- **Data Access**: 
  - Only authorized personnel can access sensitive data in the UAT and production environments. Special care must be taken to anonymize sensitive data in the UAT environment.
  - Organizational policies restrict the use of certain third-party libraries or APIs that could expose sensitive information or violate data governance rules.

- **System Monitoring**: 
  - The use of **Azure Application Insights** for monitoring the application has been postponed for a future phase, limiting real-time monitoring during UAT and initial production phases.

### 5. Performance Constraints

- **Response Time**: 
  - The system must respond to user requests within **2 seconds** for 95% of interactions, including account creation, transactions, and data retrieval.

- **Scalability**: 
  - The system must be able to handle an increased number of users during UAT and production without compromising performance. **Azure App Services auto-scaling** must be used to handle traffic surges in production.
  
- **Throughput**: 
  - The system should be able to process **100 concurrent users** during UAT, simulating production-like traffic. During production, this limit should scale as needed.

- **Availability**: 
  - The system must achieve **99.9% uptime** during the UAT and production phases, with minimal downtime allowed for maintenance or updates.

- **Reliability**: 
  - The system must ensure **reliable data handling** in the backend, preventing transaction loss or data corruption, particularly when dealing with financial transactions.
# Software Requirements
## Functional requirements
FR-001: Display Home Page  
The system must display a home page when the user accesses the root URL.

FR-002: Navigate to Accounts Page  
The home page must have a button that allows users to navigate to the Accounts page.

FR-003: Add Bank Account  
The system must allow users to create a new bank account by providing account details including the country field.

FR-004: Edit Bank Account  
The system must allow users to edit details of an existing bank account.

FR-005: View Bank Account  
The system must allow users to view the details of their bank accounts.

FR-006: Delete Bank Account  
The system must allow users to delete an existing bank account.

FR-007: View Transaction History  
The system must allow users to view the transaction history of a specific bank account.

FR-008: Add New Transaction  
The system must allow users to add a new transaction to a bank account.

FR-009: Account Country Validation  
The system must validate that the account country field is filled with a valid ISO 3166-1 country code.

FR-010: User Authentication  
The system must authenticate users securely using a login system.

FR-011: Secure Data Transfer  
All sensitive data must be encrypted during transfer using SSL/TLS.

FR-012: User Role Management  
The system must allow administrators to assign and manage user roles (e.g., admin, user).

FR-013: Error Handling  
The system must provide descriptive error messages when invalid inputs are submitted.

FR-014: Monitor System Health  
The system must integrate with Azure Application Insights to monitor application health and user activity.

FR-015: Unit and Functional Tests  
The system must have unit and functional tests to validate API functionality before deployment.

FR-016: UAT Deployment  
The system must be deployed to a User Acceptance Testing (UAT) environment that replicates production for testing purposes.

FR-017: GitHub Workflow Integration  
The system must use GitHub workflows for automated CI/CD pipeline deployments to all environments.

FR-018: Account Search  
The system must allow users to search for specific bank accounts.

FR-019: Transaction Search  
The system must allow users to search for specific transactions by account or other filters.

FR-020: Generate Account Report  
The system must generate an account balance report.

FR-021: Download Transaction History  
The system must allow users to download the transaction history in CSV format.

FR-022: System Logout  
The system must allow users to securely log out and terminate their session.

FR-023: Audit Logs  
The system must maintain audit logs for critical user actions (e.g., account creation, deletion).

FR-024: Email Notifications  
The system must send email notifications for certain events (e.g., account creation, deletion).

FR-025: System Alerts for Abnormal Situations  
The system must send alerts to administrators when abnormal events (e.g., failed transactions, multiple failed logins) occur.

FR-026: Data Backup  
The system must support regular automated backups of the database for disaster recovery.

FR-027: Pagination for Large Data Sets  
The system must implement pagination for viewing large sets of bank accounts or transactions.

FR-028: Session Timeout  
The system must automatically log out users after a period of inactivity for security purposes.

FR-029: Application Scaling  
The system must support auto-scaling of resources in production to handle traffic fluctuations.

FR-030: Database Integrity  
The system must ensure that database transactions maintain integrity, preventing data corruption in the event of failures.
## Non-functional requirements

NFR-001: Performance  
The system must respond to user interactions within 2 seconds for 95% of requests.

NFR-002: Scalability  
The system must scale automatically to handle increases in traffic without degrading performance, especially in production.

NFR-003: Availability  
The system must have an uptime of 99.9%, with minimal downtime for maintenance or upgrades.

NFR-004: Reliability  
The system must reliably process transactions without failure or data loss under normal operating conditions.

NFR-005: Security  
The system must ensure all sensitive data (e.g., user credentials, account information) is encrypted in transit and at rest using industry-standard protocols (e.g., SSL/TLS, AES).

NFR-006: Data Integrity  
The system must maintain the integrity of the data, ensuring that database transactions are atomic and consistent (ACID compliance).

NFR-007: Backup and Recovery  
The system must support daily automated backups and enable recovery within 1 hour in the event of a failure or data loss.

NFR-008: Usability  
The system must have a user-friendly interface, with intuitive navigation and clear instructions to ensure ease of use by non-technical users.

NFR-009: Maintainability  
The system must be easy to maintain, with clear documentation and modular code to allow for easy debugging and feature updates.

NFR-010: Compliance  
The system must comply with banking and data protection regulations, such as GDPR and PCI-DSS.

NFR-011: Logging and Monitoring  
The system must have logging and monitoring mechanisms in place to track system performance, errors, and user actions, with integration into Azure Application Insights for real-time monitoring.

NFR-012: Accessibility  
The system must comply with accessibility standards, ensuring that it is usable by people with disabilities, adhering to WCAG 2.1 standards.

NFR-013: Localization  
The system must support multiple languages and regional formats (e.g., date, currency) for international users.

NFR-014: Session Timeout  
User sessions must automatically expire after 15 minutes of inactivity for security reasons.

NFR-015: Fault Tolerance  
The system must be able to recover from hardware or software failures without losing data or availability (e.g., automatic failover mechanisms).

NFR-016: Auditability  
The system must maintain detailed logs of user actions (e.g., account creation, deletion) for audit purposes, with the ability to generate audit reports.

NFR-017: Interoperability  
The system must integrate seamlessly with external systems (e.g., payment gateways, external APIs) using standard protocols like REST.

NFR-018: Disaster Recovery  
The system must have a disaster recovery plan to restore full functionality within 1 hour in case of catastrophic failure.

NFR-019: Capacity  
The system must be able to scale during peak usage time.

### Security
# Security Requirements

SR-001: User Authentication  
The system must enforce secure user authentication using a username and password, with complexity requirements (minimum 8 characters, uppercase, lowercase, number, and special character).

SR-002: Multi-Factor Authentication (MFA)  
The system must support multi-factor authentication (MFA) for all admin and high-privilege accounts to enhance security.

SR-003: Role-Based Access Control (RBAC)  
The system must implement role-based access control (RBAC) to ensure users can only access features and data permitted by their role (e.g., admin, regular user), leveraging Azure Active Directory (Azure AD) if applicable.

SR-004: Data Encryption in Transit  
All data transmitted between the frontend, backend, and database must be encrypted using SSL/TLS to protect sensitive information from interception.

SR-005: Data Encryption at Rest  
Sensitive data, such as user credentials and account information, must be encrypted at rest using strong encryption algorithms like AES-256.

SR-006: Secure Password Storage  
Passwords must be stored securely using a strong hashing algorithm (e.g., bcrypt or PBKDF2), ensuring raw passwords are never stored.

SR-007: Session Management  
User sessions must be securely managed, with session tokens stored securely (e.g., using HttpOnly cookies) and automatically invalidated after logout or a 15-minute inactivity timeout.

SR-008: Input Validation  
All user inputs must be validated to prevent injection attacks (e.g., SQL injection, XSS). Input validation must occur both client-side and server-side.

SR-009: Secure APIs  
All APIs must require authentication and authorization before access. API keys or tokens must be rotated periodically and secured using encryption.

SR-010: Auditing and Logging  
The system must log all critical user actions (e.g., login attempts, account creation, deletions) in a tamper-evident log system. Logs must be reviewed by authorized personnel and stored securely, with integration to Azure Monitor or Application Insights.

SR-011: Security Monitoring  
The system must integrate with Azure Application Insights or similar tools to monitor and detect security anomalies, such as failed login attempts or abnormal API requests.

SR-012: Protection Against Brute-Force Attacks  
The system must lock out users temporarily after a defined number of failed login attempts to prevent brute-force attacks.

SR-013: Data Access Control  
Access to sensitive data (e.g., personally identifiable information, bank account details) must be restricted to authorized personnel only. Access logs must be maintained for audit purposes.

SR-014: Security Patching  
All software components, including frameworks, libraries, and servers, must be regularly updated with the latest security patches to mitigate vulnerabilities.

SR-015: Cross-Site Request Forgery (CSRF) Protection  
The system must implement CSRF protection for all forms and requests that modify data, preventing unauthorized actions from malicious third-party websites.

SR-016: Content Security Policy (CSP)  
The system must enforce a strong content security policy (CSP) to restrict the types of content loaded on the web pages, reducing the risk of cross-site scripting (XSS).

SR-017: Secure File Uploads  
If the system supports file uploads, it must validate file type, size, and content to prevent malicious uploads. Uploaded files must be securely stored, ensuring they don’t expose the system to security threats.

SR-018: Security Incident Response  
A documented incident response plan must define actions to take in the event of a security breach, including alerting administrators, isolating affected components, and recovering the system.

SR-019: Least Privilege Principle  
All user accounts, services, and processes must follow the principle of least privilege, ensuring they only have the minimum permissions necessary to perform their functions, reducing potential security risks.

SR-020: GDPR and Data Protection Compliance  
The system must comply with applicable data protection regulations, including GDPR, ensuring that users' personal data is collected, processed, and stored securely and legally.

SR-021: Secure Backups  
Backups of all critical data must be encrypted and securely stored, with access limited to authorized personnel. Backups must be regularly tested to ensure data integrity and availability during disaster recovery.

SR-022: Third-Party Security Audits  
The system must undergo regular third-party security audits to identify and mitigate potential vulnerabilities, ensuring continuous security improvements.

### Availability and Reliability

NFR-003: **Availability**  
The system must have an uptime of 99.9%, with minimal downtime for maintenance or upgrades.

NFR-004: **Reliability**  
The system must reliably process transactions without failure or data loss under normal operating conditions.

- **High Availability Architecture**: Implement redundancy across all critical system components to eliminate single points of failure.
- **Load Balancing**: Utilize load balancers to distribute traffic evenly and prevent overload on any single server.
- **Monitoring and Alerts**: Set up real-time monitoring and alerting systems using Azure Monitor and Application Insights to detect and respond to issues promptly.
- **Fault Tolerance**: Design the system to handle and recover from hardware and software failures seamlessly.

### Recoverability

NFR-007: **Backup and Recovery**  
The system must support daily automated backups and enable recovery within 1 hour in the event of a failure or data loss.

- **Automated Backups**: Schedule regular automated backups of databases and critical data.
- **Recovery Procedures**: Document and test recovery procedures to ensure data can be restored quickly.
- **Redundant Data Storage**: Store backups in multiple geographic locations to protect against regional failures.
- **Recovery Time Objective (RTO)**: Aim for a maximum RTO of 1 hour to restore services after an outage.

### Business Continuity

NFR-018: **Disaster Recovery**  
The system must have a disaster recovery plan to restore full functionality within 1 hour in case of catastrophic failure.

- **Disaster Recovery Plan**: Develop and maintain a comprehensive disaster recovery plan outlining roles, responsibilities, and procedures.
- **Regular Testing**: Conduct periodic disaster recovery drills to validate the effectiveness of the plan.
- **Business Impact Analysis**: Assess critical functions and prioritize recovery efforts accordingly.
- **Communication Plan**: Establish protocols for internal and external communication during a disaster.

### Cost Management

NFR-CM1: **Cost Efficiency**  
Optimize Azure resources to stay within budget.

- **Resource Optimization**: Regularly review resource utilization and adjust allocations to prevent over-provisioning.
- **Scaling Policies**: Implement auto-scaling to adjust resources based on demand, reducing costs during low-usage periods.
- **Cost Monitoring**: Use Azure Cost Management tools to monitor and analyze spending patterns.
- **Budget Alerts**: Set up alerts to notify stakeholders when spending approaches predefined budget thresholds.

### System Maintenance and Support

NFR-SM1: **Maintainability**  
The system must be easy to maintain, with clear documentation and modular code to allow for easy debugging and feature updates.

- **Code Documentation**: Ensure all code is well-documented and follows coding standards.
- **Modular Design**: Use a modular architecture to simplify updates and maintenance.
- **Support Procedures**: Establish a support protocol for reporting issues and tracking resolutions.
- **Training and Knowledge Transfer**: Provide training sessions and maintain knowledge bases for development and support teams.
- **Version Control**: Use GitHub flow for version control to manage changes efficiently.

---

# Software Modelling

## Use Case and Sequence Model

### Use Cases

---

#### Use Case UC-001: Register User

**Description**: Allows a visitor to create a new user account in the system.

**Actors**: Visitor

**Preconditions**:

- Visitor is on the registration page.
- Visitor is not already registered.

**Postconditions**:

- A new user account is created and stored in the database.
- Visitor is optionally logged in after registration.

**Main Flow**:

| Step | User Action                                              | System Response                                     |
|------|----------------------------------------------------------|-----------------------------------------------------|
| 1    | Visitor navigates to the registration page.              | System displays the registration form.              |
| 2    | Visitor enters required information (username, password, email). |                                                     |
| 3    | Visitor submits the registration form.                   |                                                     |
| 4    |                                                          | System validates the input data.                    |
| 5    |                                                          | If data is valid, system creates a new user account.|
| 6    |                                                          | System confirms successful registration to the visitor. |

**Alternate Flows**:

- **AF-1: Invalid Input Data**

  - At step 4, if validation fails:
    - System highlights invalid fields and displays error messages.
    - Visitor corrects the information and resubmits the form.

---

#### Use Case UC-002: Login User

**Description**: Allows a registered user to log into the system.

**Actors**: Registered User

**Preconditions**:

- User has previously registered.
- User is on the login page.

**Postconditions**:

- User is authenticated and granted access to the system features.

**Main Flow**:

| Step | User Action                      | System Response                                  |
|------|----------------------------------|--------------------------------------------------|
| 1    | User navigates to the login page.| System displays the login form.                 |
| 2    | User enters username and password.|                                                  |
| 3    | User submits the login form.     |                                                  |
| 4    |                                  | System validates credentials against the database.|
| 5    |                                  | If valid, system logs the user in and redirects to the dashboard. |
| 6    |                                  | System displays the user dashboard.              |

**Alternate Flows**:

- **AF-1: Invalid Credentials**

  - At step 4, if credentials are invalid:
    - System displays an error message indicating incorrect username or password.
    - User is prompted to retry or reset the password.

---

#### Use Case UC-003: Create Bank Account

**Description**: Allows a logged-in user to create a new bank account.

**Actors**: Registered User

**Preconditions**:

- User is logged into the system.
- User is on the accounts overview page.

**Postconditions**:

- A new bank account is created and associated with the user.

**Main Flow**:

| Step | User Action                                       | System Response                                  |
|------|---------------------------------------------------|--------------------------------------------------|
| 1    | User clicks on "Create New Account" button.       | System displays the account creation form.       |
| 2    | User enters account details (name, balance, country). |                                                  |
| 3    | User submits the account creation form.           |                                                  |
| 4    |                                                   | System validates the input data.                 |
| 5    |                                                   | If valid, system creates a new bank account in the database. |
| 6    |                                                   | System confirms account creation to the user.    |

**Alternate Flows**:

- **AF-1: Invalid Input Data**

  - At step 4, if validation fails:
    - System highlights invalid fields and displays error messages.
    - User corrects the information and resubmits the form.

---

#### Use Case UC-004: Add Transaction

**Description**: Allows a user to add a new transaction to one of their bank accounts.

**Actors**: Registered User

**Preconditions**:

- User is logged into the system.
- User has at least one bank account.
- User is viewing the details of a specific bank account.

**Postconditions**:

- A new transaction is recorded and the account balance is updated.

**Main Flow**:

| Step | User Action                                            | System Response                                  |
|------|--------------------------------------------------------|--------------------------------------------------|
| 1    | User selects a bank account from their accounts list.  | System displays account details and transaction history. |
| 2    | User clicks on "Add Transaction" button.               | System displays the transaction creation form.   |
| 3    | User enters transaction details (amount, type, date, description). |                                                  |
| 4    | User submits the transaction form.                     |                                                  |
| 5    |                                                        | System validates the input data.                 |
| 6    |                                                        | If valid, system records the transaction and updates the account balance. |
| 7    |                                                        | System confirms transaction addition to the user.|

**Alternate Flows**:

- **AF-1: Invalid Input Data**

  - At step 5, if validation fails:
    - System highlights invalid fields and displays error messages.
    - User corrects the information and resubmits the form.

---

#### Use Case UC-005: View Account Details

**Description**: Allows a user to view the details and transaction history of a specific bank account.

**Actors**: Registered User

**Preconditions**:

- User is logged into the system.
- User has at least one bank account.

**Postconditions**:

- User views the account details and transaction history.

**Main Flow**:

| Step | User Action                                          | System Response                                  |
|------|------------------------------------------------------|--------------------------------------------------|
| 1    | User navigates to the accounts overview page.        | System displays a list of the user's bank accounts. |
| 2    | User selects a specific bank account.                | System displays the account details and transaction history. |

---

#### Use Case UC-006: Edit Bank Account

**Description**: Allows a user to edit the details of an existing bank account.

**Actors**: Registered User

**Preconditions**:

- User is logged into the system.
- User has at least one bank account.
- User is viewing the account details page.

**Postconditions**:

- The bank account details are updated in the database.

**Main Flow**:

| Step | User Action                                        | System Response                                  |
|------|----------------------------------------------------|--------------------------------------------------|
| 1    | User clicks on "Edit Account" button.              | System displays the account editing form populated with current details. |
| 2    | User modifies the account details as needed.       |                                                  |
| 3    | User submits the account editing form.             |                                                  |
| 4    |                                                    | System validates the input data.                 |
| 5    |                                                    | If valid, system updates the account details in the database. |
| 6    |                                                    | System confirms the update to the user.          |

**Alternate Flows**:

- **AF-1: Invalid Input Data**

  - At step 4, if validation fails:
    - System highlights invalid fields and displays error messages.
    - User corrects the information and resubmits the form.

---

#### Use Case UC-007: Delete Bank Account

**Description**: Allows a user to delete one of their bank accounts.

**Actors**: Registered User

**Preconditions**:

- User is logged into the system.
- User is viewing the account details page.

**Postconditions**:

- The bank account is removed from the database.
- All associated transactions are also deleted or archived, as per system design.

**Main Flow**:

| Step | User Action                                           | System Response                                  |
|------|-------------------------------------------------------|--------------------------------------------------|
| 1    | User clicks on "Delete Account" button.               | System prompts for confirmation.                 |
| 2    | User confirms the deletion action.                    |                                                  |
| 3    |                                                       | System deletes the bank account from the database. |
| 4    |                                                       | System confirms deletion to the user.            |

**Alternate Flows**:

- **AF-1: User Cancels Deletion**

  - At step 2, if user cancels:
    - System aborts the deletion process.
    - User is returned to the account details page.

---

#### Use Case UC-008: View Transaction History

**Description**: Allows a user to view the transaction history of a bank account.

**Actors**: Registered User

**Preconditions**:

- User is logged into the system.
- User has at least one bank account.

**Postconditions**:

- User views the list of transactions for the selected bank account.

**Main Flow**:

| Step | User Action                                           | System Response                                  |
|------|-------------------------------------------------------|--------------------------------------------------|
| 1    | User selects a bank account from their accounts list. | System displays account details.                 |
| 2    | User navigates to the "Transaction History" section.  | System displays the list of transactions associated with the account. |

---

### Sequence Models

---

#### Sequence Diagram UC-001: Register User

| Step | User (Visitor)                  | Frontend                   | Backend                      | Database                     |
|------|---------------------------------|----------------------------|------------------------------|------------------------------|
| 1    | Navigates to registration page. |                            |                              |                              |
| 2    |                                 | Displays registration form.|                              |                              |
| 3    | Enters registration details.    |                            |                              |                              |
| 4    | Submits registration form.      | Sends data to backend.     |                              |                              |
| 5    |                                 |                            | Validates input data.        |                              |
| 6    |                                 |                            | Creates user account.        | Stores user data.            |
| 7    |                                 |                            | Returns success response.    |                              |
| 8    | Receives success response.      | Displays confirmation.     |                              |                              |

---

#### Sequence Diagram UC-002: Login User

| Step | User (Registered User)          | Frontend                   | Backend                      | Database                     |
|------|---------------------------------|----------------------------|------------------------------|------------------------------|
| 1    | Navigates to login page.        |                            |                              |                              |
| 2    |                                 | Displays login form.       |                              |                              |
| 3    | Enters username and password.   |                            |                              |                              |
| 4    | Submits login form.             | Sends credentials to backend. |                            |                              |
| 5    |                                 |                            | Validates credentials.       | Queries user data.           |
| 6    |                                 |                            | Returns authentication token or error. |                   |
| 7    | Receives response.              | Redirects to dashboard or displays error message. |     |                              |

---

#### Sequence Diagram UC-003: Create Bank Account

| Step | User (Registered User)          | Frontend                   | Backend                      | Database                     |
|------|---------------------------------|----------------------------|------------------------------|------------------------------|
| 1    | Clicks "Create New Account".    |                            |                              |                              |
| 2    |                                 | Displays account creation form. |                          |                              |
| 3    | Enters account details.         |                            |                              |                              |
| 4    | Submits form.                   | Sends data to backend.     |                              |                              |
| 5    |                                 |                            | Validates input data.        |                              |
| 6    |                                 |                            | Creates bank account.        | Stores account data.         |
| 7    |                                 |                            | Returns success response.    |                              |
| 8    | Receives success response.      | Displays confirmation.     |                              |                              |

---

#### Sequence Diagram UC-004: Add Transaction

| Step | User (Registered User)          | Frontend                   | Backend                      | Database                     |
|------|---------------------------------|----------------------------|------------------------------|------------------------------|
| 1    | Selects a bank account.         |                            |                              |                              |
| 2    |                                 | Displays account details and transactions. |             |                              |
| 3    | Clicks "Add Transaction".       |                            |                              |                              |
| 4    |                                 | Displays transaction form. |                              |                              |
| 5    | Enters transaction details.     |                            |                              |                              |
| 6    | Submits form.                   | Sends data to backend.     |                              |                              |
| 7    |                                 |                            | Validates input data.        |                              |
| 8    |                                 |                            | Records transaction.         | Updates transaction data.    |
| 9    |                                 |                            | Updates account balance.     | Updates account data.        |
|10    |                                 |                            | Returns success response.    |                              |
|11    | Receives success response.      | Displays confirmation and updated balance. |            |                              |

---

#### Sequence Diagram UC-006: Edit Bank Account

| Step | User (Registered User)          | Frontend                   | Backend                      | Database                     |
|------|---------------------------------|----------------------------|------------------------------|------------------------------|
| 1    | Clicks "Edit Account".          |                            |                              |                              |
| 2    |                                 | Displays account editing form with current details. |       |                              |
| 3    | Modifies account details.       |                            |                              |                              |
| 4    | Submits form.                   | Sends updated data to backend. |                        |                              |
| 5    |                                 |                            | Validates input data.        |                              |
| 6    |                                 |                            | Updates account details.     | Updates account data.        |
| 7    |                                 |                            | Returns success response.    |                              |
| 8    | Receives success response.      | Displays updated account details. |                    |                              |

---

#### Sequence Diagram UC-007: Delete Bank Account

| Step | User (Registered User)          | Frontend                   | Backend                      | Database                     |
|------|---------------------------------|----------------------------|------------------------------|------------------------------|
| 1    | Clicks "Delete Account".        |                            |                              |                              |
| 2    |                                 | Prompts for confirmation.  |                              |                              |
| 3    | Confirms deletion.              | Sends delete request to backend. |                        |                              |
| 4    |                                 |                            | Deletes account and associated data. | Removes data.     |
| 5    |                                 |                            | Returns success response.    |                              |
| 6    | Receives success response.      | Updates accounts list, account removed. |                |                              |

---

#### Sequence Diagram UC-008: View Transaction History

| Step | User (Registered User)          | Frontend                   | Backend                      | Database                     |
|------|---------------------------------|----------------------------|------------------------------|------------------------------|
| 1    | Selects a bank account.         |                            |                              |                              |
| 2    |                                 | Requests transaction history from backend. |             |                              |
| 3    |                                 |                            | Retrieves transactions.      | Queries transaction data.    |
| 4    |                                 |                            | Returns transaction data.    |                              |
| 5    | Receives transaction data.      | Displays transaction history. |                           |                              |

---

*Note*: This representation uses tables to outline the steps in sequence diagrams, illustrating the interactions between the user and system components.

---

You can use this unrendered markdown to include in your documentation.


## Entity relationship diagram
#### 1. Account

**Attributes**:

| Attribute       | Type          | Description                                                                     |
|-----------------|---------------|---------------------------------------------------------------------------------|
| AccountID (PK)  | Integer       | A unique identifier for each account.                                           |
| UserID (FK)     | Integer       | A foreign key linking to the User who owns the account.                         |
| Name            | Varchar(255)  | The name associated with the bank account.                                      |
| Balance         | Decimal       | The monetary balance of the account.                                            |
| Country         | Varchar(2)    | The country code associated with the account, stored as a valid ISO 3166-1 code.|

#### 2. User (Optional, if user accounts are implemented)

**Attributes**:

| Attribute        | Type          | Description                                              |
|------------------|---------------|----------------------------------------------------------|
| UserID (PK)      | Integer       | A unique identifier for each user.                       |
| Username         | Varchar(50)   | The user's login name.                                   |
| PasswordHash     | Varchar(255)  | A secure hash of the user's password.                    |
| Email            | Varchar(255)  | The user's email address.                                |

**Relationships**:

- **User** (1) --- (*) **Account**

  - **Type**: One-to-Many
  - **Description**: A single user can have multiple bank accounts. Each account is associated with one user.
## Data flow diagram
![Screenshot 2024-10-14 at 23 16 32](https://github.com/user-attachments/assets/33377fb1-b621-4762-8a5c-6bfb8ed567c7)

# Design
## Infrastructure Architecture design
<img width="633" alt="Screenshot 2024-10-14 at 17 38 29" src="https://github.com/user-attachments/assets/64f3ff6d-9f16-4d55-9e63-811a4ab57eac">

## GUI mockups
<img width="914" alt="Screenshot 2024-10-15 at 15 20 05" src="https://github.com/user-attachments/assets/64ce0a45-366d-45ee-87fd-806126abcf29">

<img width="1293" alt="Screenshot 2024-10-15 at 15 34 33" src="https://github.com/user-attachments/assets/4cad5215-6802-42ed-a323-eb5dd18eca5a">



## Environment Design

The system will be developed, tested, and deployed across three environments: **Local Development**, **Cloud Development (Azure)**, and **UAT (User Acceptance Testing)**. Each environment serves a different purpose in the development lifecycle, ensuring that the software is robust and production-ready.

### 1. Local Development Environment

The **Local Development Environment** is used by developers to build and test the application on their machines before deploying to cloud environments.

#### Components:
- **Frontend**:
  - **Framework**: Vue.js
  - **Development Server**: Local machine running Node.js with `npm` or `yarn` for building and serving the Vue.js frontend.
  
- **Backend**:
  - **Framework**: Flask (Python)
  - **Development Server**: Flask's built-in development server or `gunicorn` for local testing.
  
- **Database**:
  - **Type**: SQLite (local development)
  - **Storage**: A lightweight SQLite database stored on the local machine, used for development and testing without requiring a remote database.
  
- **Configuration**:
  - **Environment Variables**: Use local `.env` files for managing environment-specific settings (such as API keys, secret tokens, etc.).
  - **Cross-Origin Resource Sharing (CORS)**: Configured to allow communication between the frontend (Vue.js) and backend (Flask) on different local ports during development.

#### Workflow:
- **Frontend**:
  - Start the Vue.js development server using `npm run serve`.
  
- **Backend**:
  - Start the Flask backend server using `flask run` or `gunicorn` for testing.
  
- **Database**:
  - SQLite database created locally with necessary tables and sample data for testing.

#### Summary:
- **Frontend URL**: `http://localhost:8080`
- **Backend URL**: `http://localhost:5000`
- **Database**: SQLite (stored locally)
- **Tools**: Vue.js, Flask, SQLite, Node.js, Python, SQLite Browser (optional)

---

### 2. Cloud Development Environment (Azure)

The **Cloud Development Environment** mirrors the production environment, allowing for early integration testing in the cloud using **Microsoft Azure** services.

#### Components:
- **Frontend**:
  - **Hosting**: Azure App Service for hosting the Vue.js frontend.
  - **Build & Deployment**: Automated using **GitHub Actions**. Vue.js is built and served as static files using Azure's App Service or a CDN.
  
- **Backend**:
  - **Hosting**: Azure App Service for hosting the Flask backend.
  - **API Gateway**: The backend will expose REST APIs to interact with the frontend.
  - **Deployment**: Automated using **GitHub Actions** to deploy the Flask application to the Azure App Service.

- **Database**:
  - **Type**: PostgreSQL
  - **Storage**: A managed PostgreSQL instance on Azure Database for PostgreSQL, used for persistent data storage.
  - **Schema**: PostgreSQL database will mirror the schema used in production, including the new "country" field in the accounts table.

#### Workflow:
- **CI/CD Pipeline**:
  - Use **GitHub Actions** to automatically build and deploy the Vue.js frontend and Flask backend upon commits to the `development` branch.
  - After successful deployment, Azure will host the frontend and backend, allowing cloud testing of integrated features.

- **Database Migration**:
  - Use **Flask-Migrate** (based on Alembic) to handle any database schema changes (e.g., adding the "country" field).

#### Summary:
- **Frontend URL**: `https://dev-myapp.azurewebsites.net`
- **Backend URL**: `https://dev-api-myapp.azurewebsites.net`
- **Database**: Azure Database for PostgreSQL
- **Tools**: Vue.js, Flask, PostgreSQL, GitHub Actions, Azure App Service

---

### 3. UAT (User Acceptance Testing) Environment

The **UAT Environment** is a pre-production environment that mirrors the **Production Environment** as closely as possible. It is used for final testing by business analysts and stakeholders before the software is deployed to production.

#### Components:
- **Frontend**:
  - **Hosting**: Azure App Service for hosting the Vue.js frontend.
  - **Build & Deployment**: Automated using **GitHub Actions**. Vue.js frontend is deployed as static files to Azure's UAT App Service.
  
- **Backend**:
  - **Hosting**: Azure App Service for hosting the Flask backend in the UAT environment.
  - **API Gateway**: Exposes the backend API for testing interactions between the frontend and backend.
  - **Deployment**: GitHub Actions deploys the Flask backend to the UAT App Service.

- **Database**:
  - **Type**: PostgreSQL
  - **Storage**: A managed PostgreSQL instance on Azure, containing realistic or anonymized data for testing.
  - **Schema**: The UAT database schema will be identical to production, including the new "country" field for accounts.
  
- **Monitoring**:
  - **Performance Monitoring**: Azure Application Insights (for the future phase).
  - **Error Logs**: Centralized logging of errors and performance data to identify and resolve issues during testing.

#### Workflow:
- **CI/CD Pipeline**:
  - Use **GitHub Actions** to automate deployments to the UAT environment based on commits to the `uat` branch.
  - Business analysts and testers use the UAT environment to simulate real-world scenarios, ensuring the software meets functional and non-functional requirements.

- **Testing**:
  - Perform **end-to-end tests** that include user registration, bank account creation, transaction history viewing, and validation of the "country" field.

#### Summary:
- **Frontend URL**: `https://uat-myapp.azurewebsites.net`
- **Backend URL**: `https://uat-api-myapp.azurewebsites.net`
- **Database**: Azure Database for PostgreSQL (UAT)
- **Tools**: Vue.js, Flask, PostgreSQL, GitHub Actions, Azure App Service, Azure Application Insights (future)

---

### Key Differences Between Environments

| **Component**          | **Local Development**                         | **Cloud Development (Azure)**              | **UAT Environment**                           |
|------------------------|-----------------------------------------------|--------------------------------------------|-----------------------------------------------|
| **Frontend**            | Vue.js on local machine                      | Vue.js on Azure App Service (Dev)          | Vue.js on Azure App Service (UAT)             |
| **Backend**             | Flask on local machine                       | Flask on Azure App Service (Dev)           | Flask on Azure App Service (UAT

## Release strategy
The release strategy ensures a smooth transition from development to production by following a structured approach across environments, including local development, cloud-based integration testing, and User Acceptance Testing (UAT) before final production deployment. The release strategy aims to minimize risks, ensure code quality, and validate functionality in production-like settings.

### 1. GitHub Flow Branching Strategy

The project adheres to the **GitHub Flow** branching model, which defines how code is developed, tested, and deployed across environments:

- **Main Branch (`main`)**: 
  - Contains the production-ready code. Only thoroughly tested and approved changes are merged into the main branch. 
  - No direct commits are allowed to this branch to maintain stability.
  
- **Development Branch (`development`)**: 
  - The default branch for active development. Features and fixes are merged here for testing in the **Cloud Development Environment (Azure)**.
  
- **UAT Branch (`uat`)**: 
  - Used to stage changes before final approval for production. After all features are tested in the UAT environment, the branch is merged into `main` for production deployment.

- **Feature Branches (`feature/<feature-name>`)**:
  - Created for each new feature, bug fix, or enhancement. Developers work on features in isolation and create pull requests to merge them into the `development` branch.
  
### 2. CI/CD Pipeline

The Continuous Integration/Continuous Deployment (CI/CD) pipeline automates the building, testing, and deployment of code across different environments. This pipeline ensures consistent, error-free deployments and faster release cycles.

#### Steps:

1. **Code Commit and Pull Requests**:
   - Developers push changes to their feature branches.
   - A **pull request** is created to merge the feature branch into `development` (for development environment) or `uat` (for UAT environment).
   - The pull request undergoes code review and testing before merging.

2. **Automated Testing**:
   - **Unit Tests**: Upon every commit, GitHub Actions runs the suite of **unit tests** for the Flask backend and Vue.js frontend to ensure the integrity of code changes.
   - **Functional Tests**: Automated **end-to-end tests** are run to ensure that core features like account creation, transactions, and user authentication are working as expected.

3. **Deployment Triggers**:
   - After successful testing and code review, the pull request is merged:
     - **Merging to `development`** triggers a deployment to the **Cloud Development Environment (Azure)**.
     - **Merging to `uat`** triggers deployment to the **UAT Environment**.
     - **Merging to `main`** triggers the final deployment to the **Production Environment**.

#### Deployment Pipeline:

- **GitHub Actions** handles the CI/CD process. The following jobs are defined in the pipeline:
  - **Build Frontend**: Builds the Vue.js frontend using `npm run build`.
  - **Deploy Frontend**: Deploys the built Vue.js files to Azure App Service.
  - **Build Backend**: Prepares the Flask backend and runs database migrations (if needed).
  - **Deploy Backend**: Deploys the Flask backend to Azure App Service.
  - **Run Tests**: Executes unit and functional tests before each deployment.
  
### 3. Release Phases

#### Phase 1: Local Development

- **Objective**: Developers build and test individual features locally.
- **Testing**: Unit tests and basic functional tests are run locally.
- **Deployment**: None—code is tested only on the local development environment (SQLite, Vue.js, Flask).

#### Phase 2: Cloud Development Environment (Azure)

- **Objective**: Test the integration of features and validate the code in the cloud.
- **Trigger**: When code is merged into the `development` branch, the CI/CD pipeline automatically deploys to the Azure **Cloud Development Environment**.
- **Testing**: Integration and functional tests, API testing between the Vue.js frontend and Flask backend, and PostgreSQL interactions.
- **Stability**: This environment allows the development team to verify that their code works in a cloud-based environment.

#### Phase 3: UAT (User Acceptance Testing) Environment

- **Objective**: Business analysts and stakeholders validate the software in a production-like environment.
- **Trigger**: Code is merged into the `uat` branch, triggering deployment to the **UAT Environment**.
- **Testing**: End-to-end testing with realistic (or anonymized) data, performed by QA teams and business analysts.
- **User Testing**: Key stakeholders test the system to ensure all functionalities meet the acceptance criteria.
- **Feedback Loop**: Any issues or feedback from the UAT testing phase are fixed by developers in feature branches, and the cycle repeats until the system is ready for production.
- **Pre-Release Sign-Off**: Once all features are validated and approved, the release is signed off for production.

#### Phase 4: Production Deployment

- **Objective**: Deploy the fully tested, production-ready application to the live environment.
- **Trigger**: After UAT sign-off, the `uat` branch is merged into the `main` branch, triggering the final deployment to **Production Environment** via GitHub Actions.
- **Production Rollout**: 
  - Both the **Vue.js frontend** and the **Flask backend** are deployed to Azure App Services.
  - The **PostgreSQL database** schema is updated (if necessary), and data is migrated.
- **Monitoring**: Application health is monitored using Azure services, with logs and metrics available via **Azure Application Insights** (in the future phase).

### 4. Rollback Strategy

- **Automatic Rollback**: If the CI/CD pipeline detects a critical failure during deployment (e.g., failing tests or unsuccessful deployment), the deployment process automatically rolls back to the previous stable release.
- **Manual Rollback**: In case of a post-deployment issue, developers can trigger a rollback by redeploying the last known stable version from the `main` branch.

# Software Quality Assurance (SQA)
## Test plan
The test plan for this project outlines the different types of tests that will be performed across all environments—**Local Development**, **Cloud Development (Azure)**, and **UAT**. The goal of the test plan is to ensure that the software functions correctly, meets all business and technical requirements, and is free from critical defects before it is released into production.

### 1. Types of Testing

#### a. Unit Testing

**Objective**: Ensure that individual components (functions, methods, classes) of the application work as intended.

- **Scope**: 
  - Test all **backend API endpoints** (Flask).
  - Test **Vue.js components** for functionality, rendering, and behavior.
  
- **Tools**: 
  - **Backend**: PyTest for Python (Flask).
  - **Frontend**: Vue Test Utils for Vue.js components.

- **Execution**:
  - Unit tests are run locally during development.
  - All unit tests must pass before any code is merged into the `development` or `uat` branches.

- **Test Cases**:
  - **API**: Test CRUD operations (Create, Read, Update, Delete) for the bank accounts and transactions.
  - **Validation**: Ensure the **"country"** field is validated as per ISO 3166-1 country codes.
  - **Component Tests**: Test Vue components (e.g., form inputs, buttons) to ensure they render correctly and handle user interactions.

---

#### b. Integration Testing

**Objective**: Verify that different components of the system (frontend, backend, and database) work together as expected.

- **Scope**:
  - Test communication between the **Vue.js frontend** and **Flask backend** via REST APIs.
  - Test database interactions with the **PostgreSQL database**.
  
- **Tools**: 
  - Postman or Insomnia for API testing.
  - PyTest with integration testing setup for database and API integration.

- **Execution**:
  - Integration tests are run after unit tests, as part of the CI/CD pipeline when code is deployed to the **Cloud Development Environment (Azure)**.

- **Test Cases**:
  - **API Integration**: Ensure that data is correctly sent from the frontend to the backend, validated, stored in PostgreSQL, and returned to the frontend.
  - **Account Creation**: Test that account creation, including the new "country" field, works end-to-end.
  - **Transaction Handling**: Test that transactions (add, view, and delete) are processed correctly, and the account balance is updated.

---

#### c. Functional Testing

**Objective**: Validate that the software meets the specified functional requirements and works as intended from the end-user perspective.

- **Scope**:
  - Test all **user-facing functionalities** such as registering users, logging in, creating accounts, viewing transaction history, etc.
  
- **Tools**: 
  - Cypress or Selenium for frontend automation testing.
  - Postman for backend API testing.
  
- **Execution**:
  - Functional tests are primarily run in the **UAT Environment** to ensure that all business functionalities are properly tested by business analysts and QA teams.

- **Test Cases**:
  - **Home Page**: Ensure the homepage displays correctly at the root URL (`/`) and provides navigation to the accounts page.
  - **User Registration**: Ensure new users can register and log in securely.
  - **Create Bank Account**: Verify that users can create new bank accounts, including the new "country" field.
  - **View Transactions**: Ensure users can view their transaction history.
  - **Security**: Test user authentication and role-based access control (RBAC).

---

#### d. End-to-End Testing (E2E)

**Objective**: Test the complete flow of the application, from user interaction with the frontend to data being processed in the backend and stored in the database.

- **Scope**:
  - Cover all key business processes such as account creation, transactions, and user management.
  
- **Tools**:
  - Cypress or Selenium for automated end-to-end testing across the Vue.js frontend and Flask backend.

- **Execution**:
  - E2E tests are executed in the **UAT Environment** to simulate real-world use cases and workflows.
  - Business analysts and QA teams will run manual and automated E2E tests to ensure the system behaves as expected.

- **Test Cases**:
  - **User Journey**: Register a new user, log in, create a bank account, add transactions, and view transaction history.
  - **Data Consistency**: Ensure data entered by users is correctly stored and retrieved across all layers (frontend, backend, database).
  - **Edge Cases**: Test invalid inputs (e.g., incorrect country code) and error handling (e.g., failed transactions).

---

#### e. Performance Testing

**Objective**: Ensure that the application meets performance requirements, such as response times and the ability to handle concurrent users.

- **Scope**:
  - Test the application’s performance under normal and peak load conditions.
  
- **Tools**:
  - Apache JMeter or k6 for load testing.
  - Azure Monitor for observing the performance of deployed apps.

- **Execution**:
  - Performance tests will be run in the **UAT Environment** to simulate real-world usage scenarios.
  - Performance monitoring will be conducted in the **Production Environment** post-deployment using **Azure Application Insights** (in future phases).

- **Test Cases**:
  - **Response Time**: Test that the application responds within 2 seconds for 95% of user requests.
  - **Concurrency**: Test that the system can handle 100 concurrent users during UAT without degradation in performance.
  - **Stress Testing**: Push the system beyond normal operating conditions to identify bottlenecks.

---

#### f. Security Testing

**Objective**: Ensure that the application is secure and complies with regulatory standards such as GDPR and PCI-DSS.

- **Scope**:
  - Test the system for common security vulnerabilities, including data encryption, access control, and injection attacks.
  
- **Tools**:
  - OWASP ZAP or Burp Suite for penetration testing.
  - Manual code reviews for security vulnerabilities.

- **Execution**:
  - Security tests are conducted in both **Cloud Development Environment** and **UAT Environment** to ensure secure handling of data across all environments.

- **Test Cases**:
  - **Authentication and Authorization**: Test that user login and role-based access control (RBAC) are functioning correctly.
  - **Data Encryption**: Verify that all sensitive data is encrypted in transit (using SSL/TLS) and at rest.
  - **Vulnerability Scanning**: Scan for SQL injection, cross-site scripting (XSS), and cross-site request forgery (CSRF) vulnerabilities.

---

### 2. Test Environment

- **Local Development**: Unit testing will be conducted locally by developers using the SQLite database.
- **Cloud Development Environment (Azure)**: Integration and functional tests will be executed in the cloud using PostgreSQL and Azure App Services.
- **UAT Environment**: End-to-end, performance, and security tests will be performed in a production-like environment using anonymized or realistic data.

---

### 3. Test Coverage and Success Criteria

- **Test Coverage**: The goal is to achieve at least **80% test coverage** across the codebase, including unit, integration, and functional tests.
- **Success Criteria**:
  - All critical functionality must pass end-to-end tests.
  - The application must meet performance benchmarks (e.g., response times and concurrency).
  - No critical or high-priority security vulnerabilities should be present before production release.
  - UAT sign-off by business analysts and stakeholders is required before the final production deployment.

---

### 4. Defect Tracking

- **Tracking Tool**: GitHub Issues will be used for defect tracking and prioritization.
- **Defect Lifecycle**: Defects identified during testing are logged in GitHub Issues, prioritized, and assigned to developers for resolution.
- **Prioritization**:
  - **Critical**: Must be resolved before release to production.
  - **High**: Must be resolved during the current sprint or testing cycle.
  - **Medium**: Can be scheduled for a future sprint if not critical for release.
  - **Low**: Tracked but not essential for the current release.


