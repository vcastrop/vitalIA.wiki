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
* profile information and creation: The users will be able to create an account with their e-mail and password that they can use to login in any device.

* Optimization of medical appointment management: allows users to schedule, cancel, and reschedule medical appointments.

* Medication finder and price comparison: The system will provide information on nearby pharmacies where users can purchase prescribed medications and compare prices.

* Automatic medication reminders: Implementation of a system that will send notifications to users to remind them to take their medications on time.

* Medication inventory management: Users will be able to track their remaining medication stock and receive notifications when they need to restock.

* Medical appointment rescheduling notifications: Users will receive alerts when an appointment is canceled and can decide whether to take the available slot.

* Medical test result access: Users can view, upload, download and share their test results directly to the system.

* Medical service rating system: After each medical appointment, users will receive a satisfaction survey to evaluate the service and contribute to its improvement.

* Pre-appointment document reminders: The system will notify users if they need to bring specific documents or follow special instructions before their appointment.

* Medical document storage: Users will be able to upload and manage medical documents such as test results, prescriptions, and radiographs for better record-keeping.

**Does not include:** 

* Payment or billing management: This project does not cover the management of payments associated with medical appointments.

* Integration with external healthcare systems: The project will not include integration with healthcare systems outside Universidad EAFIT.

* Development of a mobile application (for now) : The system will be available only as a web interface; a mobile app will not be developed in this phase of the project.

* Caretaker acces to patients information: Caretakers won´t have acces to the system to look for patient´s information.

* multiple languages: VitalIA only support spanish 



### 1.3 Product overview

#### 1.3.1 Product perspective

Vital IA is an initiative that seeks future integration with medical services. This system is positioned as an user service tool, offering a smoother and more efficient experience. Vital IA facilitates patient interaction, improving appointment availability and reducing waiting times. Future expansions may include additional healthcare services within the university.

### System interfaces
**Healthcare Management Systems:** Integrates with centralized medical records and hospital management platforms to synchronize appointment data and patient information.

**- Pharmacy information through google:** Interfaces with Google's Custom Search API to retrieve real-time medication pricing and availability information from online sources. The system submits structured queries to Google, extracts relevant data from pharmacy listings, and compares the results to provide users with a direct link to the best available option.

**- Third-Party Notification Services:** Works with SMS and email APIs to send appointment confirmations, medication reminders, and other alerts.

### User interfaces
**Patient Dashboard:** Provides an intuitive interface for managing appointments, tracking medication inventory, and uploading medical documents.

**Web site:** Ensures patients can interact with the system on the go via mobile and desktop friendly designs.

**Document Viewer:** Allows users to view, download, and share medical test results and other records.

**Calendar Viewer:** Allows users to view their appointments and medication schedules and inventory.

### Hardware interfaces
**Desktop and Laptops:** For detailed management and review of health information by patients and administrative staff.
**Mobile Devices:** For smartphones and tablets to facilitate easy access to appointment scheduling and notifications.

### Software interfaces
**Web Browsers:** Compatible with major browsers such as Chrome, Firefox, and Safari for access via web applications.

**Cloud-based Databases:** Utilizes cloud storage solutions for secure management of patient data, appointment records, and medical documents.

### Communications interfaces
**HTTPS Protocols:** Guarantees secure data transmission between the platform and its users.

**Email and SMS Gateways:** Facilitates the delivery of notifications, reminders, and confirmations to patients.

### Memory
**Patient Data:** Stores user profiles, appointment histories, and medication logs in a secure environment.

**Document Storage:** Accommodates various file formats (e.g., PDF, JPG, PNG) for medical records with optimized data retrieval processes.

### Operations
**24/7 Availability:** Ensures that patients can access the platform at any time, with redundant systems and disaster recovery measures in place.

**Automated Maintenance:** Incorporates regular data backups and system updates to maintain optimal performance without disrupting user experience.

### Site adaptation requirements
**Customizable Integration:** Can be configured to work with various healthcare infrastructures, allowing for smooth adaptation to new sites, such as different departments within a university or affiliated healthcare centers.


### 1.3.2 Product functions

* Medical appointment scheduling, rescheduling, and cancellation.

* Automatic notifications for appointment confirmations, reminders, and cancellations.

* Medication finder with pharmacy comparisons.

* Medication intake reminders and inventory tracking.

* Quick access to medical test results with upload and sharing options.

* Patient satisfaction rating system for service improvement.

* Document management system for storing medical records, prescriptions, and test results.

### 1.3.3 User characteristics

* Students, faculty, and administrative staff of Universidad EAFIT: Primary users who require medical appointment scheduling and health-related services.

* Patients with prescribed medication: Users who need reminders and inventory tracking for their treatments.

