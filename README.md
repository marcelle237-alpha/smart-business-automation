# Smart Business Automation System

An automation project built with **n8n, PostgreSQL, Python and Streamlit** to demonstrate how customer registration, database management and email notifications can be automated.

## Project Screenshots

- [Workflow Overview](screenshots/01-workflow-overview.jpeg)
- [Customer Registration Form](screenshots/02-registration-form.jpeg)
- [PostgreSQL Database](screenshots/03-database.jpeg)
- [Analytics Dashboard](screenshots/04-dashboard.jpeg)

## Project Overview

This project demonstrates how business processes can be connected through workflow automation.

When a customer submits a registration form, the workflow validates the submitted information, stores the data in PostgreSQL and triggers email notifications.

The project also includes a Python-based dashboard for monitoring customer registrations and service statistics.

**Project status:** Educational prototype / Portfolio project

## Architecture

Customer Registration Form  
↓  
n8n Workflow Automation  
↓  
Input Validation  
↓  
PostgreSQL Database  
↓  
Employee Notification Routing  
↓  
Email Notifications  
↓  
Streamlit Analytics Dashboard

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| PostgreSQL | Relational database |
| Python | Dashboard application |
| Streamlit | Data visualization |
| SMTP / Gmail | Email notifications |
| SQL | Database management |

## Workflow Description

1. **Customer Registration:** A user submits information through an n8n form.
2. **Input Validation:** An IF node checks whether the required contact information is present.
3. **Data Transformation:** An Edit Fields node structures the submitted information.
4. **Database Integration:** PostgreSQL stores the customer registration.
5. **Employee Routing:** The workflow prepares notification recipients.
6. **Notification Creation:** Individual email messages are generated.
7. **Email Delivery:** SMTP sends the notification.
8. **Business Analytics:** A Streamlit dashboard displays registration statistics.

## Screenshots

Add screenshots to the `screenshots/` directory.

Suggested images:

- `workflow-overview.jpeg` – Complete n8n workflow
- `registration-form.jpeg` – Customer registration form
- `database.jpeg` – PostgreSQL customer table
- `dashboard.jpeg` – Streamlit analytics dashboard

## Potential Enterprise Applications

This automation concept can be adapted to several business environments:

### 1. Customer Relationship Management
Automate customer registration and transfer submitted information into a centralized database.

### 2. Internal Service Requests
Route incoming requests to the appropriate department and notify responsible employees.

### 3. Employee Onboarding
Automate internal notifications when a new employee registration or onboarding request is submitted.

### 4. IT Service Management
Connect request forms, databases and notification systems to improve internal IT processes.

### 5. Business Reporting
Use dashboards to monitor registrations, service categories and operational activity.

## Security Considerations

This is a demonstration project and is not production-ready.

Before enterprise deployment, additional controls would be required:

- Secure credential management
- Role-based access control
- Input validation and error handling
- Database backups and recovery procedures
- Audit logging and monitoring
- Data retention and privacy policies
- Secure handling of personal information
- Reliable notification retries

No real customer or employee data should be used in the demonstration.

## Future Improvements

- Deploy n8n on a dedicated server
- Add centralized logging and monitoring
- Implement notification retry mechanisms
- Add role-based access control
- Expand analytics and reporting
- Integrate additional business systems

## Disclaimer

This is an independent educational portfolio project using fictional test data. It is not affiliated with any real company and is not intended for direct production use.
