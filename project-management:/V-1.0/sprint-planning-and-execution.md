Sprint    Planning and Execution Documentation
Project Name: Smart Food Waste Management and Redistribution System Document ID: PM-01 Version: 1.0 Prepared By: Smart Food Waste Management Team Team Members: Nature Thapa, Binayak Khatiwoda, Raju Kumar Yadav Instructor: Gaman Aryal Course: CSE 220 – Principles of Software Engineering Status: Version 1.0

1. Introduction
This document describes the Agile sprint planning and execution approach used for the Smart Food Waste Management and Redistribution System. The project is organized using the Scrum framework, which divides project activities into smaller development cycles called sprints.
The purpose of sprint planning is to identify the work to be completed, establish sprint goals, estimate the effort required, and organize tasks according to their priority. Progress is monitored through Trello, while project documents and supporting artifacts are maintained in GitHub.
The project is divided into exactly two sprints. Sprint 1 focuses on establishing the basic platform features, while Sprint 2 covers the main food donation management workflow and administrative functions.
2. Agile Project Planning Approach
The project follows an iterative approach in which requirements are divided into user stories and organized into a product backlog. Selected user stories are then assigned to individual sprints according to their importance and relationship with other features.
The following activities form the sprint management process:
	1	Product backlog preparation.
	2	Sprint goal definition.
	3	User story selection and prioritization.
	4	Story point estimation.
	5	Task identification and planning.
	6	Progress monitoring through Trello.
	7	Sprint review.
	8	Sprint retrospective.
This approach helps keep the project organized and makes it easier to monitor the progress of individual requirements.
2.1 Tools Used for Agile Management
Tool
Purpose
Trello
Product backlog management and sprint progress tracking.
GitHub
Project documentation, file organization, and version control.
Microsoft Excel / Google Sheets
Test case management and simulated test execution records.
PlantUML
Preparation of system design and UML diagrams.
2.2 Trello Board Structure
Three Trello boards are used to organize the project:
Board
Purpose
Product Backlog
Stores all twelve project user stories.
Sprint 1
Tracks US-01 to US-04.
Sprint 2
Tracks US-05 to US-12.
Each sprint board contains exactly three workflow lists:
List
Description
TO DO
User stories and tasks planned but not yet started.
IN PROGRESS
Work currently being carried out.
DONE
Work recorded as completed.
The three-column structure provides a simple visual representation of sprint progress without introducing unnecessary workflow stages.
3. Product Backlog Overview
The product backlog contains twelve user stories representing the main functions of the proposed system.
ID
User Story
Priority
Story Points
US-01
User Registration
High
3
US-02
User Login
High
2
US-03
Profile Management
Medium
3
US-04
Add Food Donation
High
5
US-05
Browse Food Donations
High
3
US-06
Request Food Donation
High
5
US-07
Manage Donation Requests
High
5
US-08
Collection Coordination
Medium
3
US-09
Track Donation Status
Medium
3
US-10
Donation History
Medium
2
US-11
Admin Management
High
5
US-12
Generate Basic Reports
Medium
3
Total User Stories: 12
Total Estimated Story Points: 42
3.1 Story Point Estimation
Story points are used to estimate the relative effort and complexity of user stories. The project uses the Fibonacci sequence for estimation.
Story Points
General Meaning
1
Very small and straightforward task.
2
Small task with limited complexity.
3
Moderate task requiring some planning.
5
Larger task involving multiple steps or conditions.
8
Complex task requiring significant effort.
13
Very large task that may need further breakdown.
The estimates represent relative complexity rather than exact working hours.
4. Sprint Planning Summary
The twelve user stories are divided into two sprints based on their functional relationships.
Particulars
Sprint 1
Sprint 2
Sprint ID
SP-01
SP-02
Sprint Name
Core Foundation
Donation Management and Administration
Sprint Goal
Establish basic account and donation creation functions.
Complete donation browsing, requesting, coordination, tracking, and administration functions.
User Stories
US-01 to US-04
US-05 to US-12
Number of Stories
4
8
Story Points
13
29
Trello Board
Sprint 1
Sprint 2
The sprint calendar and task-level start and end dates are maintained in the separate Agile Gantt chart, which serves as the project's detailed schedule reference. The project presentation is scheduled for December 14, 2026, and the assignment submission deadline is December 18, 2026.
5. Sprint 1: Core Foundation
5.1 Sprint Information
Sprint ID: SP-01 Sprint Name: Core Foundation Sprint Goal: Establish the basic platform foundation by defining user account management and food donation creation functions.
Sprint 1 focuses on the initial functions required before users can participate in food donation activities. These include registration, authentication, profile management, and creating food donation listings.
5.2 Sprint 1 User Stories
User Story ID
User Story
Priority
Points
US-01
As a user, I want to register an account so that I can access the platform.
High
3
US-02
As a user, I want to log in so that I can securely access my account.
High
2
US-03
As a user, I want to manage my profile so that my information remains accurate.
Medium
3
US-04
As a donor, I want to add food donations so that organizations can view available surplus food.
High
5
Total Sprint 1 Story Points: 13
5.3 Sprint 1 Task Breakdown
Task ID
Related Story
Task Title and Description
Priority
Points
Resource
T-101
US-01
Registration: Identify required user information, registration fields, and validation conditions.
High
3
Project team
T-102
US-02
Authentication: Define login requirements and secure account access conditions.
High
2
Project team
T-103
US-03
Profile Management: Identify profile information and profile update requirements.
Medium
3
Project team
T-104
US-04
Donation Creation: Define donation information, quantity, expiry date, and collection details.
High
5
Project team
Total Planned Effort: 13 Story Points
The task breakdown connects each sprint task to its corresponding user story. This relationship makes it easier to trace planned work back to the original requirements.
5.4 Sprint 1 Execution and Progress Monitoring
The Sprint 1 Trello board is used to monitor the progress of the four selected user stories.
The workflow is maintained through the following stages:
	•	TO DO: Stories awaiting work.
	•	IN PROGRESS: Stories currently being addressed.
	•	DONE: Stories recorded as completed.
