# Design

## User Stories & Acceptance

- **Primary User:** University students who work part-time while managing multiple courses, assignments, deadlines, and changing work schedules.
- **Secondary Stakeholders:** University students without jobs, teaching assistants, instructors, and the development team.

---

### User Stories (EPIC → Stories)

> **Note:** An EPIC is a large goal broken into multiple user stories.

**EPIC: Student Schedule and Deadline Management**  
The main goal is to help students organize their academic deadlines and create realistic weekly study schedules around their personal commitments.

- **User Story 1:** As a university student, I want to upload my course syllabus and have the web app automatically extract the important assignment deadlines so that I can see all my upcoming deadlines in one place without having to enter them manually.
- **User Story 2:** As a student who works part-time, I want to enter my weekly work shifts and have the app suggest study times around them so that I can balance school and work more efficiently.
- **User Story 3:** As a university student, I want to receive reminders for upcoming assignment deadlines so that I have enough time to complete my work instead of leaving it until the last minute.

---

### Acceptance Criteria (Given / When / Then)

#### Story 1: Upload Course Syllabus and Extract Deadlines
- **Given** I am on the course upload page, **When** I upload a supported syllabus PDF, **Then** the web app should extract and display the detected course information, assignment names, and due dates.
- **Given** the web app extracts deadlines from my syllabus, **When** a date is missing or uncertain, **Then** the web app should flag it so I can review and correct it before saving.

#### Story 2: Create a Weekly Study Schedule
- **Given** I have entered my work shifts and academic deadlines, **When** I generate my weekly schedule, **Then** the web app should suggest available study blocks around my work shifts and other commitments.
- **Given** my work schedule changes, **When** I update my shifts, **Then** the web app should adjust the suggested study blocks to reflect my new availability.

#### Story 3: Assignment Reminders
- **Given** I have saved an assignment deadline, **When** the deadline is approaching, **Then** the web app should send me a reminder before the due date based on my notification settings.
- **Given** I have completed an assignment, **When** I mark it as completed, **Then** the web app should update its status so that it is no longer displayed as an incomplete task.

---

### Non-Functional Requirements

- **Accessibility:** The web app should have readable text, clear navigation, sufficient colour contrast, and a responsive design that works on both mobile phones and desktop computers.
- **Performance:** The web app should load its main pages within approximately 3 seconds under normal conditions. Deadline extraction should provide results within a reasonable time.
- **Privacy/Security:** The web app should protect uploaded syllabi and user information. It should use secure authentication where applicable and should not expose personal information to other users. Sample data should be used during development and testing.
- **Reliability:** The web app should accurately save deadlines and schedules. If AI extracts an incorrect or uncertain date, users should be able to review, confirm, and edit it before saving.

---

### Assumptions & Dependencies

- Users will have access to an internet connection and a device with a web browser.
- Users will upload course syllabi in a supported PDF format.
- AI-based date extraction may occasionally make mistakes, so users must be able to review and correct extracted information.
- Users will manually enter their work shifts because work schedules may change weekly.
- Email reminders will depend on a working email notification service.
- The web app will work alongside eClass rather than replacing it.
- The development team will use sample student information and course data for testing.

## Architecture & Components

### Context

This document covers the high-level system architecture, core components, and technical scope for **StudyShift AI**. Based on our Team Project Proposal, StudyShift AI is a responsive web application built on Wix that works alongside eClass to extract assignment deadlines from uploaded syllabus PDFs, flag missing or uncertain dates for student review, and build weekly study schedules around changing work shifts.

### Content

#### System Architecture Overview

- **Wix Frontend (Pages & UI Components):** A responsive Wix site accessible on both phones and desktops with three main views (**Upload & Shifts**, **This Week / Check Deadlines**, and **My Week Plan**) designed for quick 10–30 minute planning sessions between classes and shifts.
- **Wix Backend & AI Integration (Velo):** Handles syllabus PDF uploads, sends an AI API request to extract course names, assignments, and due dates, flags missing or uncertain dates for user review, and runs scheduling logic to place study blocks in free time around work shifts.
- **Wix CMS & Automations:** Stores sample/user course outlines, verified deadlines, and weekly work shifts in Wix CMS collections, and uses Wix Automations / triggered emails to send deadline reminders 3 days and 1 day before due dates.

