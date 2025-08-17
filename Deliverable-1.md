# 1. Introduction
## 1.1. Product perspective

NoteQuest-AI is a standalone web-based application designed to assist students in creating, organizing, and enhancing study materials through AI and gamification. It is accessible from any device with internet access and a compatible web browser, and can operate independently without requiring integration into a larger enterprise system.

#### a) System Interfaces
- Compatible with the latest versions of Google Chrome, Mozilla Firefox, Microsoft Edge, and Safari.
- Operates on Windows, macOS, Linux, iOS, and Android.
- Communicates exclusively via secure HTTPS protocols.

#### b) User Interfaces
- Modern, responsive, and student-oriented graphical user interface (GUI).
- Organized by subjects, classes, and quizzes.
- Quick access to profile, privacy settings, password change, and logout.
- Designed for both desktop and mobile usability.

#### c) Hardware Interfaces
- No specialized hardware required.
- Runs on any device (PC, tablet, smartphone) with internet access and a compatible browser.

#### d) Software Interfaces
- Backend: Django framework with SQLite database for persistence.
- Frontend: React, HTML, and CSS.
- Planned integrations:
  - OCR service for digitizing handwritten notes.
  - AI service for generating quizzes, summaries, and study resources.
- File handling supports `.txt`, `.pdf`, `.jpg`, and `.png` formats.

#### e) Communications Interfaces
- All client-server communication is encrypted using HTTPS.
- Real-time responses for file processing and quiz generation.

#### f) Memory
- Estimated storage requirement: 1–2 GB for user data, notes, and uploaded files.
- Cloud-based storage associated with the user's ID.

#### g) Operations
- Operates 24/7 with scheduled maintenance and updates.
- Automatically adapts to the user's time zone.

#### h) Site Adaptation Requirements
- Primary language: Spanish, focused on Colombian users.
- Complies with local data protection regulations.
- Can be localized for other Spanish-speaking regions in future releases.


## 1.2. Product functions
The product will provide a digital platform for creating, organizing, and enhancing study notes through AI-powered tools and gamification. Users will be able to:

- **Create, edit, save, and delete notes** using a built-in text editor.
- **Upload and manage files** (.txt, .pdf, .jpg, .png) with validation and secure storage.
- **Process notes and files with AI** to generate summaries, key concepts, and tags.
- **Generate quizzes** from selected notes or uploaded files, with customizable question types and counts.
- **Track academic progress** through quiz scores, detailed feedback, and performance summaries.
- **Use a study timer** that starts, pauses, and resumes automatically based on user activity.
- **Authenticate securely** with a login system and user-specific dashboards.

These core functions aim to help students organize their learning materials, practice effectively, and stay motivated through interactive and personalized study experiences.

## 1.3. User characteristics
The product is designed for **students aged 14–24** (high school, pre-university, and university), who are **digital natives** with regular access to mobile and desktop devices.

- **Educational Level:** Secondary and higher education students managing academic content.
- **Technical Expertise:** Comfortable with common digital tools, file uploads, and text editing.
- **Experience:** Familiar with online study resources and gamified learning platforms.
- **Accessibility:** Should include features like screen reader support, adjustable fonts, and high-contrast modes.
- **Usability:** Simple, intuitive interface optimized for mobile and desktop, with quick navigation and engaging elements to maintain motivation.


## 1.4. Limitations
## General Description of Constraints

The development and operation of NoteQuest-AI are subject to several constraints that must be considered during design and implementation. The system must comply with applicable **regulatory policies** related to data protection and privacy, ensuring secure handling of students’ personal and academic information. It will not operate in regulated domains such as healthcare or finance.

From a **technical perspective**, the system requires only standard hardware, such as devices with a stable internet connection and at least basic memory capacity, but no specialized equipment. The platform will operate in parallel for multiple users; however, very high concurrency may affect performance. External integrations are limited to predefined services such as OCR for digitizing notes and, in future iterations, possible connections with learning management systems (LMS).

