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


## Saul Villatoro — Transcript Upload Backend and API Integration

David Maravilla wrote most of the transcript page and client-side upload script in `PathForge/frontend/transcript.html` and `PathForge/frontend/transcript.js`. I implemented the Express upload endpoint in `PathForge/backend/app.js` and made the integration changes needed to connect David’s frontend to it. That included sending the PDF directly as `application/pdf` and handling the server’s response. I also added `uploads/` to `.gitignore` so uploaded files are not committed.

Separately, I aligned the MyStudentHub form and backend on `POST /api/profile` and updated the form to check the API response before saving the result in browser storage and opening the progress page.

The four diagrams below document how David’s frontend and my backend work together. They show the full upload flow, including parts I did not write.

### 1 — Conceptual Class Diagram

```mermaid
classDiagram
    class Student
    class TranscriptPDF
    class StoredTranscript

    Student --> TranscriptPDF : selects for upload
    TranscriptPDF --> StoredTranscript : becomes a stored file if accepted
```

**Description:** A student selects a PDF to upload. If the backend accepts and saves it, the system returns an upload ID. `StoredTranscript` represents a PDF stored on disk, not a MySQL record. The current implementation does not link the uploaded file to a student profile.

### 2 — Detailed Module Diagram

```mermaid
flowchart LR
    Page["transcript.html<br/>Upload form"] --> Client["transcript.js<br/>Validate selection and show status"]
    Client -->|"Raw PDF bytes"| Route["app.js<br/>POST /api/transcripts"]
    Route -->|"Write PDF using generated ID"| Storage["uploads/"]
```

**Description:** David’s frontend provides the upload form, file selection, client-side validation, and status messages. My integration changes connect that frontend to the Express endpoint. On the server, `express.raw()` reads the PDF bytes and enforces the 10 MB limit. The route checks the PDF header, generates an ID, and saves the file as `<id>.pdf` in `uploads/`. I used Express’s built-in middleware so the upload does not need a separate library.

### 3 — Successful Transcript Upload Sequence Diagram

```mermaid
sequenceDiagram
    actor Student
    participant UI as transcript.js
    participant API as Express upload route
    participant Disk as Local file storage

    Student->>UI: Select a PDF
    UI->>UI: Validate selection
    Student->>UI: Click Upload Selected Transcript
    UI->>API: POST /api/transcripts with PDF bytes
    API->>API: Enforce size limit and check PDF header
    API->>Disk: Save PDF under generated ID
    Disk-->>API: File write completes
    API-->>UI: 201 Created with upload ID
    UI-->>Student: Show success and reset selection
```

**Description:** David’s frontend handles selection and browser validation. My backend returns success only after the PDF is written to disk. The browser checks that the response succeeded and contains an upload ID before showing **Transcript saved successfully!** I verified that an uploaded PDF appeared in `uploads/`.

### 4 — Rejected Transcript Upload Sequence Diagram

```mermaid
sequenceDiagram
    actor Student
    participant UI as transcript.js
    participant API as Express upload route

    Student->>UI: Select a file
    UI->>UI: Check name, type, and size
    alt File fails browser validation
        UI-->>Student: Show validation error without sending a request
    else File passes browser checks but has an invalid PDF header
        Student->>UI: Click Upload Selected Transcript
        UI->>API: POST /api/transcripts with file bytes
        API->>API: Reject invalid header without writing a file
        API-->>UI: 400 Bad Request with error message
        UI-->>Student: Show upload error
    end
```

**Description:** David’s client-side checks reject unsupported, empty, or oversized files before upload. My backend checks the file bytes independently because a `.pdf` filename alone does not make a file a PDF. If the expected header is missing, the route returns `400 Bad Request` without saving the file.

### Code and Review

- **Frontend implementation** — David Maravilla wrote most of `PathForge/frontend/transcript.html` and `PathForge/frontend/transcript.js`. Saul Villatoro made integration changes to connect the frontend to the upload API.
- **Backend implementation** — Saul Villatoro implemented the transcript upload route in `PathForge/backend/app.js` and added `uploads/` to `.gitignore`.
- **Shared contribution percentages** — [Add the percentages agreed on by David and Saul for the shared frontend work.]
- **Implementation commit** — [Connect profile API and add transcript PDF upload (`f96f850`)](https://github.com/SV05TM/PathForge/commit/f96f850)
- **Peer review** — [Add the reviewer’s name and a link to their approval after the diagrams are reviewed.]

**MVP scope:** Transcript upload stores PDFs locally. It does not extract courses, create a profile from the PDF, or update degree progress. Degree progress is calculated separately from courses entered manually in MyStudentHub.