* Individuals wanting medical document management: Users who want to store and access their medical records easily.



#### 1.3.4 Limitations

**a) Regulatory Policies:**
Vital IA must comply with Colombian regulations such as Law 1581 of 2012 on Data Protection and other relevant national standards. This restricts how patient data can be collected, stored, and processed, imposing strict requirements on privacy and security measures.

**b) Hardware Limitations:**
The system is expected to run on standard web-enabled devices and local server hardware. However, local infrastructure challenges—such as variable internet bandwidth and occasional power fluctuations—may limit the system's ability to consistently provide real-time data, especially during peak usage.

**c) Interfaces to Other Applications:**
Vital IA needs to integrate with external applications like healthcare management systems and the Google Custom Search API. These predefined interfaces and data exchange protocols constrain the system design, as the platform must adhere to established standards and formats to ensure interoperability.

**d) Parallel Operation:**
The platform must support simultaneous user sessions and concurrent processing of multiple queries. This requirement limits design options by mandating robust architecture and frameworks capable of managing parallel operations without compromising data integrity or performance.

**e) Audit Functions:**
Robust audit trails are necessary to monitor user activity and system events for security and compliance purposes under Colombian regulatory standards. This requirement limits design choices, as it necessitates the implementation of secure logging mechanisms and regular audit capabilities.

**f) Control Functions:**
Critical control functions—such as appointment scheduling, medication tracking, and alert generation—must operate with high precision. These control mechanisms impose strict requirements on system behavior and error handling, limiting flexibility in design and implementation.

**g) Signal Handshake Protocols:**
If any internal or external components require low-level signal handshaking (for example, in certain hardware integrations), the system must adhere to specific protocols (like XON-XOFF or ACK-NACK). Although this is less common in a web-based application, it can limit the design if such interfaces are required.

**h) Quality Requirements:**
Vital IA must meet high standards for reliability, availability, and performance. Given the critical nature of healthcare services in Colombia, the system is required to implement redundant systems, rigorous testing, and real-time monitoring, all of which restrict cost-saving measures that might compromise quality.

**i) Criticality of the Application:**
As a healthcare platform, Vital IA is considered critical for patient care. Any failure or downtime directly impacts users, which forces the supplier to prioritize robust, high-availability solutions and comprehensive disaster recovery strategies, limiting design flexibility.

**j) Safety and Security Considerations:**
The system must ensure strong protection of sensitive patient data through encryption, secure authentication, and compliance with Colombian cybersecurity standards. These requirements limit design options by necessitating continuous security updates and adherence to strict safety protocols.

**k) Physical/Mental Considerations:**
Vital IA must be accessible to users with varying physical abilities and cognitive skills. This means the user interface must follow established accessibility standards, such as WCAG, to accommodate diverse user needs. These considerations restrict the supplier to design solutions that minimize cognitive load and support users with disabilities.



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
It allows users to locate pharmacies where they can purchase prescribed medications by manually entering the drug name or uploading a medical prescription. The system processes this input and retrieves a link to the pharmacy offering the best option, also display essential details such as contact information and location. The input data originates from user entries or scanned prescription documents, while the output is structured in JSON format, making it compatible with other modules. The search function ensures results are retrieved within milliseconds, with location-based filtering optimizing response times. This API integrates with the Document Scanning feature to extract prescription details and with the Medication Inventory Management system to suggest refills when stock is low. Users receive a confirmation message upon successful retrieval, while an error message appears if no pharmacies are found.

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
*  A new user should be able to perform a basic operation within 5 minutes of first use.
*  The system should allow users to complete common tasks in three or fewer steps.
*  Returning users should be able to resume operations without re-reading documentation.
*  User surveys should indicate at least an 80% satisfaction rate.
*  The application must be fully functional on both mobile and desktop browsers.


### 3.4 Performance requirements
**PR01 – Response Time:**
Vital IA shall respond to any user query—sush as medication search or appointment scheduling requests—in less than 2 seconds under normal operating conditions. This requirement is measurable and ensures a real-time user experience.

**PR02 – Concurrent User Support:**
The system shall support a maximum of 50 simultaneous user session without serious or significant problems. This requirement guarantees that during peak hours, all users experience consistent functionality and responsiveness.

**PR03 – Data Processing Throughput:**
Vital IA shall be capable of processing at least 50 transactions per minute—this includes medication search requests, appointment updates, and notifications—under peak load conditions. This throughput requirement ensures timely processing and system responsiveness even during high demand.

**PR04 – External API Response Time:**
When performing external API calls, such as querying the Google Custom Search API for medication data, the system shall complete these requests within an average of 5 seconds. This performance metric is important for providing up-to-date pricing and availability information without delay.

