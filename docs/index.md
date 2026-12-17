# Braille Transcription Ledger

Accessible desktop application for tracking braille and accessible-document transcription projects. The application uses a Swing interface, an embedded H2 database, configurable JSON option lists, and PDF reporting.

[Source repository](https://github.com/mrhunsaker/BrailleTranscriptionLedger) · [Issues](https://github.com/mrhunsaker/BrailleTranscriptionLedger/issues)

## Build and run

The repository README is the authoritative build guide. Java 17 or newer is required; Maven is the primary supported build.

```sh
mvn test
mvn -DskipTests package
java -jar target/*-shaded.jar
```

Set and back up the database location deliberately before using the application with operational records.

## Application workflow

- **Project Setup:** create a transcription project and its initial details.
- **Project Status:** add time and project-element tracking to an existing project.
- **Projects:** review, filter, and open the folder associated with a selected project.
- **PDF report:** generate a report for a selected date range and project scope.

See [Data, configuration, and localization](data-and-configuration.md) for option files, database location, localization, and data-protection notes.

- [Sample project and report walkthrough](sample-project-walkthrough.md) — a synthetic end-to-end example covering project creation, status entry, project review, and PDF report checks.

## Accessibility and privacy

The application includes keyboard and screen-reader support features; test the packaged build with the intended Java runtime, operating system, and assistive technology. Accessibility depends on the full runtime environment, not documentation alone.

The database, project folders, and exported reports may contain sensitive student, school, and billing information. Use synthetic values in public examples and keep operational data in access-controlled locations.

## Additional resources

- [Repository README](https://github.com/mrhunsaker/BrailleTranscriptionLedger/blob/main/README.md)
- [Accessibility notes](https://github.com/mrhunsaker/BrailleTranscriptionLedger/blob/main/Accessibility.md)
- [Change history](https://github.com/mrhunsaker/BrailleTranscriptionLedger/blob/main/CHANGES.md)
