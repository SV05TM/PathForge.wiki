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



### Software Design

## Implementation
While working on the actual coding and implementation of our design diagrams, we gained a lot of experience working on both frontend and backend technologies, connecting a website to a database, integrating an external AI service and collaborating through Git-Hub.
Additionally, we also learned the importance of testing individual components first before integrating with all the other components, such as testing the Patriot AI's connection and functionality before integrating it with the frontend.
 
## Contributions and Design Decisions
Design diagrams for this sprint and previous sprints can be found in the Endgame section of our Contributions and Design Decisions wiki page.

Kaushal: Worked on the Course Catalog look up feature and the dropdown menu to autofill searches.
Saul: Implemented automatic retrieval of saved student profile information. 
Karby: Worked on the Patriot AI UI and functionality.
Anirudh: Improved frontend data storage for storing a user's degree progress.
David: Worked on the Upload Transcript tab and functionality and the ability to confirm classes once the transcript is scraped.

## What's Next for PathForge?
When continuing PathForge, the next feature we'd likely implement is our last one, the Recommendation Engine. The engine would likely be done using a points based algorithm, assigning points to a class based on how relevant they'd be to the profile.
For example, for a class like CS480 Artificial Intelligence would get extra points in the algorithm if the user chose AI as their career interest, and the algorithm would be more likely to recommend it.
It would also be a good idea to expand the AI chatbot functionality for more common questions.
