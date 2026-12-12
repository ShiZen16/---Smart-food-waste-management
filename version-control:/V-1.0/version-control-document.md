Version Control Document
Project Name: Smart Food Waste Management and Redistribution System Document ID: VCD-01 Version: V-1.0 Team Name: Smart Food Waste Management Team Team Members: Nature Thapa, Binayak Khatiwoda, Raju Kumar Yadav Instructor: Gaman Aryal Repository: smart-food-waste-management Current Repository Branch: main Document Status: Initial Version

1. Introduction
Version control is an important part of software project management because it helps maintain an organized record of project documents and changes. For the Smart Food Waste Management and Redistribution System, GitHub is used as the central repository for storing requirements, system design, testing documentation, and project management materials.
The project uses a structured folder organization and version numbering approach to make documents easier to locate, update, and maintain throughout the development process.
2. Version Control Objectives
The main objectives of using version control in this project are:
	•	Maintain an organized collection of project documents.
	•	Track changes made to important project artifacts.
	•	Preserve earlier versions of documents.
	•	Identify changes through meaningful commit messages.
	•	Maintain a central repository accessible to project members.
	•	Support collaboration and review through branches and pull requests.
3. Repository Information
Item
Details
Repository Name
smart-food-waste-management
Platform
GitHub
Repository Type
Git repository
Main Branch
main
Local Tool
GitHub Desktop
Project Structure
Folder-based documentation
Current Document Version
V-1.0
The repository was created on GitHub and cloned to the local computer using GitHub Desktop. Project documents were organized into separate folders according to their purpose.
4. Repository Structure
The repository follows the structure below:
smart-food-waste-management/
│
├── README.md
│
├── requirements/
│   └── V-1.0/
│       ├── functional-requirements.md
│       ├── non-functional-requirements.md
│       ├── system-overview.md
│       ├── requirements-traceability-matrix.md
│       └── project-scope-and-objectives.md
│
├── design/
│   └── V-1.0/
│       ├── use-case-donor.png
│       ├── use-case-organization.png
│       ├── class-diagram.png
│       ├── sequence-donation-process.png
│       ├── sequence-donation-request.png
│       ├── activity-donation-workflow.png
│       └── activity-request-collection.png
│
├── testing/
│   └── V-1.0/
│       ├── testing-strategy.md
│       └── Smart_Food_Waste_Testing_Documentation_V1.0_FINAL.xlsx
│
├── project-management/
│   └── V-1.0/
│       └── sprint-planning-and-execution.md
│
└── version-control/
    └── V-1.0/
        └── version-control-document.md
This structure separates requirements, design, testing, project management, and version control documentation.
5. Versioning Strategy
The project uses a simple document versioning convention.
Version
Meaning
V-1.0
Initial approved or baseline version
V-1.1
Minor revision or improvement
V-2.0
Major revision involving substantial changes
When a major project document is revised, the updated version should be stored in a new version folder rather than overwriting the previous version.
For example:
requirements/
├── V-1.0/
│   └── functional-requirements.md
└── V-1.1/
    └── functional-requirements.md
This approach preserves the original document and makes changes between versions easier to identify.
6. Commit Message Convention
Git commit messages are used to describe the purpose of each repository update.
The project follows an identifier-based commit naming convention.
Artifact Type
Identifier Example
User Story
[US-01]
Functional Requirement
[FR-01]
Test Case
[TC-001]
Task
[T-101]
Defect
[BUG-001]
Examples:
	•	[US-01] Add user registration requirements
	•	[FR-04] Update food donation requirements
	•	[TC-001] Add testing documentation and execution workbook
	•	[T-101] Update sprint task documentation
Commit messages should briefly explain what was added, changed, or corrected.
7. Repository Update Record
The following table records the repository activities that have been established.
Activity
Description
Status
Repository creation
Created smart-food-waste-management on GitHub
Completed
Local cloning
Cloned repository using GitHub Desktop
Completed
Folder organization
Created the main project documentation folders
Completed
Requirements documentation
Added the initial requirements documents
Committed
UML documentation
Added seven UML diagram images
Committed
Testing documentation
Added testing strategy and testing workbook
Committed
Sprint planning documentation
Created initial sprint planning document
Local file created; latest repository status to be verified
Version control documentation
Prepared this initial document
To be committed
A commit was made using the message:
[TC-001] Add testing documentation and execution workbook
The project files were subsequently confirmed visible in the GitHub repository. Individual commit hashes and dates are not recorded here because they have not been documented in this report.
8. Branching Strategy
The main branch is used to maintain the central project repository.
For individual contributions, team members can create separate branches using the following naming convention:
	•	nature_thapa
	•	binayak_khatiwoda
	•	raju_kumar_yadav
Changes should be committed to the appropriate branch and reviewed before merging into the main branch.
Pull requests should contain:
	•	A descriptive title.
	•	A short explanation of the changes.
	•	Related user story, requirement, task, or test case IDs.
	•	A checklist of the completed work.
The existence of a branch or pull request should only be recorded after it has actually been created.
9. Artifact Version History
The following table provides the version history structure for the main project artifacts.
Artifact
Document ID
Initial Version
Next Version
Functional Requirements
REQ-01
V-1.0
V-1.1 when revised
Non-Functional Requirements
REQ-02
V-1.0
V-1.1 when revised
System Overview
SYS-01
V-1.0
V-1.1 when revised
UML Design Diagrams
DES-01
V-1.0
V-1.1 when revised
Testing Strategy
TST-01
V-1.0
V-1.1 when revised
Testing Workbook
TST-02
V-1.0
V-1.1 when revised
Sprint Planning
PM-01
V-1.0
V-1.1 when revised
Version Control Document
VCD-01
V-1.0
V-1.1 when revised
V-1.0 represents the initial project documentation baseline. A V-1.1 version should be created only when a genuine revision is made. Previous versions should be retained.
10. Change Control Procedure
The following procedure is used when updating project documents:
	1	Identify the document that requires modification.
	2	Review the existing version before making changes.
	3	Make the necessary changes according to project requirements.
	4	Save the revised document in the appropriate version folder.
	5	Update the document's version number and change history.
	6	Commit the changes using a meaningful commit message.
	7	Push the changes to GitHub.
	8	Review the repository to ensure the updated files are available.
This process helps maintain consistency and reduces the risk of losing earlier project information.
11. Version Control Limitations
The current repository mainly contains project documentation, diagrams, and testing records rather than a complete deployed software application.
Furthermore, individual branches, pull requests, and team contributions must be verified from GitHub before being included as completed activities.
Version control therefore focuses on maintaining the academic project artifacts and documenting their development history.
12. Conclusion
GitHub provides a structured way to manage the documentation and supporting materials of the Smart Food Waste Management and Redistribution System. The use of separate folders, version numbering, meaningful commit messages, and change control procedures helps maintain an organized project repository.
Ultimately, maintaining proper version history makes project changes easier to track and supports collaboration, documentation quality, and future maintenance.