The board provides a clear view of the sprint backlog and supports progress monitoring. The initial, progress, and final board screenshots serve as supporting evidence of the recorded workflow.
5.5 Sprint 1 Daily Stand-up Records
Daily stand-ups are intended to provide short progress updates and identify obstacles during the sprint.
The following records demonstrate the planned stand-up reporting format. They are academic simulation records and are not claimed as verified meetings.
Record
Discussion Area
Planned Discussion
SP1-DS-01
Initial progress
Review registration, login, profile management, and donation creation tasks. Identify dependencies and clarify requirements.
SP1-DS-02
Progress review
Examine the status of planned work, identify incomplete activities, and discuss possible improvements before the sprint review.
The stand-up format considers three common questions:
	1	What work has been completed since the previous update?
	2	What work is planned next?
	3	Are there any obstacles affecting progress?
5.6 Sprint 1 Review
The sprint review evaluates the work associated with the sprint goal. The review focuses on whether the planned user stories and their acceptance criteria have been adequately addressed.
The following areas are considered:
	•	User registration requirements and validation.
	•	Secure login and account access.
	•	User profile information and updates.
	•	Food donation listing information and validation.
	•	Relationship between the completed work and the functional requirements.
The review outcome should be supported by the relevant Trello records and project documentation rather than unsupported claims of a deployed working system.
5.7 Sprint 1 Retrospective
The retrospective identifies strengths, challenges, and possible improvements.
Area
Observation
Improvement
Planning
The sprint scope was divided into four manageable user stories.
Continue using clearly defined acceptance criteria.
Organization
Trello provided a visual way to organize the sprint backlog.
Keep the board updated as work progresses.
Requirements
Some features depend on clearly defined user information and validation rules.
Review requirement details before finalizing related tasks.
Coordination
Task progress and communication need consistent monitoring.
Maintain clear responsibility and progress records.
6. Sprint 2: Donation Management and Administration
6.1 Sprint Information
Sprint ID: SP-02 Sprint Name: Donation Management and Administration Sprint Goal: Define the main food donation workflow, including browsing donations, submitting requests, managing requests, coordinating collection, tracking donation status, maintaining history, and administering the platform.
Sprint 2 builds upon the foundation established in Sprint 1. It focuses on the interaction between donors, recipient organizations, and administrators.
6.2 Sprint 2 User Stories
User Story ID
User Story
Priority
Points
US-05
As an organization, I want to browse available food donations so that I can find suitable food.
High
3
US-06
As an organization, I want to request food donations so that I can receive available surplus food.
High
5
US-07
As a donor, I want to manage donation requests so that I can approve or reject requests.
High
5
US-08
As a donor and organization, I want to coordinate collection details so that food can be collected properly.
Medium
3
US-09
As a user, I want to track donation status so that I know the current progress.
Medium
3
US-10
As a user, I want to view donation history so that I can review previous activities.
Medium
2
US-11
As an administrator, I want to manage platform users so that platform activities remain organized.
High
5
US-12
As an administrator, I want to generate basic reports so that I can review donation activities.
Medium
3
Total Sprint 2 Story Points: 29
6.3 Sprint 2 Task Breakdown
Task ID
Related Story
Task Title and Description
Priority
Points
Resource
T-201
US-05
Donation Browsing: Define how organizations view available food donation listings.
High
3
Project team
T-202
US-06
Donation Request: Define request submission information and validation requirements.
High
5
Project team
T-203
US-07
Request Management: Define donor approval and rejection requirements.
High
5
Project team
T-204
US-08
Collection Coordination: Define collection details and communication requirements.
Medium
3
Project team
T-205
US-09
Status Tracking: Define donation status information and possible status changes.
Medium
3
Project team
T-206
US-10
Donation History: Define how users review previous donation activities.
Medium
2
Project team
T-207
US-11
Administration: Define administrator access and user management requirements.
High
5
Project team
T-208
US-12
Reporting: Define basic donation activity reporting requirements.
Medium
3
Project team
Total Planned Effort: 29 Story Points
6.4 Sprint 2 Execution and Progress Monitoring
Sprint 2 is monitored through its dedicated Trello board. The eight user stories are organized under the same three workflow stages used in Sprint 1.
The main focus is to maintain a consistent relationship between donation listings, requests, donor decisions, collection arrangements, and donation records.
The initial, progress, and final Trello board screenshots provide evidence of the recorded sprint workflow.
6.5 Sprint 2 Daily Stand-up Records
The following records demonstrate the planned reporting format for Sprint 2. They are academic simulation records rather than verified meeting minutes.
Record
Discussion Area
Planned Discussion
SP2-DS-01
Workflow planning
Review donation browsing, request submission, approval, and collection coordination requirements. Identify dependencies between user stories.
SP2-DS-02
Progress review
Review tracking, history, administration, and reporting activities. Identify remaining issues and areas requiring further review.
The stand-up format follows the same three questions used in Sprint 1: completed work, upcoming work, and obstacles.
6.6 Sprint 2 Review
The sprint review evaluates whether the planned donation management and administrative requirements have been addressed.
The review considers:
	•	Browsing available food donations.
	•	Submitting donation requests.
	•	Approving or rejecting requests.
	•	Coordinating collection information.
	•	Tracking donation status.
	•	Viewing donation history.
	•	Managing users through administrator functions.
	•	Generating basic donation activity reports.
