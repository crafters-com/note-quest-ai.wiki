# Deliverable 4

## 1. Project Requirements
| **Requirement Identifier** | **Requirement Description** | **Developed (Yes / No)** | **Sprint** |
|-----------------------------|------------------------------|---------------------------|-------------|
| FR01 | The system shall provide an editor with the ability to create new note content. |Y |1 |
| FR02 | The system shall provide the user with the ability to modify the content of existing notes. |Y | 1|
| FR03 | The system shall provide a button with the ability to save the current note. | Y| 1|
| FR04 | The system shall provide an option with the ability to delete existing notes. | Y|1 |
| FR05 | The system shall be able to save a note if and only if the content is plain text. |Y | 1|
| FR06 | The system shall provide the user with the ability to upload files with the formats: `.txt`, `.pdf`, `.jpg`, and `.png`. |Y |3 |
| FR07 | The system shall validate an uploaded file if and only if the file format is one of the supported types (`.txt`, `.pdf`, `.jpg`, `.png`) and the file size is less than or equal to 10 MB. | Y|3 |
| FR08 | The system shall be able to store all the uploaded files towards a container associated with the user's ID. | Y| 3|
| FR09 | While a user is viewing a specific note, the system shall provide a list of all the files attached to it, showing the name and type for each file. |Y | 3|
| FR10 | After a file has been successfully uploaded to a note, the system shall display a "Process with AI" button. |Y |3 |
| FR11 | If the user clicks the "Process with AI" button, then the system shall initiate the analysis of the attached file's content. |Y | 3|
| FR12 | The system shall be able to process a file's content to generate a summary. The generated summary shall contain a minimum of 3 sentences and shall be appended to the end of the current note content. | Y| 3|
| FR13 | The system should be able to analyze a file's content to generate tags based on its key concepts. The system shall generate a minimum of 3 tags. | N| |
| FR14 | The system shall provide the user with the ability to select one or more existing notes or upload local files (`.txt`, `.pdf`, `.docx`) as the source for quiz generation. |Y |3|
| FR15 | Before generating a quiz, the system shall provide a configuration interface. |N | |
| FR16 | Within the configuration interface, the system shall provide the user with the ability to select the number of questions, from 1 to 5. |N | |
| FR17 | Within the configuration interface, the system shall provide the user with the ability to select the question type from "Multiple Choice" or "True / False". | N| |
| FR18 | If a user confirms the source selection and configuration, then the system shall be able to process the source content to generate a set of questions. Each question shall have corresponding answer options and shall contain a single correct answer. |Y | 3|
| FR19 | After a user completes a quiz, the system shall calculate and display the final score, expressed as a percentage and as a ratio (X/Y). | N| |
| FR20 | After a user completes a quiz, the system shall provide a summary indicating if each question was answered correctly or incorrectly. |Y |3 |
| FR21 | If a question was answered incorrectly, then the system shall display both the user's selected answer and the correct answer. |Y |3 |
| FR22 | If a user performs a first interaction (typing or scrolling) within a note's content, then the system should automatically start a study timer. |N | |
| FR23 | If the system detects 10 minutes of continuous user inactivity (no typing or scrolling) within a note, then the system should automatically pause the study timer. |N | |
| FR24 | If the study timer is paused and the system detects a new user interaction (typing or scrolling), then the system should automatically resume the timer. |N | |
| FR25 | If a user navigates away from or closes the note page, then the system should stop the timer and save the accumulated session time to the user's record. |N | |
| FR26 | The system shall provide a login interface. This interface shall contain an email field, a password field, and a "Log In" button. |Y|2 |
| FR27 | If a user submits credentials and they match a registered user's data, then the system shall authenticate the user's session and redirect them to their personal dashboard. |Y | 2|
| FR28 | If a user submits credentials and they do not match any registered user's data, then the system shall display a generic error message (e.g., "Invalid email or password"). |Y |2 |
| FR29 | The system should validate that the provided email has a valid email format before submission. | Y| 2|
| FR30 | The system shall provide the user with the ability to send a friend request to another registered user. | Y| 3|
| FR31 | The system shall provide the recipient with the ability to accept or decline incoming friend requests. |Y | 3|
| FR32 | The system shall provide the user with the ability to view their list of accepted friends. |Y |3 |
| FR33 | The system shall provide the user with the ability to share their notes with one or more friends, granting either “View” or “Edit” permission. |Y | 3|
| FR34 | The system shall provide the user with the ability to view their profile information (first_name, last_name, email, avatar, bio, university, location, career, academic_year). | Y|3 |
| FR35 | The system shall provide the user with the ability to edit their profile information from the UserProfilePage (enter edit mode when pressing Edit, persist changes when pressing Save). |Y |3 |
| FR36 | The system shall provide the user with the ability to see total notebooks and total notes (sum of notes in the user's notebooks) on the profile summary. | Y|2 |



---

## 2. System Design

### 2.1 Deployment View
![deployment diagram](https://github.com/user-attachments/assets/4838ee18-8972-4327-b13a-1533993333d2)


---

### 2.2 Implementation View
<img width="1600" height="729" alt="image" src="https://github.com/user-attachments/assets/0458a88d-8398-4fd6-b9c1-ebb334bd8ece" />


---

### 2.3 Data Model
![WhatsApp Image 2025-10-20 at 00 05 21_d6a9dfbb](https://github.com/user-attachments/assets/81ea7f0e-666c-4696-88f5-b6e147922760)

---

## 3. Usability Analysis

| Comment / Observation | Possible Improvement Action | Improvement Implementation (Yes / No) |
|------------------------|-----------------------------|---------------------------------------|
|     The app currently only allows uploading .md files, which limits the variety of content students can share.                   |   Enable support for additional file types (PDF, images, Word documents, etc.).                          |                   No                    |
| When no notes are created, users are unable to upload files.                       |         Allow file uploads even when no notes exist, by enabling a standalone upload option.                    |                     Yes                  |
| The Markdown editor does not support mathematical formatting.  |  Integrate math rendering tools such as KaTeX or MathJax for mathematical expressions.   |  No |

---

## 4. Repository

[Repository](https://github.com/crafters-com/note-quest-ai)

---

## 5. Video

Add the link to the video, ensuring access (YouTube, Vimeo).  
All members must appear at some point in the video.  
**Length:** Between 4 and 5 minutes.

### Video Structure
1. **Pitch** (presented by one member) — *1 minute*
   - Team members  
   - Project name  
   - Problem  
   - Solution  
2. **Application Demo** — *3 minutes*  
   - Highlight the most important functionalities  
3. **Product Owner / Users’ Perceptions** — *1 minute*

---

## 6. Project Management

### 6.1 Backlog
[Backlog](https://github.com/orgs/crafters-com/projects/1/views/3)

---

### 6.2 Weekly Meetings
[Weekly Meetings](https://github.com/crafters-com/note-quest-ai/wiki/Weekly-Meetings)


---

### 6.3 Retrospective
[Retrospective](https://github.com/crafters-com/note-quest-ai/wiki/Retrospective)

---

