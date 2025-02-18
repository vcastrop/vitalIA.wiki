# Deliverable 1

## Tabla de Contenidos
- [Introduction](#1-introduction)
  - [Purpose](#11-purpose)
  - [Scope](#12-scope)
  - [Product Overview](#13-product-overview)
    - [Product Perspective](#131-product-perspective)
    - [Product Functions](#132-product-functions)
    - [User Characteristics](#133-user-characteristics)
    - [Limitations](#134-limitations)
  - [Definitions](#14-definitions)
- [References](#2-references)
- [Specific Requirements](#3-specific-requirements)
  - [External Interfaces](#31-external-interfaces)
  - [Functions](#32-functions)
  - [Usability Requirements](#33-usability-requirements)
  - [Performance Requirements](#34-performance-requirements)
  - [Logical Database Requirements](#35-logical-database-requirements)
  - [Design Constraints](#36-design-constraints)

---

## 1. Introduction
### 1.1 Purpose

Vital IA is a digital tool designed to optimize medical appointment management at Universidad EAFIT's healthcare service. Using artificial intelligence, the chatbot facilitates automatic scheduling, rescheduling, and cancellation of appointments, improving operational efficiency and providing convenience to users. Additionally, the system will send automatic reminders to patients. The solution aims to simplify the experience for students, faculty, and administrative staff, allowing for more agile appointment management.





### 1.2 Scope

**Includes:**

* Automation of medical appointment management: Development of an AI-based chatbot that allows users to schedule, cancel, and reschedule medical appointments automatically.

* Medication finder and price comparison: The system will provide information on nearby pharmacies where users can purchase prescribed medications and compare prices.

* Automatic medication reminders: Implementation of a system that will send notifications to users to remind them to take their medications on time.

* Medication inventory management: Users will be able to track their remaining medication stock and receive notifications when they need to restock.

* Medical appointment rescheduling notifications: Users will receive alerts when an appointment is canceled and can decide whether to take the available slot.

* Medical test result access: Users can view, upload, and share their test results directly to the system.

* Medical service rating system: After each medical appointment, users will receive a satisfaction survey to evaluate the service and contribute to its improvement.

* Pre-appointment document reminders: The system will notify users if they need to bring specific documents or follow special instructions before their appointment.

* Medical document storage: Users will be able to upload and manage medical documents such as test results, prescriptions, and radiographs for better record-keeping.

**Does not include:** 

* Payment or billing management: This project does not cover the management of payments associated with medical appointments.

* Integration with external healthcare systems: The project will not include integration with healthcare systems outside Universidad EAFIT.

* Development of a mobile application: The system will be available only as a web interface; a mobile app will not be developed in this phase of the project.



### 1.3 Product overview

#### 1.3.1 Product perspective

Vital IA is an initiative that seeks future integration with Universidad EAFIT's existing medical appointment management system, allowing process automation and minimizing human errors. This system is positioned as a user service tool, offering a smoother and more efficient experience. Through artificial intelligence, Vital IA facilitates patient interaction, improving appointment availability and reducing waiting times. Future expansions may include additional healthcare services within the university.

#### 1.3.2 Product functions

* Chatbot-based medical appointment scheduling, rescheduling, and cancellation.

* Automatic notifications for appointment confirmations, reminders, and cancellations.

* AI-powered medication finder with pharmacy comparisons.

* Medication intake reminders and inventory tracking.

* Quick access to medical test results with upload and sharing options.

* Patient satisfaction rating system for service improvement.

* Document management system for storing medical records, prescriptions, and test results.

#### 1.3.3 User characteristics

* Students, faculty, and administrative staff of Universidad EAFIT: Primary users who require medical appointment scheduling and health-related services.

* Patients with prescribed medication: Users who need reminders and inventory tracking for their treatments.

* Individuals needing medical document management: Users who want to store and access their medical records easily.

* Users with accessibility needs: The system will include usability features to assist those with reduced mobility or difficulty typing.




#### 1.3.4 Limitations

* Technical and operational limitations:*

* Dependency on internet connection: The system requires a stable internet connection to function properly. In case of network interruptions, the platform will not be available for appointment management or reminders.

* Scalability limitations: The implementation of Vital IA is focused on the healthcare services of Universidad EAFIT and is not designed to be scaled to an institutional level or to integrate other healthcare services in this phase.

* Limited chatbot capabilities: Although the chatbot is AI-based, its interaction capacity is restricted to a specific set of tasks (scheduling appointments, sending reminders, etc.) and cannot perform complex tasks outside of these limits.

* Not available on mobile devices: In this phase, the system is limited to a web platform, with no mobile application available for users.

* Data integration restrictions: The system will not have the ability to integrate with external healthcare systems or databases outside the services provided by Universidad EAFIT.



### 1.4 Definitions


* **Chatbot:** An automated system that uses artificial intelligence to interact with users via text or voice. In Vital IA, the chatbot is used to manage medical appointments, send reminders, and answer health-related queries.

* **Artificial Intelligence (AI):** Technology that enables machines to simulate human cognitive functions, such as learning and decision-making. In this project, AI is used to optimize the process of scheduling appointments and managing medication reminders.

* **Automatic reminder:** A notification sent automatically to the user to remind them of important events, such as taking medications or upcoming medical appointments.

* **Medication inventory management:** A system that allows users to track their medication stock and receive alerts when they need to restock.

* **Web interface:** The platform through which users interact with the system, available online through a web browser, without the need for mobile apps.

* **User:** A person who uses the system to manage medical appointments, receive reminders, or store medical documents. In the context of Vital IA, users are primarily students, administrative staff, and professors at Universidad EAFIT.


### 2. References

1. **Consultation with Universidad EAFIT’s medical service**: Informal consultation with the university’s healthcare service provided context on the medical appointment management process, helping to shape the scope of the project.

2. **User assumptions based on the university community**: Since no formal user interviews were conducted, the user stories were created based on the developers' experiences and observations as students and members of the university community, reflecting the needs and behaviors of the target users.

3. **ChatGPT, OpenAI**: Assistance in structuring and drafting the documentation and providing guidance on the development of the project.

4. **Java Documentation**: Oracle’s official documentation on Java programming language, providing the necessary resources and guidelines for the development of the project. [Link](https://docs.oracle.com/en/java/)

5. **Spring Boot Documentation**: Official documentation of the Spring Boot framework, explaining how to build and deploy Java-based applications efficiently. [Link](https://spring.io/projects/spring-boot)

6. **IntelliJ IDEA Documentation**: Official documentation for IntelliJ IDEA, the integrated development environment used in the project. [Link](https://www.jetbrains.com/idea/documentation/)

7. **Visual Studio Code Documentation**: Official documentation for Visual Studio Code, used for certain components of the project. [Link](https://code.visualstudio.com/docs)

8. **Brainitnews**: An article discussing the role of AI chatbots in advancing universal healthcare in Colombia, which highlights their potential to improve patient care and healthcare service delivery. [Link](https://brainitnews.com/chatbots-con-ia-para-impulsar-la-salud-universal-en-colombia/)

9. **Trendtic**: A forum exploring how AI-powered chatbots are transforming patient care in Colombia, showcasing the country’s efforts to integrate this technology into healthcare services. [Link](https://www.trendtic.cl/2024/06/colombia-chatbots-con-ia-los-nuevos-transformadores-de-la-atencion-a-los-pacientes/)


## 3. Specific requirements
### 3.1 External interfaces


### 3.2 Functions


### 3.3 Usability Requirements


### 3.4 Performance requirements


### 3.5 Logical database requirements


### 3.6 Design constraints