#### Core Components

| Component                              | Responsibility                                                                                                                                     | Inputs / Outputs                                                                      |
| :------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------ |
| **Upload & Setup Page**                | Collects syllabus PDF uploads and optional weekly work shifts (day, start time, end time), keeping shift entry optional for students without jobs. | **In:** Syllabus PDF + shift times → **Out:** Stored file & shift records in Wix CMS  |
| **AI Syllabus Parser (Velo + AI API)** | Reads uploaded syllabus PDFs to extract assignment names, courses, and due dates, flagging missing or uncertain dates.                             | **In:** Syllabus PDF → **Out:** Extracted deadlines + review flags                    |
| **Deadline Review View ("This Week")** | Displays extracted deadlines sorted by soonest so students can confirm, add, or edit any flagged dates before saving.                              | **In:** Parsed deadlines → **Out:** Verified deadline items in Wix CMS                |
| **Weekly Schedule Generator**          | Places study blocks into free time slots around work shifts and updates the schedule when shifts change.                                           | **In:** Verified deadlines + work shifts → **Out:** Conflict-free weekly study blocks |
| **Week Plan & Task Tracker**           | Displays the weekly study and shift schedule and lets students mark assignments as Done to stop further reminders.                                 | **In:** Weekly plan + Done status updates → **Out:** Updated task status in Wix CMS   |
| **Email Reminder Automation**          | Sends automated reminder emails 3 days and 1 day before saved assignment deadlines.                                                                | **In:** Verified deadlines + task status → **Out:** Reminder emails                   |

#### Scope Boundaries (v1 vs. Later Versions)

- **Included in v1 (MVP):** Wix web app, syllabus PDF upload, AI deadline extraction with human review, manual shift entry, weekly study block scheduling, and 3-day / 1-day email reminders.
- **Planned for Later Versions:** Direct eClass calendar import (with full assignment details), "Ask my notes" search over uploaded PDFs, and Google Calendar sync.

### Decisions (if any)

- **Build on Wix as a Standalone Responsive Web App:** Chosen so we can deliver a working web app with built-in file uploads, CMS storage, and email automations without managing separate backend servers — Group 1, Nov 6, 2026
- **Human-in-the-Loop Date Verification:** AI never saves deadlines automatically; missing or uncertain dates are flagged for student review and confirmation before scheduling — Group 1, Nov 6, 2026
- **Optional Shift Entry:** Work shift input is kept optional so full-time students without jobs can still use the deadline tracker — Group 1, Nov 6, 2026

### Next Steps

- [ ] Draw and attach a lightweight system architecture diagram showing the Wix pages, Velo/AI syllabus parser, CMS collections, and email automation flow (Rediet, Ankush, Celia, Romina & Zaki, Dec 2, 2026)
- [ ] Confirm the external AI extraction service and Wix Automation configuration for the 3-day and 1-day deadline reminders (Rediet, Ankush, Celia, Romina & Zaki, Dec 3, 2026)
- [ ] Review component inputs and outputs alongside `data-content.md` and `user-stories.md` to ensure everything aligns before the Design Proposal submission (Rediet, Ankush, Celia, Romina & Zaki, Dec 3, 2026)

## Data & Content

### Context
This section describes the data that StudyShift AI collects, stores and shows, and the content students see on screen. StudyShift AI is a web app for university students who work part-time. A student uploads course syllabi (PDF) and enters their work shifts. The AI extracts assignment deadlines, and the app builds a realistic weekly study plan around the shifts, with reminders before each deadline. The sections below cover the data sources, the main data items, how data flows through the app, the on-screen content, and the privacy rules for handling student data.

### Content

