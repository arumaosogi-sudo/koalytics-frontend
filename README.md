# Koalytics — Front-End

Front-end for **Koalytics**, an emotion-driven UX evaluation platform built as a university
group project at **Mae Fah Luang University** (course: *Web Application Development*).

> **My role in this project: front-end.**
> This repository contains the interface I built. The Spring Boot back-end and the
> Google Cloud Vision integration were built by other members of the team — their
> source is not republished here. The architecture section below documents the full
> system so the front-end can be read in context.

---

## What the product does

Koalytics helps a UX researcher run a usability test and understand how the participant
actually *felt* while doing it — not just whether they finished the task.

During a test session the platform:

1. reads the participant's facial emotion through their webcam in real time,
2. logs how they interact with each task,
3. collects a **SUS** (System Usability Scale) questionnaire afterwards,
4. and turns all of it into charts on an analytics dashboard.

---

## The front-end in this repository

13 hand-built pages, ~4,700 lines of HTML/CSS/JS, sharing one visual system and one
navigation shell.

| Area | Pages |
|---|---|
| **Marketing / entry** | `login&other/` — landing (`platform.html`), solutions, resources & pricing, sign-in |
| **Projects & test sessions** | `project&test/` — project list plus a five-step test-session flow (`test01`–`test05`) |
| **Analytics** | `Analytics/Insights&Analytics.html` — emotion and usability dashboard |
| **Participants** | `Participants/Participants_Management.html` — participant records and management |
| **Settings** | `setting/Setting.html` — account and workspace settings |

### What I built into it

- **A five-screen test-session flow** (`test01` → `test05`) that walks a researcher through
  setting up a session, running it, and reaching the results — each screen keeping the
  same shell so the user never loses context.
- **An analytics dashboard** using **Highcharts** (including `highcharts-more` and the
  solid-gauge module) to present emotion data as gauges and time-based charts rather
  than as raw numbers.
- **A shared navigation shell and design system** — one header, one nav, one type scale
  and colour set repeated across all 13 pages, so the product reads as a single
  application instead of a folder of separate documents.
- **Client-side state with `localStorage`**, so a session in progress survives a page
  reload while the pages remain fully static and independently loadable.
- **Responsive layouts** built with Tailwind's breakpoint utilities (`max-w-7xl`
  containers, `md:` breakpoints, a sticky header) so the pages hold up from laptop
  down to tablet width.

### Tech used

| | |
|---|---|
| Styling | Tailwind CSS |
| Charts | Highcharts (+ highcharts-more, solid-gauge) |
| Icons | Font Awesome 6 |
| Type | Inter (Google Fonts) |
| State | `localStorage` |
| Structure | Static multi-page HTML, one shared shell |

`src/` holds an early React scaffold (`App.jsx`, `Dashboard.jsx`, `Login.jsx`,
`components/ProjectList.jsx`) from the start of the project, before the team settled on
delivering the front-end as static pages against the Spring Boot back-end. It is kept
here as part of the project's history — the shipped interface is the HTML above.

---

## Full system architecture (for context)

```
   Browser
      │
      │  webcam frames + form data
      ▼
┌──────────────────────┐        ┌────────────────────────────┐
│  Front-end            │  REST  │  Spring Boot API           │
│  (this repository)    │◀──────▶│  controller / service /    │
│  Tailwind · Highcharts│        │  repository / model        │
└──────────────────────┘        └─────────────┬──────────────┘
                                              │
                          ┌───────────────────┼───────────────────┐
                          ▼                                       ▼
              ┌────────────────────────┐            ┌──────────────────────┐
              │ Google Cloud Vision API│            │ MySQL (JPA/Hibernate)│
              │  facial analysis        │            │  H2 in development   │
              └────────────────────────┘            └──────────────────────┘
```

**Back-end (built by teammates):** Java + Spring Boot (Web, Data JPA, Actuator), Hibernate,
MySQL in production with H2 in development, Thymeleaf, and the Google Cloud Vision
integration for facial analysis. Domain entities cover users, projects, project
collaborators, questionnaires, test sessions, facial data and emotion results.

---

## Running it

The pages are static — no build step.

```bash
# any static server works, for example:
npx serve .
```

Then open `login&other/platform.html`.

The dashboards render with sample data so every page can be viewed without the back-end
running. To use it against the live API, start the Spring Boot service and point the
fetch calls at it.

---

## Quality approach

The team documented its quality process separately for the *Software Process & Quality
Assurance* course, covering the ISO/IEC 25010 quality model, quality gates (100% unit
test pass, ≥80% coverage on critical modules), defect density, and performance targets —
emotion detection under 1.5 s and UI response under 400 ms.

---

## Team

A six-person team at Mae Fah Luang University:
Sai Saing Wan · Naw Hsar Pwint Oo · Danielle Jerick M. Jusayan · Withuwit Ninphan ·
**Nitiphum Hongson** · Theint Pyae Pyae Tun

---

## Author of this repository

**Nitiphum Hongson** — Software Engineering student, Mae Fah Luang University
📧 aruma.osogi@gmail.com · [github.com/arumaosogi-sudo](https://github.com/arumaosogi-sudo)
