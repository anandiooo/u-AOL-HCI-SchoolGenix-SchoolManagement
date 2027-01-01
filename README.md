# SchoolGenix

An all-in-one school management website prototype, with a separate dashboard for each role.

Final project (AOL) for Human-Computer Interaction at BINUS University.

> This is a front-end prototype for an HCI project. It has no backend, so the data is static.

## Roles

| Role | Pages |
|---|---|
| Admin | Dashboard, student management, teacher management |
| Principal (*kepala sekolah*) | Dashboard, schedule, users |
| Teacher (*guru*) | Dashboard, classes, schedule |
| Student (*siswa*) | Dashboard, classes, schedule |
| Parent or guardian (*wali*) | Dashboard, grades, schedule |

There's also a landing page, a login page, a role selection page, and an AI chat component.

## Tech stack

HTML, CSS, JavaScript, and Chart.js. There's no build step.

## Getting started

Run a local server from the repo folder, so the shared components load properly:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Project structure

```text
index.html           Landing page
login.html           Login page
select.html          Role selection
pages/               One folder per role
assets/components/   Shared parts: AI chat, logout modal
assets/js/           Page scripts
```
