# AI-College-Event-Planner
An AI-powered campus event planning prototype that transforms natural-language requirements into actionable event plans.
Project type: CSE team project | Team size: 4 | Status: Proposed prototype
1. Problem Statement
Manual college event planning involves finding venues, preparing agendas, calculating budgets, checking resources, and coordinating approvals. These tasks take time and can lead to inconsistent plans.
Users: Students, faculty coordinators, event organizers and college committees.
Expected outcome: One application that creates an agenda, recommends venues, estimates expenses, identifies equipment, and generates a schedule. The organizer reviews and approves the plan before a booking request is prepared.
2. Objectives
Accept natural-language event requirements.
Classify events and extract constraints.
Retrieve relevant college guidelines using RAG.
Access structured data through MCP tools.
Generate a complete draft plan.
Allow revision and require user approval.
3. Supported Events
Technical workshops
Seminars
Cultural festivals
Competitions
College meetings
4. Main Features
Feature                             Description
Natural-language input              Accept event requirements
Event classification                Identify event type and constraints
Agenda generation                   Suggest activities
Venue recommendation                Find suitable venues
Availability checking               Query stored venue and resource data
Budget estimation                   Calculate itemized expenses
Equipment planning                  Identify required resources
Schedule generation                 Combine activities and constraints
Review and approval                 Revise plans and prepare booking requests after approval
5. System Architecture
flowchart TD
 U[Event Organizer] <--> F[React Front End]
 F <--> B[FastAPI Back End]
 B <--> AI[OpenAI AI/NLP]
 AI <--> R[RAG - LangChain]
 R <--> V[(Chroma Vector Database)]
 B <--> MC[MCP Client]
 MC <--> MS[MCP Python Server]
 MS <--> DB[(SQL Database)]
 B <--> P[Planning Logic]
 P <--> MC
 B --> D[Integrated Plan Dashboard]
 D --> C{User Confirms?}
 C -->|No| U
 C -->|Yes| BR[Prepare Booking Request]
Component        Responsibility
React            Forms, dashboard and approval FastAPI          Validation and orchestration AI/NLP           Classification and draft generation RAG              Document knowledge retrieval Chroma           Embeddings and metadata MCP client       Connect backend to MCP tools MCP server       Expose structured functions SQL database     Venues, resources and schedules Planning logic   Combine constraints and outputs
6. Technical Workflow
flowchart TD
 A[1. Accept Requirements] --> B[2. Classify Event]
 B --> C[Retrieve Context]
 C --> D[3. Generate Agenda]
 C --> E[4. Recommend Venues]
 E --> F[5. Check Availability]
 C --> G[6. Estimate Expenses]
 G --> H[7. Generate Budget]
 C --> I[8. Identify Equipment]
 D --> J[9. Create Schedule]
 F --> J
 H --> J
 I --> J
 J --> K[Integrate and Review Plan]
 K --> L{User Confirms?}
 L -->|No| M[Revise Requirements]
 M --> B
 L -->|Yes| N[10. Prepare Booking Request]
The backend combines all planning outputs into a draft. The user can revise the plan or approve it. Booking is not automatic.
7. Technology Stack
The following technologies are proposed.
Technology                      Why chosen
Python                          Simple development and AI ecosystem React, HTML, CSS, JavaScript    Interactive interface FastAPI                         Backend APIs and validation OpenAI GPT-4.1 mini             Natural-language understanding and generation OpenAI text-embedding-3-small   Semantic document retrieval LangChain                       Retrieval and AI workflows Chroma                          Prototype vector storage PostgreSQL or MySQL             Structured event data; select one MCP Python SDK                  Standardized tool integration GitHub and Git                  Collaboration and version control VS Code                         Development Postman                         API testing Figma                           Interface design
8. RAG (Retrieval-Augmented Generation)
What is RAG?
RAG retrieves relevant external document information and provides it to a language model before generating an answer.
Why RAG?
Retrieve college-specific guidelines.
Reuse approved event templates.
Ground AI responses in available documents.
Identify missing or unsupported information.
Proposed Documents
College event guidelines
Venue policies
Equipment catalogues
Event checklists
Previous approved agendas
Budget templates
Safety and scheduling guidelines
Use authorized documents and avoid confidential personal information.
RAG Workflow
flowchart TD
 A[Approved Documents] --> B[Extract Text]
 B --> C[Split into Chunks]
 C --> D[Generate Embeddings]
 D --> E[(Chroma Vector Database)]
 F[User Question] --> G[Query Embedding]
 G --> H[Similarity Search]
 E --> H
 H --> I[Relevant Chunks]
 I --> J[OpenAI LLM]
 F --> J
 J --> K[Context-Based Answer]
