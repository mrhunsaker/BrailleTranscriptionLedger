# Braille Transcription Ledger

An accessible desktop application for tracking document-transcription projects managed by teachers of students with visual impairments (TVIs) and transcription staff. It records project and participant-related metadata, supports persistent local storage, and generates PDF reports for billing or record keeping.

[Source repository](https://github.com/mrhunsaker/BrailleTranscriptionLedger) · [Issues](https://github.com/mrhunsaker/BrailleTranscriptionLedger/issues)

## Core workflow

1. Launch the application JAR.
2. Create or select a transcription project in the Project Setup area.
3. Enter or select the relevant student, teacher/TVI, school, subject, and project details.
4. Use the application's project and tracking views to maintain the record.
5. Generate PDF reports when documentation or billing records are required.

The application initializes its embedded H2 database on first launch and reads dropdown choices from the JSON configuration files shipped with the project. No separately administered database server is required.

## Build and run

Java 17 or newer is required. Maven is the primary build system.

```bash
mvn -DskipTests package
java -jar target/*-shaded.jar
```

For more verbose logging:

```bash
java -DLOG_LEVEL=DEBUG -jar target/*-shaded.jar
```

The application also supports Gradle and Ant/Ivy build files for environments that need those tools. Maven is the recommended path unless there is a specific reason to use an alternative.

## Database location

The H2 database path can be configured. The documented precedence, from highest to lowest, is:

1. Command-line argument: `--dbpath=<path>` (omit the `.db` suffix).
2. Environment variable: `LEDGER_DB_PATH`.
3. `db.path` in `config.properties` in the application root.
4. User-home default: `~/.brailleledger/ledger`, when present.
5. `app_home/ledger` in the application root, when present.
6. Working-directory default: `./ledger`.

Example:

```bash
java -jar target/*-shaded.jar --dbpath=/data/braille-ledger
```

Use an absolute path when configuring the database on Windows or when launching from scripts with a changing working directory. Back up the database before upgrading or moving it.

## Configuration and accessibility

The project includes JSON text configuration files for selectable values and supports runtime configuration through `config.properties` and application preferences. Consult the repository README for the complete list of settings and the current UI details.

The application is designed for keyboard and assistive-technology use. Validate the workflow with the screen reader, display scaling, and operating system used in the target environment.

## Further information

The repository README includes additional build-system details, database configuration, and testing notes. For a useful bug report, include Java version, operating system, build command, launch arguments, database location (not private database contents), and logs.

## Technical and accessibility references

- [Data, configuration, and localization](data-and-configuration.md)
- [Accessibility guide](https://github.com/mrhunsaker/BrailleTranscriptionLedger/blob/main/Accessibility.md)
- [Application source](https://github.com/mrhunsaker/BrailleTranscriptionLedger/tree/main/src/main/java)


## Technical and accessibility references

- [Data, configuration, and localization](data-and-configuration.md)
- [Accessibility guide](https://github.com/mrhunsaker/BrailleTranscriptionLedger/blob/main/Accessibility.md)
- [Application source](https://github.com/mrhunsaker/BrailleTranscriptionLedger/tree/main/src/main/java)
