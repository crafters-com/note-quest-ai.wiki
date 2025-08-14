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
## System Constraints and Considerations

#### a) Regulatory Policies
- Compliance with the **Habeas Data Law** and other Colombian regulations on personal data protection.
- Not applicable to regulated environments such as the health or financial sectors.

#### b) Hardware Limitations
- Requires a stable internet connection.
- Works on devices with at least **1 GB of RAM** and an updated web browser.

#### c) Interfaces to Other Applications
- Integrations limited to previously defined external services such as OCR.
- Future integrations planned with educational platforms (LMS).

#### d) Parallel Operation
- Supports simultaneous use by multiple users.
- Very high numbers of concurrent connections may slow down the system.

#### e) Audit Functions
- Includes basic user activity logging.
- No advanced auditing module implemented.

#### f) Control Functions
- Access control via **username and password authentication**, managed by the backend.

#### g) Signal Handshake Protocols
- All communication via **HTTPS**.
- No other signal handshake protocols are used.

#### h) Quality Requirements
- Goal: operate 24/7 with high uptime.
- Availability dependent on hosting service performance.

#### i) Criticality of the Application
- Intended for **academic use**.
- Not critical for security or emergency operations.

#### j) Safety and Security Considerations
- Passwords stored using encryption.
- Basic protection against common attacks (CSRF, XSS, SQL injection).

#### k) Physical/Mental Considerations
- Target audience: students aged **14 to 24** with basic computer literacy.
- Not fully adapted for people with disabilities, but follows basic accessibility principles.

# 2. References

The SRS should contain additional supporting information including:

**a) Sample input/output formats, descriptions of cost analysis studies, or results of user surveys;**

* **Ejemplo de Formato de Entrada (API Request):** Estructura JSON para la creación de una nota nueva.
    ```json
    {
      "userId": "12345-ABC",
      "title": "Resumen Capítulo 4 - IA",
      "content": "La IA generativa se basa en modelos de transformadores para predecir la siguiente palabra en una secuencia..."
    }
    ```
* **Ejemplo de Formato de Salida (API Response):** Respuesta JSON tras una autenticación exitosa.
    ```json
    {
      "status": "success",
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "user": {
        "id": "12345-ABC",
        "name": "Ana García",
        "score": 1250
      }
    }
    ```
* **Resultados de Encuestas a Usuarios:** Un resumen de los hallazgos clave de la investigación de mercado. "Una encuesta realizada a 50 estudiantes universitarios en Medellín (julio de 2025) reveló que el 85% considera que la 'generación automática de cuestionarios' es una herramienta de alto valor para la preparación de exámenes".

**b) Supporting or background information that can help the readers of the SRS;**

* **Contexto del Negocio:** Este proyecto, `note-quest-ai`, es la iniciativa estratégica principal de la compañía para entrar en el mercado EdTech de Latinoamérica. El objetivo es lograr 10,000 usuarios activos en los primeros 12 meses tras el lanzamiento, previsto para el Q2 de 2026.
* **Glosario de Términos:**
    * **Tiempo de Estudio Activo:** Tiempo medido en que el usuario interactúa con una nota (escribiendo o haciendo scroll), excluyendo periodos de inactividad de más de 10 minutos.
    * **Gamificación:** Uso de mecánicas de juego (puntos, logros, niveles) para incrementar la motivación intrínseca y la retención del usuario en la plataforma.
* **Asunciones y Dependencias:**
    * **Asunción:** Se asume que los usuarios tendrán una conexión a internet estable y de banda ancha, necesaria para el correcto funcionamiento de las características de IA.
    * **Dependencia:** El rendimiento y costo de la funcionalidad de enriquecimiento de notas dependen de la disponibilidad y políticas de precios de la API de OpenAI (modelo GPT-4o o superior).

**c) A description of the problems to be solved by the software;**

* **Declaración del Problema:** Los estudiantes universitarios en Colombia y Latinoamérica frecuentemente utilizan un conjunto de herramientas digitales fragmentadas para sus estudios (ej. un procesador de texto para notas, aplicaciones móviles para tarjetas de memoria, y métodos manuales para autoevaluarse). Este ecosistema desconectado resulta en una pérdida de tiempo significativa, dificulta la consolidación del conocimiento y no proporciona métricas tangibles sobre el esfuerzo o la efectividad del estudio. `note-quest-ai` busca unificar estas actividades en una sola plataforma inteligente.
* **User Persona Principal:**
    * **Nombre:** Santiago "Santi" Restrepo.
    * **Perfil:** Estudiante de 3er semestre de Ingeniería de Sistemas en la Universidad EAFIT.
    * **Problema:** Santi se siente abrumado por la cantidad de material técnico que debe aprender. Pasa horas creando resúmenes y cuestionarios a mano, un proceso que siente ineficiente. Desea una forma de transformar rápidamente sus apuntes de clase en herramientas de estudio activas para poder "hackear" su proceso de aprendizaje y medir su progreso.

