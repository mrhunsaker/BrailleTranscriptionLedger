# Sample project and report walkthrough

This walkthrough follows the application's Project Setup, Project Status, Projects, and PDF-report workflow. All names and values below are fictitious placeholders. Use the walkthrough to learn the interface; do not use real student or client details in public documentation or test data.

## Before entering data

1. Build and launch the application using the current [README instructions](https://github.com/mrhunsaker/BrailleTranscriptionLedger/blob/main/README.md).
2. Confirm the database location and back it up before testing or migrating existing records.
3. Review the selectable options loaded from `json_files/` (students, teachers, TVIs, schools, subjects, media types, delivery modes, project types, project elements, and proof status).
4. For a demonstration, select only clearly synthetic entries or create a local test database. Do not modify the real operational database to follow this example.

The application persists records in an embedded H2 database. Its project setup flow also creates project folders under `app_home/projects/<sanitized-name>`; keep the database and project files in a location with appropriate access controls.

## Step 1: create a project

Open **Project Setup** and populate the fields with a synthetic example:

| Field | Example placeholder |
|---|---|
| Project name | `DEMO - Sample Accessible Document` |
| Student | `Demo Student (Fictional)` |
| Teacher | `Demo Teacher (Fictional)` |
| TVI | `Demo TVI (Fictional)` |
| School | `Demo School` |
| Subject | `Science` |
| Media type | Choose a configured demonstration option |
| Notes | `Synthetic walkthrough record; no real student data.` |

Choose values that actually exist in the local JSON option lists. The labels above illustrate the kind of information represented; they are not guaranteed to be present in the repository's configured lists.

Press **Submit** beneath the form. The application creates the project record and its initial details, creates the corresponding project folder, and stores the folder path with the project. The submit flow also consolidates the database into the application `app_home` location as documented in the README.

Check the status bar for feedback. If submission fails, correct the displayed validation or database issue before retrying; do not repeatedly submit and create duplicate test records.

## Step 2: add project-status work

Open **Project Status** and select the demonstration project. Add a tracking entry for a discrete project element, using the available configured element and status choices.

For a local test, use a small, clearly labeled synthetic time value and a note that describes the demonstration task. The application records project work and completion information in the ledger. Use the same time unit consistently in the records you intend to summarize.

Before adding an entry, verify the selected project. A status entry attached to the wrong project can contaminate later project views and reports.

## Step 3: review the Projects view

Open **Projects** and locate the demonstration project. Use the table's available filtering or sorting controls to find it. Select its row and use **Open Project** to open the associated folder in the operating system's file manager.

Confirm that the folder corresponds to the intended project. Keep source documents and generated deliverables in the approved project location, and do not place unrelated personal or student information in the folder.

## Step 4: generate a PDF report

Use the application's PDF report control and select the intended date range and project scope. The report is generated from the ledger's stored records; review the selected dates and project selection before generating it.

After generation:

1. Open the PDF and confirm that the project and date range are correct.
2. Check that the listed work entries match the ledger.
3. Review totals, labels, and page layout.
4. Store the PDF only in an approved location with appropriate permissions.
5. Treat the PDF as sensitive: it may contain identifying, educational, or billing information.

The exact report contents depend on the records and report filters selected in the running application. This guide does not claim that a blank test database will produce a particular report layout or totals.

## Step 5: clean up the demonstration

If you used a separate test database, close the application and remove or archive the test database and generated project folder according to your local test-data policy. Do not delete or overwrite the production database as part of this walkthrough.

## Data protection and operational cautions

The application's option files and database may contain student, teacher, school, and project details. Public repositories, screenshots, issue reports, and example fixtures should contain synthetic values only. Restrict database backups, project folders, and exported PDFs to authorized users. Follow applicable organizational rules for consent, retention, access, and secure disposal.

For database-path precedence, backup guidance, and build commands, see [Data and configuration](data-and-configuration.md) and the [repository README](https://github.com/mrhunsaker/BrailleTranscriptionLedger/blob/main/README.md).
