# 1. Architecture & Data

## 1.1. Deployment Diagram
[Improve your Deployment Diagram by considering the requirements of this sprint. This diagram illustrates the integration of various system elements, including software, hardware, and networks, to achieve the necessary functionality. Use draw.io, GenMyModel (or similar), ensuring strict adherence to the graphical notation standards of UML. For each node, detail the technologies to be used, including names and, if applicable, versions of those technologies. Indicate explicitly (with text or in the diagram itself) what changes were made (if any).]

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
[Improve your Relational Database Model (RDS). This diagram should be designed using GenMyModel and adhere to the graphical notation rules for RDSs. Indicate explicitly (with text or in the diagram itself) what changes were made (if any).]

---

# 2. Corporate Image
[Present the elements that determine the identity of your brand (project). Submit the Logo (it can be an isotype, logotype, logo, etc.), the Slogan, and the color palette. Add screenshots of the main interfaces of the product in which it is evident that the elements of your brand identity are already integrated].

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
