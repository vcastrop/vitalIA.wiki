# Deliverable 3

## Tabla de Contenidos

- [1. Architecture & Data](#1-architecture--data)
  - [1.1. Deployment Diagram](#11-deployment-diagram)
  - [1.2. Component Diagram](#12-component-diagram)
  - [1.3.Data Model](#13data-model)
- [2. Corporate Image](#2-corporate-image)
- [3. Repository](#3-repository)
- [4. Project Management](#4-project-management)
    - [4.1. Backlog](#41-backlog)
    - [4.2. Weekly Meetings](#42-weekly-meetings)
    - [4.3. Retrospective](#43-retrospective)
- [5. Format for Acceptance and Usability ](#5-format-for-acceptance-and-usability-)
---

## 1. Architecture & Data

### 1.1. Deployment Diagram
![image](https://github.com/user-attachments/assets/5729e602-0e73-4502-a524-58cfddf02f53)
This architecture diagram outlines the VitalIA application leveraging a client-server model with external integrations:

Client Layer:

Actor: User/Patient

Device: Accesses the application via a Web Browser.

Communication: Uses HTTP/HTTPS to interact with the frontend.

Frontend Layer:

Web Server: Hosts the User Interface, built with HTML and Bootstrap.

Role: Responsible for rendering UI and making asynchronous REST API calls to the backend.

Backend Layer:

Backend Server:

Implements core business logic using Django (Python framework).

Exposes a RESTful API to the frontend.

Communicates with other services (e.g., database, notifications, file storage).

Database:

SQLite used for data persistence (lightweight, suitable for development or small-scale applications).

Stores patient records, appointments, etc.

External Services:

File and Document Storage:

Used to manage and store medical files (e.g., .PDF, .JPG, .PNG).

Accessed via HTTP/HTTPS, REST API, or optionally SFTP for secure file transfer.

Notifications Service:

Email via SMTP (e.g., SendGrid) and SMS via HTTP API (e.g., Twilio).

Used for appointment reminders, confirmations, or general communication.


### 1.2. Component Diagram
![Diagrama de componentes ](https://github.com/user-attachments/assets/bbe6f291-aa61-4fcd-8829-e32d8f20ded0)

The following component diagram represents the logical architecture of the VitalIA system at the end of Sprint 3. The main goal of the diagram is to show the core modules of the system, their responsibilities, and how they interact with each other through well-defined interfaces.

What does the diagram represent?

This diagram illustrates the modular structure of VitalIA, based on a client-server architecture:

Frontend VitalIA-UI: Built with Django Templates (HTML, CSS, JS). This module communicates with the backend via HTTP calls to REST interfaces.

Backend VitalIA: Implemented in Django. Responsible for handling business logic, integrating with external services, and managing data persistence in the system's database.

VitalIA Database: Central repository where user information, appointments, documents, reminders, exam results, and medications are stored.

External APIs: The backend uses external services such as:

PharmacySearchAPI, which connects to Google Custom Search to look up pharmacies.

NotificationServiceAPI, which connects to Email/SMS services to send reminders.

Changes made in Sprint 3

A new general architectural overview was added to clarify the separation of layers and to facilitate understanding of the entire system.

Textual descriptions were added for each module to avoid misinterpretations.

UML notation was improved, ensuring proper use of stereotypes (<<interface>>, <<component>>) and dependency relationships.

Purpose

This diagram aims to enhance the technical understanding of the system, serving as a guide for developers, testers, and other team members. Additionally, it fulfills the requirement of showing how system components are integrated, highlighting internal structure and key dependencies.



### 1.3.Data Model
The following diagram represents the updated data model for the VitalIA application. This model integrates key entities to support functionalities such as medical appointments, medication management, reminders, medical results, and document notifications. 

A major improvement in this iteration is the **implementation of user-based data management**, ensuring that all records are associated with the authenticated user.

Key Changes from Previous Version
- **User Association:**
Most entities now include a relationship with the User model (ForeignKey or OneToOneField), allowing personalized data handling for each logged-in user.

- **Reminder & Document Management:**
The Reminder and Documento models were enhanced to properly link reminders with required documents. Document confirmation workflows were implemented based on user interaction.

-  **Reminders:**
A dedicated MedicationReminder model was added to manage personalized medication schedules for users.

- **Dynamic Medical Appointments:**
The Cita model now assigns appointments directly to users, enabling each user to view and manage their own medical appointments.

- **Improved Stock Control:**
The relationship between Medicamento, Farmacia, and StockMedicamento ensures accurate tracking of medicine availability across pharmacies.

**Entities Overview**
- **User:** Handles authentication and links all personal data.

- **Reminder:** Manages appointment-related document reminders.

- **Documento:** Tracks documents pending confirmation or already confirmed.

- **MedicationReminder:** Schedules medication intake reminders.

- **Cita, Doctor, Especialidad:** Structure for booking and managing medical appointments.

- **Medicamento, Farmacia, StockMedicamento:** Controls medicine availability and pricing.

- **MedicalResult:** Stores uploaded medical test results for each user.

- **Paciente:** Extended profile information for users.

This model ensures scalability, security, and efficient data management by centralizing user-specific operations.
![datamodelEntrega3.png](datamodelEntrega3.png)



## 2. Corporate Image

**Project Name:** VitalIA  
**Slogan:** *Your healthcare assistant.*

**Logo:**

![Logo estudio creativo gradiente y minimalista fucsia y negro ](https://github.com/user-attachments/assets/c16bb311-feb3-4423-9fec-8044d7ef8f20)

**Isotype:**

![Logo estudio creativo gradiente y minimalista fucsia y negro  (1)](https://github.com/user-attachments/assets/f942d73e-0789-441d-bebe-cb790855e270)

> The logo combines a stethoscope forming a heart with an ECG line inside, symbolizing health, technology, and care. The use of **light blue** evokes trust, innovation, and digital intelligence. The modern font highlights simplicity and accessibility, while the “IA” in blue reinforces the presence of artificial intelligence in the brand.

## 3. Repository

[link repositorio](https://github.com/vcastrop/vitalIA/tree/main/django)



## 4. Project Management







### 4.2. Weekly Meetings

**07 - April - 2025**

---

**Isabella Idarraga**
- What did you do last week?

  I worked on improving the user interface by translating the navigation bar and key components of the platform into Spanish to enhance usability. I also started setting up the user authentication system (login and registration).

- What are you going to do this week?

  I will complete the authentication process and begin developing the feature to allow users to view their scheduled medical appointments.

- Are there any obstacles in the way?

  Minor challenges ensuring that the translated UI remains consistent across all modules.

**Valentina Castro**
- What did you do last week?

I finalized the updated design of the homepage. I removed placeholder buttons, centered the content, and successfully integrated the project logo.

- What are you going to do this week?

The next step was to start redesigning the Test Results page, adding the ability to upload and view documents on the same screen.

- Are there any obstacles in the way?

I was concerned about properly displaying files after upload and about serving media files during development. Another minor issue was keeping styles consistent across different sections of the site.

**Juan Pablo Corena**
- What did you do last week?

I worked on improving the front end of the drug search page, as well as fixing some bugs in it.

- What are you going to do this week?

I will work on the code so that when a user enters the wrong drug name, the page will make suggestions for drug names that are the same so that the search will be easier.

- Are there any obstacles in the way?

regardless of whether the user enters the name of the drug correctly or incorrectly, the site still makes the suggestion as if the user had misspelled it.


**Thomas Buitrago**
- What did you do last week?

  I worked improving the MedReminders form with the database to connect the funcionality with the whole app avoiding conflicts with other funcionalities.

- What are you going to do this week?

  I am planning to improve the styles of the form to create reminders in an easier and user-friendly way, along with the list of the reminders created.

- Are there any obstacles in the way?

  For now just organizing my time to accomplish the goals and to finish the tasks on time I has been challenging.

**Kevin Emmanuel Pabon**
- What did you do last week?
This week i worked on improving the reminders sistem correcting errors in key functions also improving the frontend panel and interface with the corporate colors of vitalIA and making it more intuitive and user-friendly. 

- What are you going to do this week?
This week i would improve the reminders section applying AI integration in the manual reminders for the user and testing it. 

- Are there any obstacles in the way?
Learning about the AI integration.



---

**14 - April - 2025**

---

**Isabella Idarraga**
- What did you do last week?

  I finalized the implementation of the user authentication system, including secure login, registration, and logout functionalities. Additionally, I refined the navigation bar to ensure it is responsive and fully adapted to Spanish.

- What are you going to do this week?

  I will focus on developing the functionality for users to view their booked medical appointments, filtering them based on the authenticated user.

- Are there any obstacles in the way?

   Integrating the appointment view feature with existing data models required some adjustments to ensure proper user filtering.

**Valentina Castro**
- What did you do last week?

I began integrating the frontend of the VitalIA platform by setting up the initial structure of the homepage.

- What are you going to do this week?

 I planned to organize the static files and templates by creating a dedicated home directory for better structure.

- Are there any obstacles in the way?

One challenge was maintaining consistent static file paths across Django templates, especially when moving files into newly organized folders.

**Juan Pablo Corena**
- What did you do last week?
Improved front end issues in the section of medication finder to have harmony with the rest of the page, also I solved problems in the search for drugs in the search bar.

- What are you going to do this week?
Implement the use of libraries that allow that when the patient enters the name of a drug incorrectly, it will suggest names for the patient to choose the one he/she is looking for.

- Are there any obstacles in the way?
Solve the problem that no matter if the name is entered correctly or incorrectly, the suggestions always appear.


**Thomas Buitrago**
- What did you do last week?

  I stared searching for APIs connect the app with the user email address to send notifications about their Medication Reminders. Also I worked improving the styles of the page.

- What are you going to do this week?

  I worked on the MedReminders funcionality, creating a calendar so the users can pick their start date and end date of their medication in a more intuitive and user-friendly way.


- Are there any obstacles in the way?

  Knowing how the APIs for sending notifications via SMS or Email will take me some time researching, and it is going to be a challenge integrating the API with the whole funcionality.


**Kevin Emmanuel Pabon**
- What did you do last week?
Last week I worked on integrating AI for manual user reminders, offering document recommendations for the medical appointment, and automatically creating a description for the patient's reminder message.

- What are you going to do this week?

I will connect the list of document reminders that the patient creates so that the documents are saved by the system. When it comes time to confirm their documents, the system is efficient, and after receiving their document reminder, the patient only has to confirm the documents specified in the reminder.

- Are there any obstacles in the way?
Connecting the documents between documents reminder section and documents confirmation section.


---

**21 - April - 2025**

---

**Isabella Idarraga**
- What did you do last week?

   I successfully implemented the "View My Appointments" feature, allowing users to see their scheduled medical appointments dynamically. I also reviewed and adjusted some UI elements to maintain consistency throughout the platform.

- What are you going to do this week?

   Finalize testing of the functionalities I developed and assist the team in integrating remaining components before submission.

- Are there any obstacles in the way?

   Some delays were caused by the need to adjust incomplete features from other modules to ensure full platform integration.


**Valentina Castro**
- What did you do last week?

I worked on improving the frontend of the VitalIA homepage.

- What are you going to do this week?

I'm focusing on redesigning the Test Results page. The goal is to allow users to upload and view documents from the same interface. I will work on both the backend (model, view, and file handling logic) and frontend (form styling, document display layout) to ensure functionality and visual consistency with the rest of the platform. 

- Are there any obstacles in the way?

Ensuring uploaded files are properly handled and served via Django during development and deployment, managing version control with collaborators and preventing merge conflicts and coordinating between frontend changes and backend logic for displaying uploaded documents correctly.

**Juan Pablo Corena**
- What did you do last week?

- What are you going to do this week?

- Are there any obstacles in the way?


**Thomas Buitrago**
- What did you do last week?

  I improved the MedReminders style form, creating a calendar to pick the start and end date of each reminder. Also a trash can sign next to each reminder created, to delete the reminder whenever the user wants to.

- What are you going to do this week?

  I am planning to research the Mailgun API to connect the app with the user email address to send them notifications about their reminders via email.

- Are there any obstacles in the way?

  Finding a free API to for email messaging was kind of tough, but besides that everything is running well for now.

**Kevin Emmanuel Pabon**
- What did you do last week?
Improve the style and connect the documents in the reminder section with the confirmation section to make the process faster and easier for the patient.

- What are you going to do this week?

I will Fix bugs in the frontend between the two sections of the documents, improve the styles of colors, buttons, and the frontend in general, and connect my local development with the overall project and the progress of my colleagues.

- Are there any obstacles in the way?
Connect my local development with the overall project because the frontend advances dont show. 
---




### 4.3. Retrospective
After completing the sprint, the team conducted a retrospective to evaluate the development process, identify strengths, and highlight areas for improvement.

| **Category**    | **Details**                                                                                   |
|-----------------|-----------------------------------------------------------------------------------------------|
| **Keep Doing**  | - Maintaining clear UI/UX standards, including consistent language (Spanish).<br> - Implementing user-focused features such as authentication and personalized views.<br> - Using GitHub for version control and task tracking. |
| **Start Doing** | - Improve team communication and coordination to ensure all members contribute effectively.<br> - Establish regular sync meetings to monitor progress and address issues early.<br> - Define clearer responsibilities to avoid last-minute integrations. |
| **Stop Doing**  | - Avoid inconsistent coding practices across modules.<br> - Stop pushing unreviewed code directly to the main branch.<br> - Prevent delays caused by lack of clear task ownership. |

---

**Summary**
This sprint highlighted the importance of maintaining a consistent user interface, focusing on user-centric features like authentication and personalized views. However, challenges in coordination emphasized the need for better communication and structured collaboration moving forward.




## 5. Format for Acceptance and Usability 

### Purpose
This section evaluates whether the VitalIA application meets the functional requirements (acceptance) and provides a user-friendly experience (usability) for its intended users.

---

### General Information

| Item                 | Description                            |
|----------------------|----------------------------------------|
| **Application Name** | VitalIA                                |
| **Version**          | 1.0                                    |
| **Date**             | 2025-04-25                             |
| **Evaluator(s)**     | Juan Pablo Corena (Product Owner),     |
|                      | Thomas Buitrago Uribe (Scrum Master),  | 
|                      | Isabella Idarraga (Devolopment Team),  | 
|                      | Valentina Castro (Development Team),   | 
|                      | Kevin Pavón (Development Team)         | 
| **Participants**     | [e.g. Patients, Doctors, Testers]      |

---

### Acceptance Criteria Checklist

| Requirement                                  | Met? (Yes/No) | Comments                        |
|---------------------------------------------|---------------|----------------------------------|
| Users can create medication reminders       | Yes           | Works with test data             |
| Reminders are shown in a table              | Yes           | Clear display                    |
| Days of the week selection for reminders    | Yes           | Simple UI                        |
| Uploading medical documents                 | Yes           | Still under development          |
| Sends email reminders via Mailgun           | No            | Missing the integration          |
| Supports anonymous users                    | No            | Login required                   |
| Users can register and login             | Yes           | User authentication fully implemented   |
| Users can view their scheduled appointments | Yes        | Displays user-specific appointments     |
| Interface available in Spanish           | Yes           | Navigation and key elements translated  |
| Navbar improved for consistent UI           | Partial       | Unified style, but still adjusting across pages |

---

### Usability Evaluation (Nielsen’s Heuristics)

| Heuristic                                  | Rating (1–5) | Comments                                 |
|--------------------------------------------|--------------|-------------------------------------------|
| Visibility of system status                | 4            | Feedback is clear after actions          |
| Match between system and real world        | 5            | Uses health-related and familiar terms   |
| User control and freedom                   | 5            | Users can delete and undo their reminders|
| Consistency and standards                  | 4            | Bootstrap UI is consistent               |
| Error prevention                           | 3            | No confirmation dialogs yet              |
| Recognition rather than recall             | 4            | UI elements guide the user               |
| Flexibility and efficiency of use          | 3            | Manual input; lacks shortcuts            |
| Aesthetic and minimalist design            | 5            | Clean and user-friendly                  |
| Help users recognize, diagnose, recover    | 2            | Errors are not clearly explained         |
| Help and documentation                     | 3            | Minimal tooltips and documentation       |

---

### User Feedback Summary

| User Type  | Feedback                                                                 |
|------------|--------------------------------------------------------------------------|
| Patient A  | “Very easy to use. I liked the reminder table.”                         |
| Patient B  | “It would be helpful if I could edit a reminder without deleting it.”   |
| Doctor     | “It would be nice to link reminders with prescriptions automatically.”  |

---

### Recommendations for Improvement

- Add **edit** and **undo** functionalities for reminders.
- Improve **error messages** with plain-language explanations.
- Add **confirmation pop-ups** for deletions.
- Include **tooltips** or a help section for new users.
- Include the integration with **Mailgun** for reminders via email.

---

### Final Acceptance Decision

> **Decision:**  
> The application is **accepted with minor usability improvements recommended**. It is not ready yet for pilot testing with patients under supervision and continuous usability feedback until the recomendations are developed and included into the application.

---

*Last updated: 2025-04-25*