Basic **audit and control functions** will be included, such as user authentication, session management, and activity logging, but no advanced auditing modules are planned at this stage. Communication between client and server will rely solely on **secure HTTPS protocols**, without the use of low-level signal handshake mechanisms.

In terms of **quality and reliability**, the target is continuous 24/7 availability with minimal downtime, though overall uptime will depend on the hosting infrastructure. The application is considered of **moderate criticality**, since it supports academic processes but is not safety- or mission-critical. 

**Safety and security** considerations include encryption of sensitive data, protection against common web attacks (CSRF, XSS, SQL injection), and strong access controls. Finally, **user considerations** reflect the target group: students aged 14–24 with basic computer literacy. Accessibility principles, such as clear navigation, responsive design, and compatibility with screen readers, will be respected, though advanced disability support may be limited in the initial version.

# 2. References

This Software Requirements Specification (SRS) is supported by various reference materials that provide context and background for the **NoteQuest-AI** project. These include prior research on educational tools, preliminary studies of student needs, and best practices in the design of learning applications that incorporate artificial intelligence and gamification.

The document also references the main problem to be addressed: the difficulty students face in organizing and effectively using their notes with traditional study methods. The proposed solution aims to meet this need through an interactive and accessible platform.

From a technical perspective, examples of input and output formats are considered (e.g., plain text notes, PDF or image files, AI-generated summaries and quizzes), as well as validation mechanisms to ensure information security and consistency.

Finally, no special packaging, export, or distribution requirements are considered at this initial stage. All information included in this section is intended as **supporting and background material for the reader of the SRS** and is not to be regarded as part of the system’s mandatory requirements.


# 3. Specific requirements

## 3.1. Functions

| **FR ID** | **Functional Requirement** |
|-----------|-----------------------------|
| FR01  | The system shall provide an editor with the ability to create new note content. |
| FR02  | The system shall provide the user with the ability to modify the content of existing notes. |
| FR03  | The system shall provide a button with the ability to save the current note. |
| FR04  | The system shall provide an option with the ability to delete existing notes. |
| FR05  | The system shall be able to save a note if and only if the content is plain text. |
| FR06  | The system shall provide the user with the ability to upload files with the formats: `.txt`, `.pdf`, `.jpg`, and `.png`. |
| FR07  | The system shall validate an uploaded file if and only if the file format is one of the supported types (`.txt`, `.pdf`, `.jpg`, `.png`) and the file size is less than or equal to 10 MB. |
| FR08  | The system shall be able to store all the uploaded files towards a container associated with the user's ID. |
| FR09  | While a user is viewing a specific note, the system shall provide a list of all the files attached to it, showing the name and type for each file. |
| FR10 | After a file has been successfully uploaded to a note, the system shall display a "Process with AI" button. |
| FR11 | If the user clicks the "Process with AI" button, then the system shall initiate the analysis of the attached file's content. |
| FR12 | The system shall be able to process a file's content to generate a summary. The generated summary shall contain a minimum of 3 sentences and shall be appended to the end of the current note content. |
| FR13 | The system should be able to analyze a file's content to generate tags based on its key concepts. The system shall generate a minimum of 3 tags. |
| FR14 | The system shall provide the user with the ability to select one or more existing notes or upload local files (`.txt`, `.pdf`, `.docx`) as the source for quiz generation. |
| FR15 | Before generating a quiz, the system shall provide a configuration interface. |
| FR16 | Within the configuration interface, the system shall provide the user with the ability to select the number of questions, from 1 to 5. |
| FR17 | Within the configuration interface, the system shall provide the user with the ability to select the question type from "Multiple Choice" or "True / False". |
| FR18 | If a user confirms the source selection and configuration, then the system shall be able to process the source content to generate a set of questions. Each question shall have corresponding answer options and shall contain a single correct answer. |
| FR19 | After a user completes a quiz, the system shall calculate and display the final score, expressed as a percentage and as a ratio (X/Y). |
| FR20 | After a user completes a quiz, the system shall provide a summary indicating if each question was answered correctly or incorrectly. |
| FR21 | If a question was answered incorrectly, then the system shall display both the user's selected answer and the correct answer. |
| FR22 | If a user performs a first interaction (typing or scrolling) within a note's content, then the system should automatically start a study timer. |
| FR23 | If the system detects 10 minutes of continuous user inactivity (no typing or scrolling) within a note, then the system should automatically pause the study timer. |
| FR24 | If the study timer is paused and the system detects a new user interaction (typing or scrolling), then the system should automatically resume the timer. |
| FR25 | If a user navigates away from or closes the note page, then the system should stop the timer and save the accumulated session time to the user's record. |
| FR26 | The system shall provide a login interface. This interface shall contain an email field, a password field, and a "Log In" button. |
| FR27 | If a user submits credentials and they match a registered user's data, then the system shall authenticate the user's session and redirect them to their personal dashboard. |
| FR28 | If a user submits credentials and they do not match any registered user's data, then the system shall display a generic error message (e.g., "Invalid email or password"). |
| FR29 | The system should validate that the provided email has a valid email format before submission. |