#### 1. Data sources (where data comes from)
| Source | How it enters the app | Status |
| --- | --- | --- |
| Course syllabus (PDF) | Student uploads a supported PDF; AI extracts course info, assignment names and due dates | Core feature (Now) |
| Work shifts | Student types them in (day, start time, end time); entered manually because shifts change every week | Core feature (Now) |
| eClass calendar export link | Student pastes the link so events and their full details come in automatically; syllabus PDF upload stays as a backup | Planned change from Lab 3 peer feedback; not in the prototype yet |
| Student notes (PDFs, docs) | Uploaded for the "Ask my notes" search | Later version |
| Google Calendar | Sync of events and study blocks | Later version |

#### 2. Main data items
| Item | Fields | Notes |
| --- | --- | --- |
| Student account | Login details; email address for email reminders; notification settings | Uses secure authentication where applicable. Data is visible only to the student who uploaded it. |
| Course | Course name/code (from the syllabus) | Extracted by AI, then confirmed by the student |
| Assignment / Deadline | Assignment name, course, due date, status (incomplete / done), "Check this" flag for uncertain dates | Listed sorted by soonest due date. Marking "Done" stops reminders. |
| Deadline detail (planned) | Full details from the eClass calendar event | Each deadline will open a detail card (Lab 3 peer feedback) |
| Work shift | Day, start time, end time | Student can add, edit and delete. Shown in a different colour from classes. |
| Study block | Linked assignment, time slot | Placed only in free time, never over a class or shift. Each assignment due this week gets at least one block before its due date. |
| Reminder | Linked assignment, send time, channel (email or browser notification) | Sent 3 days and 1 day before each deadline, based on notification settings. Stops once the assignment is marked Done. |
| Notes (Later) | Uploaded files; answers with the source file shown | Answers in under 10 seconds with the source file listed |

#### 3. Data flow
1. The student uploads a syllabus PDF and enters work shifts.
2. The AI reads the PDF and extracts the course, assignment names and due dates. Any date it is unsure about is flagged for review.
3. The student reviews, corrects and confirms the deadlines (Check your deadlines screen). Nothing is saved before this review.
4. Confirmed deadlines and shifts are saved. The app builds a weekly plan with study blocks in free time (Your week plan screen).
5. Reminders are sent 3 days and 1 day before each deadline. When the student marks an assignment "Done", its reminders stop.
6. If the student's shifts change, they edit them and the study blocks update without redoing the plan.

#### 4. On-screen content 
The prototype is a low-fidelity grayscale mobile flow (390 × 844) with three screens:
- **Upload:** the student uploads course outlines and adds work shifts.
- **Check your deadlines:** the deadlines the AI found, with a "Check this date" flag on uncertain dates so the student can fix them.
- **Your week plan:** study blocks shown in free time around the shifts.

Reusable components: Primary button, Back link, Progress bar, Option row and Deadline row. Following Lab 3 peer feedback, the content uses larger text and more spacing. The app should work on both phone and desktop screens.

#### 5. Data quality and performance targets
- Deadline list shown within 30 seconds of a syllabus upload finishing.
- Main pages load within about 3 seconds under normal conditions.
- AI date extraction can make mistakes, so students can review, confirm and edit every extracted date before saving.
- Only supported PDF syllabi are accepted.

#### 6. Privacy, ethics and data handling
- We use only made-up sample students, course outlines and work schedules during development and testing. No real personal data is used.
- In a real version, uploaded syllabi and schedules would be stored securely and visible only to the student who uploaded them. Personal information is not exposed to other users.
- The app is a planning helper. Students stay responsible for checking official deadlines on eClass.
- Shift entry is optional, so students without jobs can still use the app.

#### 7. Assumptions and dependencies
- Students have internet access and a device with a web browser.
- Email reminders depend on a working email notification service.
- The app works alongside eClass and does not replace it.

### Decisions (if any)
- Use sample data only for development and testing — Team
- Syllabus PDF upload with AI extraction is the main data source; eClass calendar import is added based on peer feedback — Team
- Uncertain extracted dates are flagged, and the student confirms before saving — Team
- Work shifts are entered manually by the student — Team
- "Ask my notes" and Google Calendar sync are moved to a later version — Team

