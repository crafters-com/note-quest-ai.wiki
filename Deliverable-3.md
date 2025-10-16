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

---

# 3. Repository
[Repository](https://github.com/crafters-com/note-quest-ai)

---

# 4. Video
[Add the link to the video, ensuring access (YouTube, Vimeo).]
* All members must appear at some point in the video.
* Length of the video: 00:04:00 to 00:05:00 minutes.

**Video structure:**
1.  **Pitch**, presented by ONE of the members [00:01:00 minute].
    * Team members
    * Project name
    * Problem
    * Solution
    * Where you are and where you want to go.
2.  **Brief explanation (but not reading) of the requirements addressed for this delivery** [00:01:00 minute].
3.  **Evidence of compliance with planned requirements for this iteration** [00:02:00 minutes].
4.  **Evidence of the Product Owner's and/or potential users' perceptions** [00:01:00 minutes].

---

# 5. Project Management

## 5.1. Backlog
[Backlog](https://github.com/orgs/crafters-com/projects/1/views/3)

## 5.2. Weekly Meetings
[Weekly Meetings](https://github.com/crafters-com/note-quest-ai/wiki/Weekly-Meetings)

## 5.3. Retrospective
[Retrospective](https://github.com/crafters-com/note-quest-ai/wiki/Retrospective)

---

# 6. Sprint Review
1.  Pitch from a single team member.
2.  Demo of functionality by members, they must be the most representative of the problem. Present the requirements developed for this Sprint, remembering that they must be those of greatest value to the final product.