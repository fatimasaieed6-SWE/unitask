# 📚 UniTask

**Make every study session count.**

UniTask is a web app that helps university students organize their tasks, track deadlines and decide what to work on first. It was built as a project for the SW332 course.

## ✨ Features

- **Task management:** add, edit and delete tasks with a title, description, due date, course, priority and status
- **Deadline countdown:** see the time left for each task, with overdue tasks highlighted and listed first
- **Dashboard:** task counts by status, overdue tasks and completion percentage
- **Smart suggestions:** the next three tasks to work on, ranked by priority and deadline, with a study duration and start day
- **Workload warning:** get alerted when two or more high-priority tasks are due within 3 days or overdue
- **Course filter:** show the tasks of one course, all courses or tasks with no course
- **Responsive design:** works on desktop and mobile screens

## 🧠 How suggestions work

Each unfinished task gets a score: **priority weight × urgency weight**. Higher scores come first.

| Priority | Study session | Start before the deadline |
|---|---|---|
| High | 90 minutes | 3 days |
| Medium | 60 minutes | 2 days |
| Low | 30 minutes | 1 day |

## 🛠️ Built with

HTML, CSS and vanilla JavaScript. No frameworks or installation needed.

## 🚀 Getting started

1. Download or clone this repository.
2. Open `demo.html` in your web browser.

> **Note:** Tasks are saved in your browser (`localStorage`), so they are not synced between devices.

## ✅ Tests

Open `tests.html` in your browser to run the 77 logic checks.

## 📁 Project structure

| File | Description |
|---|---|
| `demo.html`, `style.css` | Main page and styling |
| `store.js` | Saving and loading tasks |
| `tasks.js` | Adding and validating tasks |
| `dates.js`, `status.js`, `course.js`, `priority.js` | Task fields |
| `countdown.js`, `countdown-ui.js` | Deadline countdown |
| `edit.js`, `edit-ui.js` | Editing tasks |
| `delete.js`, `delete-ui.js` | Deleting tasks and messages |
| `sort.js` | Overdue-first ordering |
| `dashboard.js`, `dashboard-ui.js` | Dashboard |
| `suggestions.js`, `suggestions-ui.js` | Study suggestions |
| `tests.html`, `tests.js` | Logic checks |

## 👩‍💻 Team

- Fatimah ALMshal
- Zainab Al Senan
- Fatimah ALShamlan
- Asayel Alqahtani
