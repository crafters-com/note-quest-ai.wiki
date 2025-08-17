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

**a) Sample input/output formats, descriptions of cost analysis studies, or results of user surveys;**

* **Example Input Format (API Request):** JSON structure for creating a new note.
    ```json
    {
      "userId": "12345-ABC",
      "title": "Chapter 4 Summary - AI",
      "content": "Generative AI is based on transformer models to predict the next word in a sequence..."
    }
    ```
* **Example Output Format (API Response):** JSON response after a successful authentication.
    ```json
    {
      "status": "success",
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "user": {
        "id": "12345-ABC",
        "name": "Ana Garcia",
        "score": 1250
      }
    }
    ```
* **User Survey Results:** A summary of key findings from market research. "A survey of 50 university students in Medellin (July 2025) revealed that 85% consider 'automatic quiz generation' a high-value feature for exam preparation."

**b) Supporting or background information that can help the readers of the SRS;**

* **Business Context:** This project, `note-quest-ai`, is the company's main strategic initiative to enter the Latin American EdTech market. The objective is to achieve 10,000 active users within the first 12 months after the launch, planned for Q2 2026.
* **Glossary of Terms:**
    * **Active Study Time:** Measured time during which a user interacts with a note (typing or scrolling), excluding periods of inactivity exceeding 10 minutes.
    * **Gamification:** The use of game mechanics (points, achievements, levels) to increase intrinsic motivation and user retention on the platform.
* **Assumptions and Dependencies:**
    * **Assumption:** It is assumed that users will have a stable, broadband internet connection, which is necessary for the proper functioning of the AI features.
    * **Dependency:** The performance and cost of the note enrichment functionality depend on the availability and pricing policies of the OpenAI API (GPT-4o model or higher).

**c) A description of the problems to be solved by the software;**

* **Problem Statement:** University students in Colombia and Latin America frequently use a fragmented set of digital tools for their studies (e.g., a word processor for notes, mobile apps for flashcards, and manual methods for self-assessment). This disconnected ecosystem results in significant time loss, hinders knowledge consolidation, and fails to provide tangible metrics on study effort or effectiveness. `note-quest-ai` aims to unify these activities into a single, intelligent platform.
* **Primary User Persona:**
    * **Name:** Santiago "Santi" Restrepo.
    * **Profile:** 3rd-semester Systems Engineering student at EAFIT University.
    * **Problem:** Santi feels overwhelmed by the amount of technical material he must learn. He spends hours creating summaries and quizzes by hand, a process he finds inefficient. He wants a way to quickly transform his class notes into active study tools to "hack" his learning process and measure his progress.

**d) Special packaging instructions for the code and the media to meet security, export, initial loading, or other requirements.**

* **Security and Packaging Instructions:**
    1.  The backend application must be packaged as a multi-architecture (amd64/arm64) Docker image and distributed via the company's private registry on AWS Elastic Container Registry (ECR).
    2.  All credentials, API keys, and configuration secrets **must not** be hardcoded in the source code. They will be managed via AWS Secrets Manager and injected into the runtime environment.
* **Initial Data Loading (Database Seeding):**
    * On the first deployment to a new environment, a "seeding" script must be executed to populate the database with essential initial data, including: (1) default question types for quizzes ("Multiple Choice," "True / False") and (2) the initial levels and points table for the gamification system.

***
The SRS should explicitly state whether or not these information items are to be considered part of the requirements.

> **Relevance Statement:** The information contained in this section #2 is provided for support and context only. It should not be considered part of the formal, mandatory requirements of the system unless explicitly referenced in sections 3 (Functional Requirements) or 4 (Non-Functional Requirements) of this document.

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
Specify the logical requirements for any information that is to be placed into a database, including: 
a) Types of information used by various functions; 
b) Frequency of use; 
c) Accessing capabilities; 
d) Data entities and their relationships; 
e) Integrity constraints; 
f) Data retention requirements. 

Each team must define at least 5 logical database requirements.

## 3.4. Constraints
A requirement that limits the options open to a designer of a solution by imposing immovable boundaries and limits (e.g., the system shall incorporate a legacy or provided system element, or certain data shall be maintained in an on-line repository). Specify constraints on the system design imposed by external standards, regulatory requirements, or project limitations.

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