Splitting, Storing and Retrieving
Collect approved documents.
Extract text from files.
Split into approximately 500-token chunks with 75-token overlap.
Attach source and section metadata.
Generate embeddings.
Store vectors and metadata in Chroma.
Retrieve the most relevant chunks, for example top 4.
Provide retrieved context to the LLM.
Generate a grounded answer and indicate missing information.
These settings are proposed starting values.
Sample RAG Questions
What are the college rules for conducting a workshop?
What approvals are required for a seminar?
What equipment is normally required for a cultural event?
What is the standard agenda format?
What safety guidelines should organizers follow?
9. MCP Server (Model Context Protocol)
MCP provides a standard way to connect AI applications to structured tools and data.
flowchart LR
 A[FastAPI] <--> B[MCP Client]
 B <--> C[MCP Python Server]
 C <--> D[(SQL Database)]
 C --> E[Budget Calculation]
 C --> F[Schedule Planning]
 C --> G[Draft Booking Request]
Proposed MCP Tools
get_available_venues
Purpose: Find suitable venues.
Input: Date, capacity, equipment requirements.
Output: Matching venue list.
Example: Find venues for 100 students on 15 March.
get_venue_details
Purpose: Retrieve venue details.
Input: Venue ID.
Output: Capacity, equipment and stored availability.
Example: Show details for Lab A.
estimate_budget
Purpose: Calculate estimated expenses.
Input: Items, quantities and unit prices.
Output: Itemized breakdown and total.
Example: Estimate projector and refreshment expenses for 100 participants.
get_available_equipment
Purpose: Check equipment inventory.
Input: Date, item and quantity.
Output: Available quantity and status.
Example: Are two projectors available on Friday?
create_event_schedule
Purpose: Create a draft timeline.
Input: Activities, durations, start time and constraints.
Output: Schedule and identified conflicts.
Example: Schedule a three-hour workshop starting at 10 AM.
prepare_booking_request
Purpose: Prepare a draft after user approval.
Input: Approved plan ID.
Output: Draft request ID and status.
Example: Prepare a booking request for the approved plan.
Important: This does not automatically reserve a venue or send a real booking request.
10. RAG vs MCP
RAG                                 MCP
Retrieves unstructured document     Executes structured functions knowledge
Searches event guidelines           Checks venue availability
Retrieves budget templates          Calculates estimated totals
Returns relevant document context   Returns defined records or results
Does not modify records             Can prepare an approved draft request
Why both? RAG provides college-specific knowledge, while MCP performs structured lookups and calculations.
11. Sample Input and Output
User Input
Plan a Python workshop for 100 students with a budget of Rs. 25,000.
Parameter      Value
Event          Python workshop Participants   100 Budget         Rs. 25,000 Date           To be provided
Illustrative Final Plan
Component          Suggested output
Venue              Computer lab, subject to availability Agenda             Introduction, practical session, break, mini project Equipment          Projector, computers, microphones Estimated budget   Rs. 22,000 Remaining budget   Rs. 3,000 Next action        Review and approve
Amounts and availability are illustrative, not verified live data.
12. Proposed Repository Structure
AI-College-Event-Planner/
├── README.md
├── frontend/
│   ├── src/
│   └── package.json
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── routes/
│   │   └── services/
│   └── requirements.txt
├── rag/
│   ├── ingestion.py
│   ├── retrieval.py
│   └── documents/
├── mcp_server/
│   ├── server.py
│   └── tools/
├── database/
│   └── schema.sql
├── docs/
├── tests/
├── .env.example
└── .gitignore
This is a proposed structure, not a claim that all files exist.
13. Installation and Setup (Proposed)
Prerequisites
Python 3.10 or later
Node.js and npm
Git
OpenAI API key
PostgreSQL or MySQL if using an external database
Clone Repository
git clone <your-repository-url>
cd AI-College-Event-Planner
Backend Setup
cd backend
python -m venv .venv
Windows PowerShell:
.venv\Scripts\Activate.ps1
macOS/Linux:
source .venv/bin/activate
After creating the requirements file:
pip install -r requirements.txt
After implementing the application entry point:
uvicorn app.main:app --reload
API: http://127.0.0.1:8000
Front-End Setup
cd frontend
npm install
npm run dev
These commands assume an initialized React project.
Environment Variables
Create .env from .env.example:
OPENAI_API_KEY=your_api_key_here
DATABASE_URL=your_database_connection_string
Never commit real API keys, passwords or .env files.
14. Proposed Database Design
Table              Purpose
venues             Venue details and capacity equipment          Equipment inventory availability       Venue and resource availability events             Event requirements and plans budgets            Itemized expenses schedules          Activity timelines booking_requests   Draft requests
15. Proposed API Endpoints
Method   Endpoint                     Purpose
POST     /api/events                Submit requirements POST     /api/events/plan           Generate draft plan GET      /api/venues                Retrieve venues POST     /api/budget/estimate       Estimate expenses POST     /api/schedule              Generate schedule POST     /api/events/{id}/approve   Record approval POST     /api/booking-requests      Prepare draft request
These are design examples and may change during implementation.
16. Team Responsibilities
Member     Role             Responsibilities
Member 1   Front End        React, forms, dashboard, approval Member 2   Back End         FastAPI, APIs, validation, orchestration Member 3   AI/NLP + RAG     LLM, embeddings, retrieval Member 4   Database + MCP   Schema, MCP functions, integration
Collaboration
Work on assigned branches.
Commit meaningful changes.
Create pull requests.
Test before merging.
Update documentation.
17. Testing Plan
Validate missing event inputs.
Test event classification.
Test RAG retrieval against known documents.
Test MCP inputs and outputs.
Test budget calculations.
Test schedule conflicts.
Test revision and approval.
Confirm booking requests are not prepared before approval.
18. Limitations
Availability depends on current database records.
AI outputs require human review.
RAG depends on supplied document quality.
External API usage may incur costs.
Automatic booking is outside the prototype scope.
Integration and performance require testing.
19. Future Enhancements
Calendar integration
Authorized email notifications
Multi-event scheduling
Venue conflict alerts
PDF plan export
Role-based access
Analytics dashboard
Authorized external booking integration
20. Expected Outcome
One intelligent workspace that generates agendas, recommends venues, estimates expenses, identifies equipment, creates schedules and prepares a user-approved draft booking request.
21. Presentation Summary
Our AI College Event Planner simplifies manual event planning using AI, RAG and MCP. RAG retrieves college knowledge, MCP tools perform structured operations, and the backend combines results into a complete draft plan. The organizer controls final approval.
22. Project Status
Item                      Status
Problem statement         Defined System architecture       Designed Technical workflow        Designed Technology stack          Proposed RAG workflow              Proposed MCP functions             Proposed Implementation            Not claimed Integration and testing   Pending implementation
AI College Event Planner
Plan Smarter. Organize Better.
Proposed four-member CSE team project.
