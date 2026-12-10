# IITA Logbook Portal

A web-based logbook and reporting portal for internship and training activities. The project demonstrates a browser-based approach to recording entries and preparing weekly reports.

## Features

- Landing page and user authentication screens
- Logbook, entries and dashboard pages
- Weekly report generation with PDF support
- Administrative interfaces

## Technology

HTML, CSS, JavaScript, Tailwind CSS, Firebase Authentication, Cloud Firestore and jsPDF.

## Architecture

```mermaid
flowchart LR
  A[Browser] --> B[Authentication]
  A --> C[Logbook and dashboard]
  B --> D[Firebase Auth]
  C --> E[Cloud Firestore]
  E --> F[Weekly report]
  F --> G[PDF export]
```

## Getting started

1. Clone this repository.
2. Serve the folder using a local static web server (for example, VS Code Live Server).
3. Open `index.html`.
4. For authenticated functionality, use a Firebase project you are authorized to access, configure the application accordingly, and verify Firestore security rules.

Use synthetic data for demonstrations. Do not enter real staff or student information in an unreviewed deployment.

## Project status

Portfolio project. Production security, access controls and deployment have not been independently verified.

[Developer profile](https://github.com/Tense731)
