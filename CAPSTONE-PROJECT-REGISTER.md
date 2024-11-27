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

## **3.4 Actors:**

Consist of these roles:

1. **Building Owner/Manager**: Responsible for overall building operations, energy management, and cost control.
2. **Policymaker**: Establishes energy policies and compliance standards, focusing on sustainability goals.
3. **Service/Product Provider**: Offers technical services, equipment, or maintenance for building systems.

**Web Application**

The web application offers in-depth analytics, reporting, and configuration capabilities, catering to roles requiring detailed management and decision-making.

1. **Building Owner/Manager**:
- **Energy Usage Dashboard**: View comprehensive metrics for heating, cooling, and lighting systems.
- **System Configuration**: Manage HVAC schedules, zone controls, and equipment settings.
- **Reports**: Generate reports on energy usage, cost savings, and compliance.
- **Alerts**: Monitor notifications for anomalies, maintenance needs, and system failures.
1. **Policymaker**:
- **Policy Compliance Tracking**: Ensure alignment with green building standards and energy regulations.
- **Historical Data Analysis**: Review energy trends and assess long-term impacts of policies.
- **Benchmarking Tools**: Compare building performance against industry standards.
1. **Service/Product Provider**:
- **Maintenance Management**: Plan, track, and execute equipment maintenance schedules.
- **Diagnostics Dashboard**: Access system diagnostics and troubleshooting insights.
- **Task Updates**: Log completed tasks and report on equipment performance.

**Mobile Application**

The mobile app focuses on real-time updates, simplified interactions, and quick actions, ideal for users who need to operate on the go.

1. **Building Owner/Manager**:
- **Real-Time Monitoring**: Track energy usage, costs, and equipment status on-the-go.
- **Quick Alerts**: Receive push notifications for urgent system issues or anomalies.
- **Approval Tools**: Approve maintenance tasks or policy updates remotely.
1. **Policymaker**:
- **Key Metrics Overview**: Monitor progress toward policy goals via concise dashboards.
- **Instant Updates**: Receive alerts about deviations from compliance or sustainability targets.
1. **Service/Product Provider**:
- **Task Management**: Update and complete maintenance or repair tasks directly in the app.
- **Issue Reporting**: Log system faults with photos or descriptions from on-site locations.
- **Route Optimization**: Plan service routes for technicians more efficiently.

## **3.5. Non-functional requirements:**

**1. Performance and Scalability**

- The system supports up to 500 concurrent users during peak usage.
- Up to 5,000 named users can be registered in the system.
- Handles 1 million service requests per year.
- Service calls should have a ***response time of less than 0.5 seconds*** under normal load.
- The application should load the main page or dashboard in ***less than 2 seconds*** for infrequent users.
- The solution must be modular and scalable, allowing ***horizontal scaling*** to accommodate future growth in user base or system load.

**2. Usability**

- Designed for ***occasional users*** with an intuitive and user-friendly interface, ensuring minimal learning curve and ease of navigation.
- Provides tooltips, guidance messages, and visual cues to help new users understand functionalities without extensive training.
- Maintains consistency across web and mobile applications to avoid user confusion.

**3. Reliability and Availability**

- The system should have an uptime of **99.9%** annually, translating to no more than 8.76 hours of downtime per year.
- Built-in redundancy to ensure uninterrupted service in case of hardware or software failures.
- Periodic backups to prevent data loss and ensure recovery within **1 hour** of failure.

**4. Compliance and Security**

- The system complies with **federal administration guidelines** and other applicable data protection regulations (e.g., GDPR, CCPA).
- All sensitive data ***must be encrypted*** in transit (TLS 1.3 or higher) and at rest (AES-256).
- Implements multi-factor authentication (***MFA***) for user accounts with **administrative privileges**.
- Provides role-based access control (***RBAC***) to restrict unauthorized access to sensitive data or features.

**5. Maintainability**

- Designed with a modular architecture to enable easy updates, maintenance, and scalability.
- Codebase adheres to industry standards and is documented for easier onboarding of new developers.
- The system should allow feature updates with **zero downtime** or minimal service interruptions.

**6. Monitoring and Logging**

- Includes real-time monitoring for performance metrics, system health, and usage patterns.
- Detailed logging of user actions, errors, and system events, stored securely for auditing purposes.
- Alerts and notifications for system issues, such as high load or failed requests, to facilitate proactive issue resolution.

**7. Cross-Platform Compatibility**

- The web application must support all major browsers (Chrome, Firefox, Edge, Safari) in their latest versions.
- The mobile application must be compatible with Android and iOS.

**8. Extensibility**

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
- Distributed transaction (if any): saga pattern with Temporal and Kafka as message broker

### **Frontend Technologies:**

- Framework: Angular
- Mobile Application: Flutter

## **System Components**

### ***Applications:***

- Identity Provider: centralized authentication and authorization using OIDC
- Building (Enterprise) Management: manage building-related data and configurations
- Energy Management:
    - Analyze and calculate heating and cooling requirements for buildings
    - Track and manage equipments and maintenance schedules
    - Recommend energy optimization strategies for buildings
- Policy and Compliance
    - Earn certification or other recognitions
    - Help policymakers define and monitor compliance with energy regulations
- Notifications: Sends alerts and updates to users
- Reporting and Analytics: Aggregates and visualizes data for stakeholders
- Audit and Logging: Logs all system actions for auditing and compliance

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

-