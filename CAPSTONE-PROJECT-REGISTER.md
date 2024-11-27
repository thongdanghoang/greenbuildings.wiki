
Class: SE Duration time: From 01/2025 to 04/2025

(*) Profession: <Software Engineer> Specialty: <ES>□ <IS> □ <JS> □

(*) Kinds of person make registers: Lecturer □ Students □

# **Register information for supervisor**

|  | Full name | Phone | E-Mail | Title |
| --- | --- | --- | --- | --- |
| Supervisor 1 | Lâm Hữu Khánh Phương | 0915353001 | [phuonglhk@fpt.edu.vn](mailto:phuonglhk@fpt.edu.vn) | Mr |

# **Register information for students**

| Full name | Student code | Phone | E-mail | Role in Group |
| --- | --- | --- | --- | --- |
| Nguyễn Thục Ngân | QE170236 | 0333635407 | [nganntqe170236@fpt.edu.vn](mailto:nganntqe170236@fpt.edu.vn) | Leader |
| Đặng Hoàng Thống | SE160015 | 0342288215 | thongdhse160015@fpt.edu.vn | Member |
| Trần Gia Bảo | SE173549 | 0937230097 | baotgse173549@fpt.edu.vn | Member |
| Huỳnh Lê Phúc Vinh | SE170460 | 0326718166 | vinhhlpse170460@fpt.edu.vn | Member |

# **Register content of Capstone Project**

## **3.1 Capstone Project name**

- English: GreenBuilding - Green Building Waste Measurement and Management System
- Vietnamese: GreenBuilding - Hệ thống đo lường và quản lý chất thải tòa nhà xanh
- Abbreviation: GreenBuilding
- Problem Statement: Enterprises in Vietnam face increasing pressure to comply with global and local regulations regarding greenhouse gas (GHG) emissions. Conducting accurate and standardized GHG inventories is critical for achieving sustainability goals and obtaining certifications such as ISO 14064 and GHG Protocol. However, the current manual or semi-digital processes for GHG inventory management are often inefficient, error-prone, and lack transparency. Moreover, the complexity of managing emissions data across multiple buildings within an organization further exacerbates these challenges. As a result, businesses struggle with:
  * Accurately identifying and quantifying emissions sources.
  * Meeting international reporting standards and certification requirements.
  * Setting and tracking emission reduction targets.
  * Managing operational data effectively across multiple buildings.

  Without a reliable, streamlined, and standardized solution, businesses risk non-compliance, higher operational costs, and reputational damage.

## **3.2 Context:**

Greenhouse gas inventories are a critical step for businesses to monitor, manage, and reduce their environmental impact. International standards such as ISO 14064 and GHG Protocol set the framework for enterprises to design, develop, manage, and report their emissions. The process involves assessing emissions from various sources, including fuel, electricity, and other operational activities. Additionally, businesses must establish organizational boundaries, calculate emissions, and define reduction targets.

In Vietnam, the urgency to adopt sustainable practices has grown as enterprises seek to align with global trends and comply with environmental regulations. However, many businesses lack access to digital tools that facilitate seamless GHG inventory management. The absence of such tools creates inefficiencies, complicates compliance, and increases the burden of data management and reporting.

## **3.3 Our solution:**

GreenBuilding is a comprehensive, digital greenhouse gas inventory management solution tailored to the needs of enterprises in Vietnam. Our software empowers businesses to digitize their GHG inventory process, ensuring transparency, accuracy, and alignment with international standards.

**Key Features of GreenBuilding include:**
- Digital Data Collection
- Emissions Calculation
- Emission Reporting
- Emission Reduction Planning
- User-Friendly Interface

Benefits:
* **Efficiency**: Reduces time and effort in managing GHG inventories.
* **Accuracy**: Ensures compliance with international standards and reduces errors.
* **Transparency**: Provides clear documentation and traceability for all emissions data.
* **Scalability**: Supports businesses with one or multiple buildings, accommodating their growth.

GreenBuilding focuses exclusively on helping enterprises calculate and export GHG inventory results in compliance with global frameworks. Our solution is designed to produce actionable insights and ready-to-submit reports, leaving certification and validation to authorized third-party organizations.

GreenBuilding bridges the gap between sustainability goals and practical implementation, enabling Vietnamese businesses to meet their environmental commitments while streamlining operations.

## **3.4 Actors:**

Consist of these roles:

1. **Enterprise (Building Owners)**: Key users of the software who manage greenhouse gas inventories for their buildings. Create building layouts, define floors, and add equipment information. They input detailed data for emission sources (e.g., electricity, fuel, etc.), review calculated emissions, and generate reports for compliance.
2. **Administrator**: Oversee the system, manage user accounts and permissions, configure settings, and ensure the platform operates smoothly and securely.
3. **Auditor**: Access and review submitted data and reports for accuracy and compliance, provide feedback, and verify calculations to support certification processes.

**Web Application**

The web application offers in-depth analytics, reporting, and configuration capabilities, catering to roles requiring detailed management and decision-making.