**d) Special packaging instructions for the code and the media to meet security, export, initial loading, or other requirements.**

* **Instrucciones de Seguridad y Empaquetado:**
    1.  La aplicación de backend deberá ser empaquetada como una imagen de Docker multi-arquitectura (amd64/arm64) y distribuida a través del registro privado de la compañía en AWS Elastic Container Registry (ECR).
    2.  Todas las credenciales, llaves de API y secretos de configuración **no deben** estar en el código fuente. Serán gestionados a través de AWS Secrets Manager e inyectados en el entorno de ejecución.
* **Carga Inicial de Datos (Database Seeding):**
    * En el primer despliegue en un entorno nuevo, se deberá ejecutar un script de "seeding" que popule la base de datos con información inicial indispensable, incluyendo: (1) los tipos de preguntas por defecto ("Opción Múltiple", "Verdadero / Falso") y (2) la tabla de niveles y puntos para el sistema de gamificación.

***
The SRS should explicitly state whether or not these information items are to be considered part of the requirements.

> **Declaración de Relevancia:** La información contenida en esta sección #2 se proporciona únicamente como material de apoyo y contexto. No debe considerarse parte de los requisitos formales y obligatorios del sistema, a menos que se haga referencia explícita a ella en las secciones 3 (Requisitos Funcionales) o 4 (Requisitos No Funcionales) de este documento.

# 3. Specific requirements
Each requirement shall possess the following characteristics:
    • Necessary. The requirement defines an essential capability, characteristic, constraint, and/or quality factor. If it is removed or deleted, a deficiency will exist, which cannot be fulfilled by other capabilities of the product or process.
    • Implementation Free. The requirement, while addressing what is necessary and sufficient in the system, avoids placing unnecessary constraints on the architectural design. The objective is to be implementation independent. The requirement states what is required, not how the requirement should be met.
    • Unambiguous. The requirement is stated in such a way so that it can be interpreted in only one way. The requirement is stated simply and is easy to understand. 
    • Consistent. The requirement is free of conflicts with other requirements. 
    • Complete. The stated requirement needs no further amplification because it is measurable and sufficiently describes the capability and characteristics to meet the stakeholder's need. 
    • Singular. The requirement statement includes only one requirement with no use of conjunctions. 
    • Feasible. The requirement is technically achievable, does not require major technological advances, and fits within system constraints (e.g., cost, schedule, technical, legal, regulatory) with acceptable risk. 
    • Traceable. The requirement is upwards traceable to specific documented stakeholder statement(s) of need, higher tier requirement, or other source (e.g., a trade or design study). The requirement is also downwards traceable to the specific requirements in the lower tier requirements specification or other system definition artefacts. That is, all parent-child relationships for the requirement are identified in tracing such that the requirement traces to its source and implementation. 
    • Verifiable. The requirement has the means to prove that the system satisfies the specified requirement. Evidence may be collected that proves that the system can satisfy the specified requirement. Verifiability is enhanced when the requirement is measurable.

Requirements should state 'what' is needed, not 'how'. Vague and general terms shall be avoided. They result in requirements that are often difficult or even impossible to verify or may allow for multiple interpretations. The following are types of unbounded or ambiguous terms: 
    • Superlatives (such as 'best', 'most') 
    • Subjective language (such as 'user friendly', 'easy to use', 'cost effective') 
    • Vague pronouns (such as 'it', 'this', 'that') 
    • Ambiguous adverbs and adjectives (such as 'almost always', 'significant', 'minimal') 
    • Open-ended, non-verifiable terms (such as 'provide support', 'but not limited to', 'as a minimum')
    • Comparative phrases (such as 'better than', 'higher quality')
    • Loopholes (such as 'if possible', 'as appropriate', 'as applicable') 
    • Negative statements (such as statements of system capability not to be provided)


To describe each requirement, you should use the requirements writing template presented in section 5 Proposing a new requirements specification template (see: Towards a new template for the specification of requirements in semi-structured natural language or https://www.researchgate.net/publication/339396006_Towards_a_new_template_for_the_specification_of_requirements_in_semi-structured_natural_language).

 
Identify each requirement with a unique code. For example, FR01 (for functional requirements), PR02 (for performance requirements), UR03 (for usability requirements) ...


Develop the following subsections.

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
