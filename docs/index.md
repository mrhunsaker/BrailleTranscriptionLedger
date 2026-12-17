# Braille Transcription Ledger

An accessible Java desktop application for tracking document-transcription projects managed by teachers of students with visual impairments (TVIs) and transcription staff. It records project and participant-related metadata, uses an embedded H2 database, and generates PDF reports.

[Source repository](https://github.com/mrhunsaker/BrailleTranscriptionLedger) · [Issues](https://github.com/mrhunsaker/BrailleTranscriptionLedger/issues)

## Core workflow

1. Launch the application JAR.
2. Create or select a transcription project.
3. Enter or select the relevant student, teacher/TVI, school, subject, and project details.
4. Maintain project status and related tracking information in the application.
5. Generate PDF reports when documentation or billing records are required.

The application reads dropdown choices from JSON configuration resources. No separately administered database server is required.

## Build and run

Java 17 or newer and Maven are the documented primary build requirements.

```bash
mvn -DskipTests package
java -jar target/*-shaded.jar
```

For more verbose logging:

```bash
java -DLOG_LEVEL=DEBUG -jar target/*-shaded.jar
```

## Database location

The H2 database path can be configured. The documented precedence is:

1. Command-line argument: `--dbpath=<path>` (omit the `.db` suffix).
2. Environment variable: `LEDGER_DB_PATH`.
3. `db.path` in `config.properties`.
4. User-home default: `~/.brailleledger/ledger`, when present.
5. `app_home/ledger` in the application root, when present.
6. Working-directory default: `./ledger`.

Example:

```bash
java -jar target/*-shaded.jar --dbpath=/data/braille-ledger
```

Back up the database before upgrading or moving it. Student, client, and billing records may contain sensitive personal information; protect database files and PDF exports.

## Technical references

- [Data, configuration, and localization](data-and-configuration.md)
- [Accessibility guide](https://github.com/mrhunsaker/BrailleTranscriptionLedger/blob/main/Accessibility.md)
- [Application source](https://github.com/mrhunsaker/BrailleTranscriptionLedger/tree/main/src/main/java)
- [Repository README](https://github.com/mrhunsaker/BrailleTranscriptionLedger/blob/main/README.md)
