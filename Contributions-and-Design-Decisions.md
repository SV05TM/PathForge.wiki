# Overview
The PathForge project uses several technologies and tools to develop our academic and career advising web application.

## Contributions
* Karby: Worked on the frontend display including UI design choices. (Files: progress.html, transcript.html, index.html, mystudenthub.html)
* Anirudth: Worked on javascript implementation including saving the profile and working on backend logic. (Files: script.js (100%), server.js (50%))
* Kaushal: Worked on database creation and javscript for the progress functionality. (Files: computer_science.sql, progress.js)
* Saul: Worked on transcript APIs and backend implementation. (Files: app.js (50%), server.js (50%)
* David: Worked on transcript implementation including the design of the size of the file upload. (Files: app.js (50%), transcript logic)

## Kaushal


1 - 
<img width="524" height="432" alt="IMG_2228" src="https://github.com/user-attachments/assets/d06249ec-8b66-4fd8-b69e-3de4d2ecb4ea" />

Description: The basic relationship for this detailed conceptial class diagram is that the student is able to give courses that they
have completed, and they can also view their degree progress which is made up of the courses they have taken. These are the three main objects
that connect out initial MVP together, and it is seen through my implemntation of the database which holds courses and, I also implemnted the progress.js which holds student and progress information.


2 - 
<img width="524" height="432" alt="IMG_2229" src="https://github.com/user-attachments/assets/75534716-a037-42f9-afd6-4c31a0ce43ec" />

Description: This conceptial class diagram is a simpler version of the detailed class diagram as it does not have the relationship links, nor does it have the specific attributed of the object, but it works the same way as it connects degree progression and courses to the student, and i implemented this through the database and progress.js.


3 - 
<img width="524" height="432" alt="IMG_2230" src="https://github.com/user-attachments/assets/ca359d15-345e-42ff-8540-90e0aff15bee" />
Description: This is a more broad sequence diagram that illustrates the architecture of the User and how they communicate with the three layers of
UI, business logic, and Database. The diagram shows how the students profile is saved as a JSON, and that information is used by the backend
to match courses with the database, and the returned information is used to update the degree progress. These are shown in my implementation of the
database and my frontend code where progress.js recieves information from the backend and sends functionality to the frontend. 


4 - 
<img width="524" height="432" alt="IMG_2231" src="https://github.com/user-attachments/assets/87566ed1-5ab4-44f6-b2dd-d8da4ce69f56" />
Description: This is a more detailed sequence diagram that illustrates much of the same as the broad one, but it goes more in detail about
which files hold which functions and it shows the development of the information in JSON format, and where key functionalities are taking place. Once again, these are shown in my implementation of the database and frontend.




# David

1 - ****Class Module Diagram****


<img width="502" height="142" alt="Transcript Upload — Class_Module Diagram drawio" src="https://github.com/user-attachments/assets/f9a23922-4a47-444f-a90d-778c29e1143b" />



2 - **Sequence Diagram**






<img width="627" height="542" alt="Transcript_Upload_Sequence_Diagram drawio" src="https://github.com/user-attachments/assets/217224fd-3a4d-4584-8232-a8c5af6b18a3" />





3 - **Change Selected Transcript**




<img width="627" height="542" alt="Change Selected Transcript drawio" src="https://github.com/user-attachments/assets/b57e6a10-76f5-4ddf-a02f-eed61fc6c24d" />





4 - **New Transcript Validation Activity Diagram**




<img width="592" height="775" alt="newTranscript_PDF_Validation_Activity_Diagram drawio" src="https://github.com/user-attachments/assets/c08fadc3-daf1-43cf-a811-9d5cc14b81db" />


## Saul — Transcript Upload Backend and API Integration

I implemented `POST /api/transcripts` in `PathForge/backend/app.js` and connected it to the transcript frontend that David mostly wrote. The endpoint receives PDF bytes, enforces a 10 MB limit, checks the PDF header, and saves the file locally under a generated ID. I added `uploads/` to `.gitignore` and verified that an uploaded PDF appeared in that folder.

I also matched the MyStudentHub form and backend on `POST /api/profile` and updated the form to check the server response before opening the progress page.

### 1 — Conceptual Class Diagram

```mermaid
classDiagram
    class Student
    class TranscriptPDF
    class StoredTranscript

    Student --> TranscriptPDF : selects for upload
    TranscriptPDF --> StoredTranscript : saved if accepted
```

**Description:** A student selects a PDF. If the server accepts and saves it, the browser receives an upload ID. The stored transcript is a file on disk, not a MySQL record. It is not linked to a student profile.

### 2 — Detailed Module Diagram

```mermaid
flowchart LR
    Page["transcript.html"] --> Client["transcript.js"]
    Client -->|"Send PDF bytes"| API["POST /api/transcripts"]
    API -->|"Save PDF using generated ID"| Disk["uploads/"]
```

**Description:** David wrote most of the form and client-side script. My integration changes send the selected PDF directly to Express. The route in `app.js` uses `express.raw()` to read the bytes and enforce the upload limit without a separate upload library.

### 3 — Successful Upload Sequence Diagram

```mermaid
sequenceDiagram
    actor Student
    participant UI as transcript.js
    participant API as Express upload route
    participant Disk as Local file storage

    Student->>UI: Select PDF and submit
    UI->>UI: Validate the selected file
    UI->>API: POST PDF bytes
    API->>API: Check size and PDF header
    API->>Disk: Save PDF under generated ID
    Disk-->>API: File write completes
    API-->>UI: 201 Created with upload ID
    UI-->>Student: Show success and reset selection
```

**Description:** The backend returns success only after the file is written. The browser checks that the response contains an upload ID before showing the success message.

### 4 — Server Rejects an Invalid PDF

```mermaid
sequenceDiagram
    participant Browser as Browser
    participant Server as Express upload route

    Browser->>Server: Send selected file
    Server->>Server: Check for the PDF header
    Server-->>Browser: Return 400 Bad Request
    Note over Browser: Show the upload error
```

**Description:** If the file doesn’t start with the expected PDF header, Express returns `400 Bad Request` without saving it. The browser shows the error. David’s frontend validation happens before this request and is covered in his diagram.

### Team Credits

- **Karby** — Frontend layout and UI design.
- **Anirudh** — Student profile JavaScript and backend logic.
- **Kaushal** — MySQL course catalog and degree-progress display.
- **David** — Most of the transcript HTML and JavaScript, including file selection and browser validation.
- **Saul** — Transcript upload endpoint, frontend-to-backend integration, and profile API connection.

**MVP scope:** Transcript upload saves the PDF locally. It does not extract courses or update degree progress. Progress is calculated separately from courses entered manually.

### Profile Validation and SQL Setup

I made **Completed Courses** required on MyStudentHub and added server-side validation to reject blank or comma-only entries. The backend standardizes course codes and removes duplicates before looking them up in MySQL. If none of the courses match, the form displays an error below the field and keeps the student's entries.

When some courses match, the API calculates progress from the recognized courses and returns the unmatched codes in `unknownCourses`. The progress page does not display those codes yet.

I also fixed a missing semicolon in Kaushal's existing course catalog SQL file so it can be imported on a fresh setup. I did not create the catalog or the original profile form. Anirudh worked on the original profile JavaScript, and my changes added API validation and inline error handling.

**Implementation commits**

- [Transcript upload and profile API integration (`f96f850`)](https://github.com/SV05TM/PathForge/commit/f96f850)
- [Completed-course validation and inline errors (`1b871ab`)](https://github.com/SV05TM/PathForge/commit/1b871ab)
## Karby — Frontend Layout and UI Design

Karby worked on how the pages are organized and presented. These diagrams focus on page structure and navigation, not the JavaScript that submits forms, calculates progress, or uploads files.

### 1 — PathForge Site Map

```mermaid
flowchart TD
    Nav["Shared navigation"]
    Nav --> Hub["MyStudentHub"]
    Nav --> Upload["Upload Transcript"]
    Nav --> Progress["View Degree Progress"]
    Nav -.-> Catalog["Course Catalog placeholder"]
```

**Description:** The navigation gives students direct access to the three MyStudentHub pages. Course Catalog is shown as a placeholder because its link does not open a catalog page in this version.

### 2 — Shared Page Layout

```mermaid
flowchart TD
    Page["PathForge page"]
    Page --> Header["Header"]
    Page --> Main["Main content area"]
    Header --> Brand["PathForge name or logo"]
    Header --> Nav["Navigation links"]
    Main --> Intro["Heading and introductory text"]
    Main --> Feature["Page-specific form or progress display"]
```

**Description:** The pages use a shared header and navigation pattern. The main content changes depending on whether the student is entering profile information, selecting a transcript, or viewing progress.

### 3 — MyStudentHub Form Layout

```mermaid
flowchart TD
    Form["Create Your Student Profile"]
    Form --> Academic["Academic information"]
    Form --> Career["Career information"]
    Form --> Submit["Create Profile button"]
    Academic --> Credits["Credits Earned"]
    Academic --> Courses["Completed Courses"]
    Career --> Interest["Career Interest"]
    Career --> Skills["Skills"]
```

**Description:** The form groups the fields students see before submitting. This diagram documents the layout. Collecting the values and sending them to the API are handled separately in `script.js`.

### 4 — Student Navigation Flow

```mermaid
stateDiagram-v2
    state "Home page" as Home
    state "MyStudentHub" as Hub
    state "Transcript page" as Transcript
    state "Degree progress page" as Progress

    Home --> Hub: Open MyStudentHub
    Hub --> Transcript: Click Upload Transcript
    Hub --> Progress: Click View Degree Progress
    Transcript --> Hub: Click MyStudentHub
    Progress --> Hub: Click MyStudentHub
```

**Description:** This shows common paths through the site. Each arrow represents a navigation link, not an API call or a requirement to visit the pages in that order.

**Related files:** `index.html`, `mystudenthub.html`, `progress.html`, and `transcript.html`

---

## Anirudh — Student Profile JavaScript and Backend Setup

Anirudh worked on collecting and saving student profile information in the browser and contributed to the backend setup. These diagrams show his work in the context of the current implementation, including Saul’s later API integration changes.

### 1 — Student Profile Data Model

```mermaid
classDiagram
    class StudentProfile {
        credits
        courses
        career
        skills
    }
    class MyStudentHubForm
    class LocalStorage

    MyStudentHubForm --> StudentProfile : supplies values
    LocalStorage --> StudentProfile : stores a browser copy
```

**Description:** The profile object groups the four values collected from the form. It represents JavaScript data, not a class declared in the code or a record saved in MySQL.

### 2 — Where the Profile Data Goes

```mermaid
flowchart TD
    Form["MyStudentHub form"] --> Script["script.js builds the profile object"]
    Script --> API["POST /api/profile"]
    API --> Result["Successful response with degree progress"]
    Result --> Profile["Save the profile in localStorage"]
    Result --> Progress["Save the progress result in sessionStorage"]
```

**Description:** Anirudh worked on collecting and storing the profile. The current flow also sends the profile as JSON and checks the response before saving either value. The profile and the progress result are stored separately.

### 3 — Form Submission Outcomes

```mermaid
flowchart TD
    Submit["Submit profile"] --> Request["Send profile JSON"]
    Request --> Check{"Successful response with progress?"}
    Check -->|Yes| Save["Save profile and progress"]
    Save --> Open["Open progress.html"]
    Check -->|No| Error["Show an inline error and stay on the form"]
```

**Description:** The form opens the progress page only after it receives a successful response containing progress. The API response checks and inline error handling reflect Saul’s later updates to the shared profile script.

### 4 — Backend Startup Sequence

```mermaid
sequenceDiagram
    participant App as app.js
    participant Config as server.js
    participant DB as MySQL

    App->>Config: Import the database module
    Config->>Config: Load environment settings and create a pool
    Config->>DB: Query the computer_science table
    DB-->>Config: Return course catalog rows
    Config-->>App: Export the connection pool
    App->>App: Start listening for requests
```

**Description:** The startup query checks that the backend can read the existing course catalog before Express starts listening. It does not create the catalog or save student profiles.

**Related files:** `script.js`, `server.js`, and `app.js`