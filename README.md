# pm-assistant-web-app
## Overview
A template system tool that helps PM create essential project work's document step by step through the way to fill out all the question in each template
## Problem
Many project managers, especially at junior or mid-level, face challenges with:
- Don't know structuring project's document correctly
- Don't know what is needed information that need to write on the document
- If using template on exel, they will have to spend more time editing it
- When printing it, they need to edit it again, that spend more time doing
As a result:
- Document takes longer
- Documents are incomplete or unclear
- Communicate with stakeholder is less effective
## Target Audience/Users
- Junior and middle level of Project manager
- Intern PM project manager
- BA transitioning to PM
## Product Value Proposition
- Help PM take less time than doing this on exel
- A centralize centre with supporting each phase of project
- Step-by-step guidance for PM flows
- Standard outputs with PDF document or exel document
## Core Features (MVP)
1. Project brief/Product brief Generator
- Input project information via guided question
- Export to PDF
5. RACI chart 
- Define role and responsibilities
2. Project charter Generator
- Input project information via guided question. Along with guided question is some content to detail what need to fill out
- Export to PDF
3. Project work breakdown structure
- Module/Sprint with breakdown task of each module
- Export to PDF
4. Project Gantt chart
- Breakdown task in to module and sprint with day/month/year start to end, dependencies. Systems will generate to a Gantt chart
- Export to exel
5. Budget breakdown
- Breakdown every budget in the project
- Export to exel
6. Critical Path
- Fill out the critical path for project
- Export PDF
6. Communicate Planning
- Define task, role, responsibilies and method for communicating with stakholder
- Export PDF
7. Risk register 
- Define risk and solution
- Export PDF
8. Project status
- Project status report
9. Retrospective Template
- Fill out all the question in the form
- Export PDF
10. Project Closeout Report
- Update status of project 
- Export PDF
11. Save all step accomplished by user
## User flow
1. User create a new project
2. Select the phase that they want to create document (Product brief, Planning phase, Execution phase, ...)
3. System displays guided question for that phase
4. User inputs answer
5. Click "Improve content by AI"
6. System returns refined content
7. User reviews and edits
8. Export as PDF
9. Move to next module
10. When they want to see backward, come to the achieve to see the newest version edited and choose continuous editting if needed
## MVP Scope
Included:
- 11 modules applied with 11 step that PM need to accomplish project 
- PDF or exel export 
- Basic project save

Not included (future):
- User login system
- Collaboration (multi-user)
- Integration with tools (Jira, Notion, etc.)
- Advanced analytics
- AI assistant
## Success Metrics
- User can complete a full Project Brief in < 15 minutes
- Users can generate at least 1 full planning package
- Positive feedback on usability and clarity
## Risks and Assumptions
**Assumptions:**
- Users understand basic PM concepts

**Risks:**
- Over-complication of UI
- Have not enough template as PM expected
## 🛠 Tech Stack (Planned)

- Frontend: Web App (HTML/CSS/JS or React)
- Backend: Node.js
- AI: OpenAI API
- Storage: Basic database (to be defined)
## 📊 Project Management

This product is managed using:

- Jira (Agile/Scrum for task tracking)
- GitHub (version control)
## 👤 Author

Van Anh (Anna)
## Budget
0
