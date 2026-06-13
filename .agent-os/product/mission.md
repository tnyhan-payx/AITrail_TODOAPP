# Product Mission

## Pitch

AITrail To-Do App is a single-file browser application that helps individuals and developers manage daily tasks by providing a zero-dependency, privacy-first task manager that runs entirely in the browser with no server required.

## Users

### Primary Customers

- Individual users: Developers, students, and knowledge workers who want a lightweight task manager without accounts, servers, or installs.

### User Personas

**The Pragmatic Developer**
- **Role:** Software Developer / Technical User
- **Context:** Frequently context-switches between projects and needs a fast, distraction-free task list
- **Pain Points:** Heavy SaaS tools require accounts and sync; overkill for simple daily task tracking
- **Goals:** Capture tasks instantly, prioritize by urgency, and track what's done without friction

**The Minimalist Knowledge Worker**
- **Role:** Analyst / Writer / Student
- **Context:** Wants to stay organized without committing to a productivity platform
- **Pain Points:** Privacy concerns with cloud tools; don't want data leaving their browser
- **Goals:** Simple add/done/delete workflow, visual priority cues, due date awareness

## The Problem

### Task Management Overhead

Most task managers require sign-up, internet access, or a native install. For simple daily to-do tracking this is unnecessary overhead that creates friction and raises privacy concerns.

**Our Solution:** A single `index.html` file that runs in any modern browser with full task management — no server, no account, no dependencies. Data lives in `localStorage` and never leaves the device.

## Differentiators

### Zero-Dependency, Single-File Architecture

Unlike Todoist, Notion, or any web app requiring a backend, we provide a self-contained HTML file that can be opened directly from disk. This results in instant startup, full offline use, and complete data privacy.

### Visual Priority System

Unlike plain text to-do lists, we provide color-coded priority borders and automatic overdue detection. This results in at-a-glance task urgency without manual tagging or sorting.

## Key Features

### Core Features

- **Task CRUD:** Add, complete, and delete tasks immediately with localStorage persistence after every mutation
- **Priority Levels:** High / Medium / Low with distinct color-coded card borders
- **Due Dates:** Optional ISO date per task; overdue active tasks display the due date in red
- **Status Tracking:** `todo` / `done` with completion timestamp recorded on each task

### Supporting Features

- **Filtering:** Combined status (All / Active / Done) and priority (All / High / Medium / Low) filters with AND logic
- **Sorting:** Sort by Due Date (soonest first) or Priority (High → Low); completed tasks always sort last
- **Empty State Messaging:** Contextual messages for no tasks and no filter matches
- **Validation UX:** Shake animation on empty title submit; no invalid tasks are created