1. **Enterprise**:
-   Add and manage multiple buildings.
-   Define organizational boundaries (scope 1, scope 2, and scope 3 emissions).
-   Input detailed data for emission sources (e.g., electricity, fuel, etc.).
-   Create building layouts, define floors, and add equipment information.
-   Monitor emissions for specific buildings.
2. **Administrator**:
-   Manage user accounts.
-   Configure system settings and permissions.
-   View overall system performance and usage analytics.
-   Generate system logs for auditing purposes.
3. **Auditor**:
-   Access read-only data for selected buildings.
-   Verify the accuracy of emission calculations and reports.
-   Provide feedback on compliance reports.

**Mobile Application**

The mobile app focuses on real-time updates, simplified interactions, and quick actions, ideal for users who need to operate on the go.

1. **Enterprise**:
-   View building-specific emission data.
-   Submit operational data for predefined emission sources (e.g., fuel, electricity).
-   Track the progress of emission reduction targets for individual buildings.
-   Receive notifications for data submission deadlines or anomalies.
2. **Auditor**:
-   View reports summarizing emission calculations for specific buildings.
-   Verify submitted data on-site using the mobile interface.
-   Add comments or flag issues for follow-up.

## **3.5. Non-functional requirements:**

**1. Performance and Scalability**
- Service calls should have a ***response time of less than 0.5 seconds*** under normal load.
- The application should load the main page or dashboard in ***less than 2 seconds*** for infrequent users.
- The solution must be modular and scalable, allowing ***horizontal scaling*** to accommodate future growth in user base or system load.

**2. Usability**

- Designed for ***occasional users*** with an intuitive and user-friendly interface, ensuring minimal learning curve and ease of navigation.
- Provides tooltips, guidance messages, and visual cues to help new users understand functionalities without extensive training.
- Maintains consistency across web and mobile applications to avoid user confusion.

**3. Compliance and Security**
- All sensitive data ***must be encrypted*** in transit.
- Implements multi-factor authentication (***MFA***) for user accounts with **administrative privileges**.
- Provides role-based access control (***RBAC***) to restrict unauthorized access to sensitive data or features.

**4. Monitoring and Logging**

- Includes real-time monitoring for performance metrics, system health, and usage patterns.
- Detailed logging of user actions, errors, and system events, stored securely for auditing purposes.
- Alerts and notifications for system issues, such as high load or failed requests, to facilitate proactive issue resolution.

**5. Cross-Platform Compatibility**

- The web application must support all major browsers (Chrome, Firefox, Edge, Safari) in their latest versions.
- The mobile application must be compatible with Android and iOS.

**6. Extensibility**

- Provides APIs for integration with third-party systems or additional services, following ***RESTful*** standards.
- Allows the addition of new features or modules without requiring significant system rework.

### **3.6. Main Proposal Content (System Requirements and Deliverables)**

## **Documentation Requirements**

- Complete software development lifecycle documentation using UML 2.0
- Required documents:
- User Requirements Document (URD)
- Software Requirements Specification (SRS)
- Software Architecture Document (SAD)
- Detailed Design Document (DDD)
- Implementation Documentation
- Test Documentation
- Installation Guide
- Source Code Documentation
- Deployment Package Documentation

## **Technical Stack**

### **Backend Technologies:**
- Framework: Spring Boot, Quarkus
- ORM: Hibernate
- Primary Database: PostgreSQL
- Cache Database: Redis

### **Frontend Technologies:**
- Framework: Angular
- Mobile Application: Flutter

## **System Components**

### ***Applications:***

- Identity Provider: centralized authentication and authorization using OIDC
- Subscription Management: Handle plans for enterprise subscriptions (e.g., free trial, premium), manage payment workflows and track billing history, enforce feature access based on subscription tiers. Subscription logic is independent of other business domains and requires a dedicated service for scalability and integration with payment gateways.
- Enterprise Management: manage building-related data and configurations. Focused solely on backend functionality for managing enterprise-related data.
- Emission Management: Perform calculations for GHG emissions based on operational data, provide APIs to calculate emissions in compliance with standards (e.g., ISO 14064, GHG Protocol), maintain formulas and coefficients for emissions calculations. Modular design enables updates to calculation logic without affecting other modules.
- Reporting and Export: Generate reports for GHG inventories, emissions data, and reduction targets, provide report formats aligned with certification requirements, allow exporting data for submission to regulatory bodies.Isolated report generation ensures scalability and flexibility in report formats.
- Notification Service: Send notifications for submission deadlines, anomalies, or account-related events, support email and SMS integrations for enterprises. Decouples communication logic, enabling easy integration with third-party messaging services.


### **Data Storage:**

- Relational Database (PostgreSQL): Core business data
- MinIO: High Performance Object Storage

### **Architecture & Infrastructure:**

- Microservices Architecture
- Authorization and Authentication: OIDC
- API Communication:
  - REST APIs
  - WebSockets

### **Thirty party services:**
