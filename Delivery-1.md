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
To revolutionize healthcare management by simplifying and automating critical aspects of medical consultations and patient care.
Vital IA is a digital tool designed to optimize medical processes between patients and medical entities, in this context at EAFIT's University odontology healthcare service. Integrating artificial intelligence to optimize processes such as scheduling, rescheduling, cancellation of medical appointments, improving operational efficiency and providing convenience to users. Additionally, the system will send automatic reminders about medications, documents needed prior appointment to patients. The solution aims to simplify the experience for users, in this case students, allowing for more agile appointment management. Also, this features seek to give the patients more control and tracking over their medical treatments.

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

3. **ChatGPT, OpenAI**: Assistance in structuring the documentation and providing guidance on the development of the project.

4. **Java Documentation**: Oracle’s official documentation on Java programming language, providing the necessary resources and guidelines for the development of the project. [Link](https://docs.oracle.com/en/java/)

5. **Spring Boot Documentation**: Official documentation of the Spring Boot framework, explaining how to build and deploy Java-based applications efficiently. [Link](https://spring.io/projects/spring-boot)

6. **IntelliJ IDEA Documentation**: Official documentation for IntelliJ IDEA, the integrated development environment used in the project. [Link](https://www.jetbrains.com/idea/documentation/)

7. **Visual Studio Code Documentation**: Official documentation for Visual Studio Code, used for certain components of the project. [Link](https://code.visualstudio.com/docs)

8. **Brainitnews**: An article discussing the role of AI chatbots in advancing universal healthcare in Colombia, which highlights their potential to improve patient care and healthcare service delivery. [Link](https://brainitnews.com/chatbots-con-ia-para-impulsar-la-salud-universal-en-colombia/)

9. **Trendtic**: A forum exploring how AI-powered chatbots are transforming patient care in Colombia, showcasing the country’s efforts to integrate this technology into healthcare services. [Link](https://www.trendtic.cl/2024/06/colombia-chatbots-con-ia-los-nuevos-transformadores-de-la-atencion-a-los-pacientes/)


## 3. Specific requirements
### 3.1 External interfaces
### Medication Finder API 
It allows users to locate pharmacies where they can purchase prescribed medications by manually entering the drug name or uploading a medical prescription. The system processes this input and retrieves a list of pharmacies, displaying essential details such as contact information, location, and real-time pricing, ensuring accuracy through continuous database updates. The input data originates from user entries or scanned prescription documents, while the output is structured in JSON format, making it compatible with other modules. The search function ensures results are retrieved within milliseconds, with location-based filtering optimizing response times. This API integrates with the Document Scanning feature to extract prescription details and with the Medication Inventory Management system to suggest refills when stock is low. Users receive a confirmation message upon successful retrieval, while an error message appears if no pharmacies are found.

### The Medication Inventory Management API 
It enables users to monitor their available medications by entering data manually or syncing with the Medication Reminder System. Each logged medication intake updates the inventory in real time, ensuring users receive notifications three days before a medication runs out. The input includes user-reported stock levels, scanned prescription data, and automatic updates from medication reminders, while the output consists of inventory details such as medication name, remaining quantity, and estimated depletion date. Information is presented in JSON format, ensuring compatibility with other modules. Notifications follow a predefined schedule, triggering alerts before critical stock levels are reached. If a medication supply is low, the system generates an automatic notification, while an error message is displayed if data is insufficient. This feature is integrated with the Medication Reminder System to update stock automatically, with the Medication Finder to locate pharmacies for restocking, and with Document Storing to save prescription records for better tracking.

### The Medical Appointment Scheduler API
This API provides users with the ability to book, manage, and reschedule medical appointments by selecting a specialty, date, and time. The system ensures only available time slots are displayed, preventing scheduling conflicts through real-time updates. Input data includes user-selected parameters such as specialty and preferred date, while the output consists of confirmed appointment details formatted in JSON. The scheduler operates within a 24-hour format, with response times optimized to provide near-instant feedback. It is closely integrated with the Medical Appointment Rescheduling API, allowing users to modify appointments seamlessly. If a scheduling request is successful, a confirmation message is provided; otherwise, users receive an error notification. Additionally, this API links with the Document Reminder System to notify users about required documents before their appointment.

### The Medication Reminder System
Ensures users take their prescribed medications on time by sending push notifications based on their prescription schedule or manual input. Users can configure reminders within a 24-hour format, adjusting notification preferences to suit their needs. The input consists of scheduled medication times, user-set preferences, and prescription details extracted from the Medication Inventory Management system. The output includes push notifications and text messages confirming delivery or informing users of failures. The system updates the Medication Inventory Management module each time a dose is logged as taken, ensuring stock levels remain accurate. Notifications are triggered based on predefined schedules and user preferences, ensuring timely reminders. If a reminder fails to send, the user is alerted with an error message.

### The Medical Document Storage API 
Allows users to upload and categorize medical records such as prescriptions, test results, and reports. It supports multiple file formats, including PDF, JPG, and PNG, ensuring immediate retrieval while managing file sizes within predefined limits. The input consists of user-uploaded documents, categorized based on extracted metadata, while the output includes document storage confirmations and retrieval success messages. Integration with the Medical Appointment Scheduler ensures users receive document reminders linked to their appointments. If an upload is successful, a confirmation message is displayed; otherwise, an error notification appears. The system organizes documents chronologically and by category, optimizing searchability for the user.
### The Test Results Access API 
Allows users to quickly access their saved medical test results, ensuring they can review them whenever needed. The system enables users to view previously saved test results within the application, maintaining an organized structure based on date and type to facilitate quick searches. Additionally, users have the option to download or share their test results securely.
The input consists of test results stored by the user, while the output is the structured presentation of these results within the app interface. Users can search for specific test results by filtering them based on date or type, enhancing accessibility.
The system operates in real time, providing immediate access to stored test results. If test records exist, they are displayed accordingly; otherwise, an error message informs the user that no results are available.

### The Medical Service Rating API
Allows users to provide feedback on their medical experience by completing a brief satisfaction survey after each appointment. The system automatically prompts users to rate aspects such as professionalism, punctuality, and ease of system use. Input data includes user ratings and optional comments, while the output consists of structured feedback stored anonymously and sent to the administrative area for analysis. This API integrates with the Medical Appointment Scheduler to ensure surveys are triggered immediately after an appointment is marked as completed. If feedback is submitted successfully, a confirmation message is displayed; otherwise, users receive an error notification.

### The Medical Appointment Rescheduling API
Notifies users when an earlier appointment becomes available due to cancellations. Users can choose to accept or decline the new time slot, and if accepted, the system updates their appointment details automatically. The input consists of real-time availability updates from the Medical Appointment Scheduler, while the output includes appointment modification confirmations formatted in JSON. Timing constraints ensure that new slots are offered within minutes of availability. This API works closely with the Medical Appointment Scheduler to prevent scheduling conflicts, ensuring accuracy in appointment records. Users receive confirmation messages for successful rescheduling, while an error notification is displayed if the slot is no longer available.

### -	Documents Reminder for Medical Appointment 
Ensures users bring necessary documents or follow preparation instructions before their medical appointments. Upon scheduling an appointment, the system generates a notification listing required documents or preparation steps. The input consists of predefined document requirements linked to different appointment types, while the output includes reminders formatted in JSON. Notifications are sent 24 hours before the scheduled appointment, giving users ample time to prepare. This feature integrates with the Medical Appointment Scheduler API to ensure appointment details and document requirements are aligned. Users receive a confirmation message upon acknowledgment, while an error notification appears if the reminder cannot be delivered.


### 3.2 Functions
**FR01 – User Registration:**
The system shall allow a user to create an account using an email address and a password, capturing only the essential information (such as the user's name, email, and password). This requirement is necessary to uniquely identify each user and will be verified through successful registration tests without imposing specific details regarding the underlying storage technology.

**FR02 – User Authentication:**
The system shall allow a user to log in using valid credentials. This requirement is essential to ensure secure access to the application's functionalities and will be verified by confirming that only valid credentials permit access, without specifying the underlying authentication mechanism.

**FR03 – Password Recovery:**
The system shall enable a user to recover a forgotten password by sending a password reset link to the email address associated with the account. This requirement is critical for maintaining continuous access and will be verified by testing that the reset link is successfully sent, without detailing internal encryption or security processes.

**FR04 – Medical Appointment Scheduling:**
The system shall allow a user to schedule a medical appointment by selecting an available specialty, date, and time. This requirement is fundamental for appointment management and will be verified by confirming that an appointment record is created when the user selects the required parameters.

**FR05 – Appointment Cancellation:**
The system shall permit a user to cancel a previously scheduled medical appointment provided that the cancellation occurs at least 24 hours in advance. This requirement prevents scheduling conflicts and will be verified through tests that confirm the appointment is either removed or rescheduled within the specified time frame.

**FR06 – Appointment Rescheduling Notification:**
The system shall notify a user in real time when an earlier appointment slot becomes available due to cancellations, thereby allowing the user to accept or decline the new option. This requirement is essential for optimizing appointment availability and will be verified by confirming that the notification is received on the user's device.

**FR07 – Appointment Confirmation:**
The system shall send a confirmation message to the user immediately after an appointment is scheduled or rescheduled, including all pertinent appointment details. This requirement is necessary for effective communication and will be verified by confirming the receipt of the confirmation message.

**FR08 – Medication Finder:**
The system shall allow a user to search for pharmacies where prescribed medications can be purchased by either manually entering the drug name or uploading a medical prescription. This requirement is essential for facilitating medication acquisition and will be verified by ensuring that the search returns correctly structured results.

**FR09 – Display Pharmacy Information:**
The system shall display the contact details, location, and pricing information of the pharmacies found in a structured and unambiguous format. This requirement is necessary for enabling users to accurately compare options and will be verified by visually inspecting the presented data.

**FR10 – Medication Inventory Management:**
The system shall automatically update the user's medication inventory each time a dose is recorded as taken, thereby enabling real-time tracking of available stock. This requirement is indispensable for maintaining treatment continuity and will be verified by confirming that inventory records are updated accordingly.

**FR11 – Medication Refill Notification:**
The system shall send a notification to the user three days before a medication is predicted to run out, ensuring that the user has sufficient time to obtain a refill. This requirement is critical for preventing treatment interruptions and will be verified by testing that the alert is issued within the stipulated timeframe.

**FR12 – Medication Reminder:**
The system shall send push notifications to the user at the scheduled times for medication intake. This requirement is crucial to ensure adherence to the prescribed medication regimen and will be verified by confirming that notifications are delivered at the correct times without detailing the specific sending mechanism.

**FR13 – Medical Document Upload:**
The system shall allow a user to upload medical documents in PDF, JPG, or PNG formats, with each file restricted to a maximum size of 5 MB. This requirement is essential for ensuring traceability of medical information and will be verified by testing the upload of files that meet the specified criteria.

**FR14 – Medical Document Categorization:**
The system shall categorize uploaded medical documents—either automatically or through manual intervention—into predefined categories (such as prescriptions or test results). This requirement is necessary for organizing information clearly and will be verified by confirming that documents are correctly classified within the system.

**FR15 – Access to Medical Test Results:**
The system shall allow a user to access and view saved medical test results, organizing them by date and type to facilitate quick searches. This requirement is indispensable for rapid retrieval of test information and will be verified by confirming the correct presentation of the requested results.

**FR16 – Download and Sharing of Test Results:**
The system shall provide the option for a user to download or share medical test results in standard formats. This requirement is necessary for the effective transfer of information and will be verified through tests that confirm the functionality of both downloading and sharing features.

**FR17 – Medical Service Rating:**
The system shall prompt a user to complete a brief satisfaction survey after each appointment to rate aspects such as professionalism and punctuality. This requirement is fundamental for continuous improvement of service quality and will be verified by ensuring that the survey responses are received and recorded.

**FR18 – Centralized Notifications Management:**
The system shall offer a centralized feature for managing all notifications related to appointments, medication reminders, and document requirements. This requirement is essential for consolidating user communication and will be verified by confirming that alerts are effectively administered through the user interface.

**FR19 – User Profile Management:**
The system shall allow a user to view and update personal information, including medical history details, ensuring that the data remains current without imposing specific storage format constraints. This requirement is indispensable for personalizing the service and will be verified by confirming that profile updates are successfully processed.

**FR20 – Action Logging and Audit Trail:**
The system shall log all critical user actions—such as scheduling, canceling, or rescheduling appointments, uploading documents, and recording medication intake—thereby enabling traceability and auditability. This requirement is necessary for ensuring security and facilitating incident resolution, and will be verified by inspecting the activity logs maintained by the system.


### 3.3 Usability Requirements


### 3.4 Performance requirements


### 3.5 Logical database requirements


### 3.6 Design constraints

