
# PathForge Use Case Diagram

## 1. System Overview

PathForge is a proposed academic planning system for
GMU Computer Science students. It allows students to
create academic profiles, record career interests,
and receive personalized course recommendations.

The system also supports academic advisors who
can review profiles and propose corrections.

## 2. UML Use Case Diagram

The following diagram illustrates the interactions
between PathForge and its three actors.

<img width="547" height="582" alt="PathForgeSystem drawio" src="https://github.com/user-attachments/assets/eefb6de8-9a22-45d1-8e24-ac4233cfe577" />



## 3. Actors

**Student:** Creates and manages an academic profile,
imports coursework, and reviews course recommendations.

**Academic Advisor:** Reviews student profiles and
proposes corrections for student approval.

**GMU Course Catalog System:** Proposed external
source for course descriptions and prerequisites.

## 4. Use Case Descriptions

## UC1 — Create/Update Student Profile

Primary Actor: Student

Description: Allows students to create or modify their academic profiles by providing information about their completed courses, major, and career interests.

Preconditions: The student has access to PathForge.

Main Flow:

The student opens the Student Profile section.

The student enters or updates their academic information.

The student reviews their information.

The student saves their profile.

Expected Outcome: The student's academic information and career interests are saved and available for personalized course planning.

## UC2 — Import Academic Record

Primary Actor: Student

Description: Allows students to upload an academic document, such as an unofficial transcript or Degree Audit, to reduce the need to manually enter completed courses.

Preconditions: The student has a supported academic document available.

Main Flow:

The student selects the option to import an academic record.

The student uploads a supported document.

PathForge processes the document and extracts recognized course information.

The system presents the extracted information for verification.

Expected Outcome: Course information is extracted and prepared for student verification before being added to the profile.

## UC3 — Verify Imported Courses

Primary Actor: Student

Description: Allows students to verify that their imported course information is accurate before saving it to their academic profile.

Preconditions: The student has uploaded an academic document, and PathForge has extracted course information.

Main Flow:

PathForge displays the extracted courses.

The student reviews the course names, codes, and completion statuses.

The student corrects any missing or inaccurate information.

The student confirms the information.

Expected Outcome: The verified course information is saved to the student's academic profile.

## UC4 — Select Career Interests

Primary Actor: Student

Description: Allows students to select career fields they are interested in pursuing, such as artificial intelligence, cybersecurity, or software engineering.

Preconditions: The student has access to their PathForge profile.

Main Flow:

The student navigates to the Career Interests section.

PathForge displays available career fields.

The student selects one or more career interests.

The student saves their selections.

Expected Outcome: The student's career interests are stored in their profile and can be used to personalize future course recommendations.

## UC5 — View Course Recommendations

Primary Actor: Student

Description: Allows students to view recommended courses based on their completed coursework, remaining degree requirements, and selected career interests.

Preconditions: The student has provided sufficient academic information and selected their career interests.

Main Flow:

The student requests personalized course recommendations.

PathForge analyzes the student's academic information and career interests.

The system evaluates relevant courses using available degree requirements and prerequisite information.

PathForge displays recommended courses with explanations of their relevance.

Expected Outcome: The student receives course recommendations that may support both graduation requirements and career goals.

## UC6 — Review Proposed Correction

Primary Actor: Student

Description: Allows students to review corrections proposed by an academic advisor and decide whether to accept or reject them.

Preconditions: An authorized academic advisor has submitted a proposed correction to the student's PathForge profile.

Main Flow:

The student views the pending correction.

PathForge displays the original information and the advisor's suggested change.

The student reviews the proposed correction.

The student accepts or rejects the correction.

Expected Outcome: If approved, the correction is saved to the student's PathForge profile. If rejected, the original information remains unchanged.

## UC7 — Review Student Profile

Primary Actor: Academic Advisor

Description: Allows authorized academic advisors to review student profiles to help identify inaccurate course information and support academic planning.

Preconditions: The advisor has authorized access to the student's PathForge profile.

Main Flow:

The advisor accesses the student's profile.

PathForge displays the student's recorded coursework and academic information.

The advisor examines the information for possible inaccuracies.

The advisor completes the review or proposes a correction if necessary.

Expected Outcome: The student's profile is reviewed, and any identified inaccuracies can be addressed through the correction process.

## UC8 — Propose Profile Correction

Primary Actor: Academic Advisor

Description: Allows academic advisors to propose corrections to inaccurate academic information without directly modifying the student's confirmed profile.

Preconditions: The advisor has authorized access to the student's profile and has identified potentially incorrect information.

Main Flow:

The advisor identifies inaccurate information in the student's profile.

The advisor selects the information requiring correction.

The advisor enters the proposed correction.

PathForge records the proposal and makes it available for student review.

Expected Outcome: The proposed correction remains pending until the student accepts or rejects it. No changes are applied to the student's profile without student approval.

## UC9 — Retrieve Course Information

Supporting Actor: GMU Course Catalog System

Description: Allows PathForge to obtain course information, including course codes, descriptions, credit hours, and prerequisites, from the GMU Course Catalog through a proposed external integration.

Preconditions: An authorized and technically feasible method of accessing catalog information is available.

Main Flow:

PathForge initiates a request for required course information.

The external course catalog source provides the available information.

PathForge processes the retrieved course data.

The information becomes available for degree-planning and recommendation functionalities.

Expected Outcome: PathForge has access to course information that can support students in selecting academically appropriate and career-relevant courses.

Implementation Note: Automated catalog integration is proposed functionality. The initial prototype may instead use a manually prepared dataset based on official GMU catalog information.

UML Relationships

«include» — Import Academic Record → Verify Imported Courses

The Import Academic Record use case includes Verify Imported Courses because students must verify extracted course information whenever they import an academic document. This helps prevent inaccurate information from being saved to their profiles.

«extend» — Propose Profile Correction → Review Student Profile

The Propose Profile Correction use case extends Review Student Profile because an advisor does not always need to correct information. Proposing a correction is an optional action performed when the advisor identifies an inaccuracy.

## Revision

The original use case diagram represented the complete planned functionality of PathForge's Student Profile feature, including interactions involving students, academic advisors, and the GMU Course Catalog System.

For Sprint 1, we revised the diagram to focus on the student-facing graphical user interface (GUI). The objective of this sprint is to create a basic, coded prototype that demonstrates the layout, navigation, and user interactions described in our storyboards.

As a result, advisor interactions and external course catalog integration have been excluded from the current sprint's scope. These features remain part of the overall system design and may be implemented in future iterations.

# Revised UML Use Case Diagram

<img width="382" height="599" alt="sprint1 drawio" src="https://github.com/user-attachments/assets/5a996d18-51fc-48f3-8b83-0704e89b187e" />


## Implementation Scope

The revised diagram represents the student-facing functionality demonstrated by our current GUI prototype. Interactions are limited to the screens and interface controls developed during Sprint 1.

The prototype focuses on visual design and navigation rather than complete system functionality. Backend processing, database persistence, automated transcript verification, and personalized recommendation logic are not required for this sprint. We used html and css files to create standard website UI with a navbar, buttons, tab links, progress bars, and input fields

