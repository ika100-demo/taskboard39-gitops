---
spec_id: 001-persistent-tasks-in-postgres-with-web-ui
title: Persistent tasks in Postgres with web UI to view and create tasks
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks in Postgres with web UI to view and create tasks

## Problem

The taskboard39 Task API can create and list tasks, but keeps them in the memory of one process: every restart or redeploy (which happens on each merge to main in dev) loses all tasks, and two running instances would each show different lists. The website is still the bare template, so people can only reach tasks by calling the API directly. Until tasks survive a deploy and can be used from a browser, the taskboard is not usable by anyone who is not a developer.

## Stories

As a taskboard user, I want the tasks I create to still be there after the system is restarted or redeployed, so that I can rely on the taskboard as my record of what to do.
**Repos:** taskboard39-api, taskboard39-gitops

As a taskboard user, I want to see all tasks on the website, so that I do not need an API client to know what is recorded.
**Repos:** taskboard39-web, taskboard39-api, taskboard39-gitops

As a taskboard user, I want to create a task with a title and an optional due date on the website, so that I can record a task from my browser.
**Repos:** taskboard39-web, taskboard39-api

## Acceptance criteria

- **AC-001.1** Given a task created through the API with `POST /tasks` `{"title": "Buy milk", "due_date": "2027-01-15"}`, when every instance of the Task API is restarted or replaced by a new deploy, then `GET /tasks` still returns that task exactly once with the same `id`, `title` and `due_date`.
- **AC-001.2** Given the Task API backed by the database, when clients create and list tasks, then the existing task contract still holds: `201` with a server-assigned string `id`, `title` and `due_date` (`null` when omitted) on create, `422` naming the field `title` or `due_date` for invalid input with no task created, two tasks with equal content get different `id`s, and `GET /tasks` returns `200` with every task in creation order, oldest first (`[]` when none exists). (guard)
- **AC-001.3** Given the database is unreachable, when a client sends `GET /tasks` or `POST /tasks`, then the response is `503` with a JSON error body, no task is created, and the API's readiness endpoint reports not ready; when the database is reachable again, both requests succeed again without restarting the API.
- **AC-001.4** Given tasks exist, when a user opens the website's start page `/`, then it shows one entry per task in creation order (oldest first), each with its title and its due date as `YYYY-MM-DD` or the text "No due date"; given no task exists, the page shows the text "No tasks yet".
- **AC-001.5** Given the start page, when the user enters the title "Water plants" and the due date 2027-03-01 in the create form and submits it, then the new task appears in the list without a manual reload, the form is emptied, and `GET /tasks` on the API returns the task with the same title and due date.
- **AC-001.6** Given the start page, when the user submits the create form with a title that is empty, only whitespace or longer than 200 characters, then an error message is shown next to the title field, the entered values stay in the form, and no task is created.
- **AC-001.7** Given the Task API is unreachable or answers with an error, when a user opens the start page, then the page shows the message "Tasks could not be loaded" instead of the list; when a user submits the create form in that state, the message "Task could not be saved" is shown and the entered values stay in the form.

## Non-goals

- Reading a single task, editing, completing or deleting tasks (in the API or the website).
- Users, login and per-user task lists; access control on the website or the API.
- Filtering, search, sorting options and pagination of the list.
- Moving tasks that exist only in the memory of the currently running API into the database.
- Database backups and restore, and promotion to staging or prod (done with the usual promotion commands once dev works).

## Assumptions

- **A1** The system declares one Postgres database used only by the Task API; the website never talks to the database and reads and writes tasks only through the Task API (other option: the website reads the database directly; affects AC-001.4, AC-001.5).
- **A2** Tasks that exist only in the memory of the running API when the switch is deployed are not carried over and are lost, as they already are on every restart today (other option: a one-off copy into the database; affects AC-001.1).
- **A3** The website, like the API (spec 001 of taskboard39-api, A8), is open to everyone who can reach it, without login (other option: require a login; affects AC-001.4 to AC-001.7).
- **A4** The task list and the create form are both on the website's start page `/` (other option: separate pages such as `/tasks` and `/tasks/new`; affects AC-001.4 to AC-001.7).
- **A5** The website checks the title before sending (1 to 200 characters after trimming) with the same rule the API enforces, and shows the API's `422` field error the same way when one comes back (other option: rely on the API's answer alone; affects AC-001.6).
- **A6** A database outage answers `503` with a JSON error body and makes the API report not ready, and the API reconnects by itself (other option: `500`, or staying ready; affects AC-001.3).
- **A7** The list shows all tasks without a cap and without pagination (other option: show the newest 100; affects AC-001.4).
- **A8** The texts "No tasks yet", "No due date", "Tasks could not be loaded" and "Task could not be saved" are English (other option: other wording or language; affects AC-001.4, AC-001.7).

## Open questions

<!-- none -->

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-09 created
- 2026-12-09 priority P1 proposed: P1: normal bug or feature
- 2026-12-09 approved
- 2026-12-09 building
- 2026-12-09 done
