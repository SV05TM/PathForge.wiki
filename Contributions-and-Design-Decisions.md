# Overview
The PathForge project uses several technologies and tools to develop our academic and career advising web application.

## Contributions
* Karby: Worked on the frontend display including UI design choices. (Files: progress.html, transcript.html, index.html, mystudenthub.html)
* Anirudth: Worked on javascript implementation including saving the profile and working on backend logic. (Files: script.js (100%), server.js (50%))
* Kaushal: Worked on database creation and javscript for the progress functionality. (Files: computer_science.sql, progress.js)
* Saul: Worked on transcript APIs and backend implementation. (Files: app.js, server.js (50%)
* David: Worked on transcript implementation including the design of the size of the file upload. (Files: )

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


## Saul Villatoro

I connected the MyStudentHub form to `POST /api/profile` and implemented the transcript upload endpoint at `POST /api/transcripts`. I also wired the transcript page to its upload script and added `uploads/` to `.gitignore` so uploaded documents are not committed. The four diagrams below show how the transcript upload works.

### 1 — Conceptual Class Diagram

```mermaid
classDiagram
    class Student
    class TranscriptPDF
    class SavedTranscript

    Student --> TranscriptPDF : selects for upload
    TranscriptPDF --> SavedTranscript : saved when accepted
```

**Description:** A student selects a PDF and submits it for upload. If the server accepts and saves the file, it returns a unique upload ID. `SavedTranscript` represents the PDF stored on disk. It is not a MySQL record, and the current implementation does not link it to a student profile.

**Related code:** `PathForge/frontend/transcript.js` and `PathForge/backend/app.js`

### 2 — Detailed Module Diagram

```mermaid
flowchart LR
    Page["transcript.html<br/>Upload form"] --> Client["transcript.js<br/>validateTranscript(file)<br/>showStatus(message)<br/>resetSelection()"]
    Client --> Route["app.js<br/>POST /api/transcripts<br/>express.raw()"]
    Route --> Storage["uploads/<br/>PDF named by generated ID"]
```

**Description:** The page loads `transcript.js` after the form. The script validates the selection, displays status messages, and sends the raw PDF bytes to Express. The route enforces a 10 MB request limit, checks that the file starts with `%PDF-`, and saves it under a generated ID. I used Express’s built-in raw-body middleware so the feature does not need a separate upload library.

**Related code:** `PathForge/frontend/transcript.html`, `PathForge/frontend/transcript.js`, and `PathForge/backend/app.js`

### 3 — Successful Transcript Upload Sequence Diagram

```mermaid
sequenceDiagram
    actor Student
    participant Browser as transcript.js
    participant API as Express upload route
    participant Disk as Local file storage

    Student->>Browser: Select PDF and click Upload Selected Transcript
    Browser->>Browser: Validate selected file
    Browser->>API: POST /api/transcripts with PDF bytes
    API->>API: Check size limit and PDF header
    API->>Disk: Save PDF under generated ID
    Disk-->>API: File write completes
    API-->>Browser: 201 Created with upload ID
    Browser-->>Student: Show success and reset file selection
```

**Description:** The server only reports success after the file is written. The browser checks that the response succeeded and contains an ID before showing **Transcript saved successfully!** I verified this flow by confirming that an uploaded PDF appeared in `uploads/`.

**Related code:** `PathForge/frontend/transcript.js` and `PathForge/backend/app.js`

### 4 — Rejected Transcript Upload Sequence Diagram

```mermaid
sequenceDiagram
    actor Student
    participant Browser as transcript.js
    participant API as Express upload route

    Student->>Browser: Select a file
    Browser->>Browser: Check file type, name, and size
    alt File fails browser validation
        Browser-->>Student: Show validation error without sending a request
    else File passes browser validation but has an invalid PDF header
        Student->>Browser: Click Upload Selected Transcript
        Browser->>API: POST /api/transcripts with file bytes
        API->>API: Reject invalid PDF header without saving
        API-->>Browser: 400 Bad Request with error message
        Browser-->>Student: Display upload error
    end
```

**Description:** The browser rejects unsupported, empty, or oversized files before upload. The server checks the file bytes independently because a `.pdf` filename alone does not establish that the file is a PDF. A file with an invalid header is rejected without being saved.

**Related code:** `PathForge/frontend/transcript.js` and `PathForge/backend/app.js`

**MVP scope:** Transcript upload stores PDFs locally. It does not extract courses, create a student profile from the file, or update degree progress. Degree progress is calculated separately from courses entered manually in MyStudentHub.

**Implementation commit:** [Connect profile API and add transcript PDF upload (`f96f850`)](https://github.com/SV05TM/PathForge/commit/f96f850)

**Peer review:** Pending. Add the reviewer’s name and a link to their approval here.