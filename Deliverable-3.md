# 1. Architecture & Data

## 1.1. Deployment Diagram

![deployment diagram](https://github.com/user-attachments/assets/4838ee18-8972-4327-b13a-1533993333d2)

## 1.2. Component Diagram
<img width="1600" height="729" alt="image" src="https://github.com/user-attachments/assets/0458a88d-8398-4fd6-b9c1-ebb334bd8ece" />

### **Architectural overview**

We use an MVC architecture where each component is, for the most part, directly mapped to a Django "app".

### **Module Descriptions**

* **Accounts**: Handles user registration, login, logout, and session authentication.

* **Notes**: Manages the creation, editing, and viewing of notes, including the integration of AI-generated summaries.

* **Files**: Handles file uploads, validation, listing, and secure storage associated with user notes.

* **Processing**: Processes uploaded content with AI, generating summaries and tags from text or files.

* **Quiz**: Manages quiz configuration, generation, scoring, and review.

* **Study-Timer**: Tracks and records study sessions, automatically starting, pausing, and saving user activity time.

* **Friendships**: Handles sending, accepting, and declining friend requests, displaying friends lists, and enabling note sharing between friends.


## 1.3. Data Model
![WhatsApp Image 2025-10-20 at 00 05 21_d6a9dfbb](https://github.com/user-attachments/assets/81ea7f0e-666c-4696-88f5-b6e147922760)

### **What Changed**

* Added the complete Quiz model, including questions, options, attempts, and user answers.
* Included quiz configuration fields (number of questions and type).
* Created a bridge table (QuizSource) to link quizzes with multiple notes, files, or local uploads.
* Linked AIRequest and AIResult with Note/File for content processing and summarization.
* Added a relation between StudySession and Note, with optional activity log support.
* Added new file storage fields and .docx format support.
---

# 2. Corporate Image

### Logo

![logo](https://github.com/crafters-com/note-quest-ai/blob/main/frontend/src/assets/icons/logo.svg)

### Slogan

Now you will note the difference

### Color Palette

| Name | Hex Code | Preview |
|------|-----------|----------|
| Primary | `#095256` | ![#095256](https://placehold.co/25x25/095256/095256.png) |
| Secondary | `#F9DA58` | ![#F9DA58](https://placehold.co/25x25/F9DA58/F9DA58.png) |
| Gray-100 | `#E9F1F7` | ![#E9F1F7](https://placehold.co/25x25/E9F1F7/E9F1F7.png) |
| Gray-300 | `#DBD8CB` | ![#DBD8CB](https://placehold.co/25x25/DBD8CB/DBD8CB.png) |
| Gray-500 | `#B7B8BA` | ![#B7B8BA](https://placehold.co/25x25/B7B8BA/B7B8BA.png) |
| Dark | `#1B1725` | ![#1B1725](https://placehold.co/25x25/1B1725/1B1725.png) |

### Evidence 

<img width="1856" height="991" alt="Captura de pantalla 2025-10-19 225118" src="https://github.com/user-attachments/assets/46a14518-9267-4dc7-947b-8f63d276ffa0" />

<img width="1838" height="984" alt="Captura de pantalla 2025-10-19 225130" src="https://github.com/user-attachments/assets/ea07b209-9749-447f-8542-7e69aafacf16" />

---

# 3. Repository
[Repository](https://github.com/crafters-com/note-quest-ai)

---

# 4. Video

[Video](https://www.youtube.com/watch?v=SqZbe9vKuB8)

---

# 5. Project Management

## 5.1. Backlog
[Backlog](https://github.com/orgs/crafters-com/projects/1/views/3)

## 5.2. Weekly Meetings
[Weekly Meetings](https://github.com/crafters-com/note-quest-ai/wiki/Weekly-Meetings)

## 5.3. Retrospective
[Retrospective](https://github.com/crafters-com/note-quest-ai/wiki/Retrospective)
