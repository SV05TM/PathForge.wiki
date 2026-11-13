# Overview
This wiki page documents changes made to the requirements, architecture, and design of the Course Pathway project during development.

## Requirement Changes
* Updated the MyStudentHub feature to allow students to enter their academic profiles including information such as completed courses, career interests, and skills. 
* Added a page to the website to visually track degree progress using progress bars.
* Expanded the project requirements to include storing student info and retrieve it when needed.
* Narrowed the project to only tailor to CS majors

## Architecture Changes
* User Interface Layer: Displays the website and allows student to interact with the application through forms and progress displays.
* Application Layer: Handles business logic like processing student courses and calculating completed credits towards degree completion.
* Persistence Layer: Stores and retrieves student profile and course information.

## Design Changes
* Separated the student profile interface from the business logic of the application.
* Planned database structures for storing student profiles and course information.
* processed a backend to calculate degree progress and handle student course lists

## When Changes Were Identified
* We identified these changes during the Business Logic Mini-Sprint and determined we needed to support the business logic and database persistence.

## How Changes Were Accommodated
* As a team, we reviewed the existing requirements and design and identified the functionality from the class diagrams we've yet to implement and updated the architecture and implementation plans to support the three layer design to accommodate the UI, Application and Persistence layers.