## 3.2. Usability requirements

| Code | Usability Requirement |
|------|-----------------------|
| UR-01 | The system **shall** be fully functional in major modern web browsers (Chrome, Firefox, Edge, Safari) without requiring additional extensions or plugins. |
| UR-02 | The system **shall** provide a clean and consistent interface across all sections, using colors and typography with sufficient contrast to ensure readability. |
| UR-03 | The system **shall** allow the user to access the most frequently used functions (create note, edit, save, generate quizzes) directly from the main dashboard. |
| UR-04 | The system **shall** display clear feedback messages (success, error, or warning) within a maximum of **7 seconds** after the user performs an action. |
| UR-05 | The system **shall** allow the user to customize the arrangement of elements on their main dashboard to suit their study preferences. |

## 3.3. Logical database requirements

| **ID**  | **Requirement**                                                                 |
|---------|---------------------------------------------------------------------------------|
| **LDR1** | The database shall store users, notes, uploaded files, AI-generated resources, quiz results, and study sessions. |
| **LDR2** | Authentication data accessed at login; notes/files used frequently; quiz results after each completion; logs for analytics weekly/monthly. |
| **LDR3** | Support CRUD operations with role-based access; ensure users can only access their own data; secure queries for analytics. |
| **LDR4** | Entities and relationships: User–Notes–Files–AI Resources–Quizzes–Results–Study Sessions (1:M). |
| **LDR5** | Notes must always be linked to a valid user; files must meet validation rules; each quiz must contain at least one valid question. |


## 3.4. Constraints
## 3.4 Constraints

The design and implementation of **NoteQuest-AI** are subject to the following constraints:

- **Regulatory Compliance:** The system must comply with Colombian data protection regulations, such as the Habeas Data Law, ensuring secure handling of personal and academic information.  
- **Hardware Limitations:** The application shall run on standard devices (PCs, tablets, smartphones) with at least 1 GB of RAM and a stable internet connection. No specialized hardware is allowed.  
- **Software Stack:** The backend shall be developed using Django with SQLite (or a similar relational database), and the frontend shall be based on React, HTML, and CSS, as defined in the project scope.  
- **Integration Limitations:** External integrations are restricted to predefined services such as OCR for note digitization and a future connection to LMS platforms.  
- **Parallel Operation:** The system shall support multiple concurrent users; however, very high concurrency may impact performance due to hosting limitations.  
- **Security Protocols:** All communication between client and server shall be encrypted using HTTPS. No additional handshake protocols will be supported.  
- **Project Scope Limitations:** Advanced accessibility features and enterprise-grade audit modules will not be included in the initial version of the system.  


# 4. Video
Add the link to the video, ensuring access: YouTube, Vimeo. 
All members must appear in the video. 
Video length: minimum 5 minutes - maximum 7 minutes. 

Content of the video: 
    • Name of project or team. 
    • Problem / opportunity / need. 
    • Team members. 
    • Proposed solution (explain your value proposal).
    • Top 12 functional requirements (prioritization activity must be done first).