The review also considers the relationship between the sprint work, functional requirements, UML diagrams, and test documentation.
6.7 Sprint 2 Retrospective
Area
Observation
Improvement
Workflow
The sprint covers the complete donation request and collection process.
Maintain clear links between related user stories.
Dependencies
Several functions depend on the information created by earlier donation activities.
Review dependencies during planning.
Testing
The larger number of user stories requires broader test coverage.
Maintain requirement-to-test traceability.
Administration
Administrative functions require clear access and responsibility definitions.
Review authorization requirements carefully.
Reporting
Reports depend on accurate donation and request records.
Validate data consistency before reporting.
7. Sprint Capacity and Sustainable Pace
Sprint capacity refers to the amount of work that a team can reasonably complete during a sprint. It depends on available working time, team availability, task complexity, and other project responsibilities.
The project uses a sustainable pace planning guideline of approximately 60% of available capacity for committed work. The remaining capacity provides room for coordination, reviews, corrections, and unexpected difficulties.
Story points are used to estimate relative effort rather than represent fixed hours.
The planned story point distribution is:
Sprint
Planned Story Points
Number of User Stories
Sprint 1
13
4
Sprint 2
29
8
Total
42
12
Sprint 2 contains more planned story points because it covers a wider range of donation management and administrative functions.
The estimates are planning values and should not be interpreted as measured team velocity or proof that every planned activity was completed.
8. Sprint Schedule and Task Dates
The detailed calendar schedule is maintained in the project's Agile Gantt chart. The Gantt chart is the schedule reference for sprint periods, task start and end dates, duration, status, and assigned resources.
The following schedule structure is used:
Phase
Main Activities
Pre-Sprint
Project preparation, scope definition, product backlog preparation, and initial requirement organization.
Sprint 1
Registration, login, profile management, and food donation creation.
Sprint 2
Donation browsing, requests, request management, collection, tracking, history, administration, and reporting.
Post-Sprint
Final documentation review, testing analysis, presentation preparation, and submission activities.
Task-level calendar dates and resource assignments are recorded in the Agile Gantt chart rather than independently estimated in this document. This avoids conflicting dates across project artifacts.
9. Definition of Done
The Definition of Done describes the conditions used to consider a user story complete.
A user story may be considered complete for project tracking when:
	1	Its description and acceptance criteria are available.
	2	Its related functional requirement is identified.
	3	The planned task or activity has been reviewed.
	4	The required documentation is updated.
	5	Relevant test cases are identified where applicable.
	6	The recorded result is reviewed against the acceptance criteria.
	7	Its status is updated in the appropriate Trello board.
