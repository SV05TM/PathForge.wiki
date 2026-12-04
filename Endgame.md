## Change Log
During this final sprint, we made several changes to our requirements, software design, and implementation to improve usability and functionality of PathForge.
* We added Patriot AI integration into MyStudentHub to allow student to receive personalized assistance to common questions.
* We worked on a course catalog that allows easy searching up of relevant classes.
* We updated our software architecture to support improved communication between the frontend, backend, and the external AI service.

## Technology Used
Our team used these technologies:
* HTML: Used for the website's structure.
* CSS: Used to style and keep a consistent interface.
* JavaScript: Used to interact with the backend, add functionalities for buttons, and collect user info.
* Node.js: Used to execute Java on the backend.
* Express.js: Used to create API endpoints and handle requests from the frontend.
* MySQL: Used to store and retrieve user and class information.
* Patriot AI: Used to generate responses through the AI model.

## Software Reuse
We reused some existing software libraries and frameworks throughout the process to reduce development time and avoid creating existing work from scratch.
As mentioned earlier, we used Express.js for backend API requests and the mysql2 library for communication between the backend and MySQL database.

## Meeting With The GTA
During the meeting with the GTA, we agreed we needed to improve the function of typing in classes for this spring. The GTA mentioned typing in each class for classes taken was far too monotonous. We decided there should be a dropdown that allows users to choose the right class after typing in a few letters and so we implemented it for this final sprint.

## Takeaways from UX Design, Software Design and Implementation
### UX Design
Throughout us developing PathForge, there were several moments during the design where we found a focus on the UX experience shaped our product:

* Retain User Info
We improved the usability of MyStudentHub info by automatically retreiving and displaying previous saved student profile information when users revisit the page. This prevents students from having the repeatedly enter their completed courses, credits, career interests, and skills and reduce repetitiveness.
<img width="1887" alt="saved info" src="https://github.com/user-attachments/assets/343ce200-aaeb-41ba-900b-85c907958faa" />

* Consistency
While working on the UI for each page, we tried to keep a consistent visual style throughout the website, by reusing the CSS style and HTML structure. This allows users to navigate between different tabs without having to learn a new interface on each page.
<img width="1891" alt="consistent" src="https://github.com/user-attachments/assets/9c22347f-544f-431c-9f2f-bb510f73e10a" />

* Easy Access to Assistance
The AI assistant is accessible through a popup overlay within MyStudentHub. This allows student to receive academic assistance without leaving their student profile page or interrupting their current task.
<img width="1886" alt="ai" src="https://github.com/user-attachments/assets/8ce55f6b-aaa3-4053-b13b-2cd13cb10dc7" />

### Software Design
During the initial design of Pathforge's planning, we identified that the recommendation engine would require information about the student's completed courses, academic progress, and career interests. To address this dependency, we prioritized MyStudentHub before implementing the Course Recommender. This established a way to collect the information necessary for personalized recommendation.

<img width="434" alt="sysoverview" src="https://github.com/user-attachments/assets/dfec987f-9366-454c-a684-3f4817193cc5" />

For the chatbot during planning, certain questions require input from users while some don't. So the course input field is only displayed when the selected question requires a specific course. This prevents unnecessary information from being displayed and reduces the amount of info the user must provide.

<img width="512" alt="728642099-63cc39c5-f4cb-4780-976d-fb8ed9c1a95f" src="https://github.com/user-attachments/assets/60504e6c-af23-4e6c-9d90-ae2ca372cd0f" />

### Implementation
While working on the actual coding and implementation of our design diagrams, we gained a lot of experience working on both frontend and backend technologies, connecting a website to a database, integrating an external AI service and collaborating through Git-Hub.
Additionally, we also learned the importance of testing individual components first before integrating with all the other components, such as testing the Patriot AI's connection and functionality before integrating it with the frontend.
 
## Contributions and Design Decisions
Design diagrams for this sprint and previous sprints can be found in the Endgame section of our Contributions and Design Decisions wiki page.

Kaushal: Worked on the Course Catalog look up feature and the dropdown menu to autofill searches.
Saul: Implemented automatic retrieval of saved student profile information. 
Karby: Worked on the Patriot AI UI and functionality.
Anirudh: Improved frontend data storage for storing a user's degree progress.
David: Worked on the Upload Transcript tab and functionality and the ability to confirm classes once the transcript is scraped.

## DAVID


**UPDATED CLASS MODULE DIAGRAM**

<img width="512" height="542" alt="updateClassModuleDiagram drawio" src="https://github.com/user-attachments/assets/76c8858c-4454-4ab9-aec4-123d721a7966" />



**UPDATED TRANSCRIPT UPLOAD SEQUENCE DIAGRAM**


<img width="627" height="542" alt="transcriptuploadsequencediagram drawio" src="https://github.com/user-attachments/assets/5320bdd2-25fd-4831-b2b7-11aa92450b46" />



**CHANGE SELECTED TRANSCRIPT**



<img width="627" height="542" alt="Change Selected Transcript drawio" src="https://github.com/user-attachments/assets/b57e6a10-76f5-4ddf-a02f-eed61fc6c24d" />



**UPDATED TRANSCRIPT VALIDATION ACTIVITY DIAGRAM**


<img width="592" height="775" alt="newTranscript_PDF_Validation_Activity_Diagram drawio (1)" src="https://github.com/user-attachments/assets/02516da7-bfdc-4228-99e9-c2d597b4bfad" />

## Kaushal

**UPDATED DETAILED CLASS MODULE DIAGRAM**

<img width="500" height="600" alt="IMG_2244" src="https://github.com/user-attachments/assets/df53c71f-49bf-4397-849b-a0b4e78cea91" />


**UPDATED CLASS MODULE DIAGRAM**

<img width="500" height="600" alt="IMG_2243" src="https://github.com/user-attachments/assets/1ae1fc67-6e38-4f6b-aa3d-91378dec0cb5" />


**UPDATED SEQUENCE DIAGRAM #1**

<img width="500" height="600" alt="IMG_2242" src="https://github.com/user-attachments/assets/600993b3-b530-4067-b64e-a306b001aa52" />


**UPDATED SEQUENCE DIAGRAM #2**

<img width="500" height="600" alt="IMG_2241" src="https://github.com/user-attachments/assets/23389a5f-fd60-4099-9a69-9e0cfc376311" />

## Karby

**Layered Architecture Diagram**

<img width="402" height="262" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/bdca82cf-3d0b-4402-bd9c-1fc3861001d3" />

**Sequence Diagram**

<img width="512" height="512" alt="Untitled Diagram drawio-1" src="https://github.com/user-attachments/assets/63cc39c5-f4cb-4780-976d-fb8ed9c1a95f" />

**Activity Diagram**

<img width="492" height="403" alt="diagram4 drawio" src="https://github.com/user-attachments/assets/6f2aa0b6-4e64-4ffb-9a7e-a535dc9f7c56" />

**Component Diagram**

<img width="329" height="332" alt="Untitled Diagram drawio-2" src="https://github.com/user-attachments/assets/5ef44c69-5696-40ff-b390-07230a1a837b" />

## What's Next for PathForge?
When continuing PathForge, the next feature we'd likely implement is our last one, the Recommendation Engine. The engine would likely be done using a points based algorithm, assigning points to a class based on how relevant they'd be to the profile.
For example, for a class like CS480 Artificial Intelligence would get extra points in the algorithm if the user chose AI as their career interest, and the algorithm would be more likely to recommend it.
It would also be a good idea to expand the AI chatbot functionality for more common questions.