**PR05 – System Availability:**
Vital IA should process appointment bookings or cancellations within 30 seconds. This requirement ensures smooth customer interactions



### 3.5 Logical database requirements

**LDR01 (FR01, FR02, FR03): Patient Account Information**

The database will store patient account information, including unique patient IDs, encrypted passwords, email addresses, usernames, and account creation dates. This information is accessed frequently during user authentication and profile management. The system enforces integrity constraints by requiring unique IDs, valid email formats, and non-null essential fields, and patient records will be retained for at least 5 years.

**LDR02 (FR04, FR05, FR06, FR07): Appointment Records**

The database will manage appointment data by recording appointment IDs, patient IDs, appointment dates, times, service types, statuses (such as scheduled, canceled, or rescheduled), and creation timestamps. These records are updated and queried frequently during scheduling and modifications. Integrity constraints ensure that appointment IDs are unique, dates are valid and in the future when scheduled, and key fields are non-null. Appointment records will be maintained for a minimum of 5 years after the appointment date.

**LDR03 (FR08, FR09, FR10, FR11, FR12): Medication and Pharmacy Data**

The database will store medication-related information, including medication names, dosage details, current inventory levels, refill alerts, and pricing/availability data retrieved from the Google Custom Search API. This data is accessed regularly for medication searches and inventory updates. Integrity constraints will enforce valid numerical ranges (e.g., no negative values) and proper relationships where applicable. Medication records, including external pricing data, will be retained for at least 5 years.

**LDR04 (FR13, FR14, FR15, FR16): Medical Document Metadata**

The database will store metadata for uploaded medical documents such as document IDs, patient IDs, document types (e.g., prescription, test result, report), upload dates, file formats, and file sizes (with a maximum of 5 MB per file). These records support efficient categorization and retrieval of documents. The system will enforce uniqueness of document IDs and non-null constraints on critical metadata, with records retained for a minimum of 5 years from the date of upload.

**LDR05 (FR17, FR18, FR20): Audit Logs and System Activity**

The database will log system activity, including audit logs that record log IDs, patient IDs, action types (such as appointment booking, document upload, medication updates), timestamps, and supplementary metadata like IP addresses or session IDs. These logs are generated continuously and must be quickly queryable, with integrity constraints ensuring unique log entries and chronological accuracy. Audit logs will be retained for at least 3 years to support regulatory and troubleshooting needs.


### 3.6 Design constraints
- Data Privacy laws: The system must comply with [Ley 1581 de 2012 and Decreto 1377 de 2013](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=53646), which regulate the handling of personal data in Colombia.
- Healthcare Regulations: If the system interacts with medical data, it must align with [Resolución 1995 de 1999](https://www.alcaldiabogota.gov.co/sisjur/normas/Norma1.jsp?i=16737), which sets standards for electronic medical records in Colombia.
- Internet Access Limitations: Some users may have limited or unstable internet connections, so the system should be optimized for low-bandwidth environments.
- Spanish Language: The interface must be 100% in Spanish, using clear and culturally appropriate terminology.
- Efficient Use of Resources: Since the project has limited computing resources, the system should be lightweight and optimized for efficient database queries and API calls.
- Scalability for Growth: The system should be designed to handle an increasing number of users as it expands its digital services.
- User Authentication: Must include secure login mechanisms
- Data Encryption: All sensitive user data must be encrypted both in transit and at rest to prevent security breaches.
- Limited Development Time: Since this is a university project, the timeline is constrained by academic schedules, making efficient planning and task distribution critical.
- Open Source or Free Technologies: To reduce costs, the project should prioritize open-source frameworks

## 4. Video
[video link](https://youtu.be/FHYfdTBhO2w?si=M9a18WUe4ktkSV4i)

[mockup link](https://vali150410.wixsite.com/vitalia)

## 5. Project Management
### Weekly Meetings:
### Retrospective:
**What should we continue to do (best practices)?**
- Weekly meetings are helpful to stay aligned
- Maintaining a well-structured backlog with clear priorities
- Encouraging open communication between team members
- Using GitHub for version control and keeping commits well-documented.

**What should we start doing?**
- short brainstorming sessions on the meetings
- Dividing tasks based on each member’s strengths while still allowing learning opportunities.
- Reviewing each other’s code to maintain quality and catch errors early.
- Keeping track of sprint goals and deadlines to avoid last-minute stress.
- Conducting mid-sprint check-ins to ensure we’re on track before the sprint review.

**What should we stop doing?**
- Leaving documentation for the last minute—it should be updated continuously.
- Overloading a single person with too many responsibilities.
- Starting development before properly defining user stories and acceptance criteria.
- Ignoring minor bugs that pile up later and become a bigger issue.