For this academic project, the completion status of documentation and simulated activities must not be confused with proof of a fully implemented and deployed software platform.
10. Relationship Between Sprint Planning and Project Documentation
Sprint planning is connected to the other project artifacts to maintain consistency and traceability.
Project Artifact
Relationship to Sprint Planning
Functional Requirements
User stories are linked to the system's functional requirements.
Non-Functional Requirements
Quality expectations such as security, usability, and reliability guide planning and testing.
UML Diagrams
Represent the system structure, actors, and important workflows.
Trello Boards
Display backlog organization and sprint progress.
Agile Gantt Chart
Records the project schedule, task dates, and resources.
Testing Strategy
Defines the overall testing approach.
Testing Workbook
Contains test cases, simulated execution records, defects, and sprint summaries.
GitHub Repository
Stores project artifacts and their version history.
11. Project Tracking and Evidence
The following evidence is maintained to support the project management process.
Evidence ID
Evidence Description
PM-E01
Product Backlog Trello board screenshot.
PM-E02
Sprint 1 initial board screenshot.
PM-E03
Sprint 1 progress board screenshot.
PM-E04
Sprint 1 final board screenshot.
PM-E05
Sprint 2 initial board screenshot.
PM-E06
Sprint 2 progress board screenshot.
PM-E07
Sprint 2 final board screenshot.
PM-E08
Detailed Trello user story card showing its description, acceptance criteria, priority, story points, and related functional requirement.
PM-E09
Agile Gantt chart showing the project schedule and task information.
The screenshots are used as supporting evidence in the project report and presentation. They demonstrate the organization and recorded progress of the project.
12. Conclusion
The sprint planning approach provides a structured method for organizing the Smart Food Waste Management and Redistribution System. Dividing the twelve user stories into two sprints makes it easier to prioritize the core platform functions before addressing the wider donation management workflow.
Trello supports visual task tracking, story point estimation helps communicate relative effort, and sprint reviews and retrospectives provide a framework for evaluating progress and identifying improvements.
Furthermore, connecting sprint planning with requirements, design, testing, scheduling, and version control helps maintain consistency throughout the project documentation.