### Next Steps
- [ ] Confirm the final field list for Assignment, Shift and Reminder with the Architecture owner
- [ ] Add the eClass full-detail fields to the Deadline data once the eClass import is designed
- [ ] Add a link to the Figma prototype and screenshots of the three screens 
- [ ] Review this section against the User Stories and Risks & Constraints pages for consistency

## Risks & Constraints

### Context

This document outlines the technical, operational, and project constraints for **StudyShift AI**, alongside key risks and mitigation strategies. Because StudyShift AI is built on Wix as a responsive web application for part-time working university students, we must account for AI syllabus extraction accuracy, fluctuating weekly work schedules, platform limits, and our academic timeline.

### Content

#### Technical & Project Constraints

- **Platform Scope (Wix Standalone App):** Built entirely within Wix (Wix Pages, Velo, Wix CMS, and Wix Automations) without separate custom backend servers, which limits runtime execution to Wix Velo environment limits and supported third-party API calls.
- **No Direct eClass Integration in v1:** StudyShift AI works alongside eClass rather than connecting directly to York University's eClass backend; v1 relies on student-uploaded syllabus PDFs (with direct eClass calendar link import planned for later versions).
- **Manual Work Shift Updates:** Because part-time retail/hospitality shifts change weekly and are often shared via external apps or photos, students must enter and update shifts manually in v1.
- **Development Data Privacy:** During development and testing, only synthetic/sample student profiles, course outlines, and mock shift schedules are permitted—no real student PII or personal eClass credentials may be stored.
- **Schedule & Team Constraints:** Developed by a five-person student team (Group 1) alongside full-time coursework, requiring an incremental MVP scope ahead of the December 4, 2026 Design Proposal and Winter 2027 implementation milestones.

#### Key Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation Strategy |
| :--- | :--- | :--- | :--- |
| **Inaccurate or Missing AI Date Extraction** (varied syllabus layouts, "TBD" dates, or scanned PDFs) | High | High | Enforce human-in-the-loop review on the *Check Deadlines* view; flag uncertain or missing dates so students must confirm or edit them before saving. |
| **Last-Minute Work Shift Changes** breaking a generated weekly study plan | High | Medium | Allow quick editing/deletion of shifts in the *Upload & Shifts* view and automatically recalculate free-time study blocks without wiping saved deadlines. |
| **Email Reminder Delivery Delays or Spam Filtering** (3-day and 1-day alerts) | Medium | Medium | Use Wix Automations / triggered emails with clear subject lines and display an in-app *This Week* deadline list sorted by soonest due date as a backup. |
| **External AI API Latency or Rate Limits** during syllabus parsing | Medium | Medium | Show a progress indicator during PDF upload (targeting < 30s), validate PDF file type/size before sending, and allow manual deadline entry if the API times out. |
| **Scope Creep Beyond MVP** (trying to build eClass scraping, note search, or Google Calendar sync too early) | Medium | High | Lock v1 strictly to PDF upload, date review, shift-aware study blocks, and email reminders; defer eClass calendar import and "Ask my notes" to v2. |

### Decisions (if any)

- **Mandatory Human Verification Before Saving Deadlines:** Never auto-save AI-extracted dates without user confirmation to eliminate silent scheduling errors — Group 1, Nov 6, 2026
- **Use Synthetic Sample Data Only for Testing:** Strictly avoid storing real student records or eClass logins during development to eliminate privacy and compliance risks — Group 1, Nov 6, 2026
- **Defer eClass Calendar Import & "Ask My Notes" to v2:** Keep v1 focused on core syllabus PDF extraction and shift-based study planning so the team can deliver a reliable MVP on schedule — Group 1, Nov 6, 2026

### Next Steps

- [ ] Test AI syllabus extraction on 3–5 sample course outlines with different formatting styles to document edge cases (Rediet, Ankush, Celia, Romina & Zaki, Dec 2, 2026)
- [ ] Verify Wix Velo upload size limits and API timeout thresholds so constraints match `architecture.md` (Rediet, Ankush, Celia, Romina & Zaki, Dec 3, 2026)
- [ ] Cross-check privacy and data-handling rules with `data-content.md` before the December 4 Design Proposal submission (Rediet, Ankush, Celia, Romina & Zaki, Dec 3, 2026)
