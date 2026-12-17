# Data, configuration, and localization

Braille Transcription Ledger is a Swing desktop application backed by an embedded H2 database. The main implementation is in `src/main/java/LedgerGUI.java`; the application loads selectable values from JSON text resources and UI strings from Java resource bundles.

## Project classification values

The `json_files/` resources define the selectable categories used when entering transcription work. The project-type list includes:

- UEB literary transcription;
- UEB math/science transcription;
- Braille music transcription;
- graphics creation;
- DAISY book creation;
- large-print document creation;
- accessible document creation;
- Monarch PDF creation;
- 3D print creation;
- screen-reader scripting;
- web accessibility.

Other JSON resources cover schools, students, teachers, TVIs, subjects, delivery modes, media types, project elements, and proof status. These lists are configuration data for the application's selection controls, not a substitute for validating the project details entered in the ledger.

## Localization

The application includes English and Spanish message bundles:

- `src/main/resources/messages_en.properties`
- `src/main/resources/messages_es.properties`

When adding or changing a UI label, update both bundles so that language switching does not leave untranslated controls. Preserve the existing resource keys and use UTF-8-compatible text. Verify labels, dialog messages, and accessible names in both languages.

## Database safety

The embedded H2 database is persistent application data. The database base path can be set with `--dbpath`, `LEDGER_DB_PATH`, or `db.path` in `config.properties`; consult the main README for precedence and default locations. Back up the database before upgrades or moving it to another machine.

Do not put real student or client records in public repositories, sample fixtures, issue attachments, or screenshots. Restrict access to database files and exported PDF reports, which may contain identifying and billing information.

## Accessibility

The project includes [Accessibility.md](https://github.com/mrhunsaker/BrailleTranscriptionLedger/blob/main/Accessibility.md), documenting keyboard operation, screen-reader considerations, themes, and localization. The application source uses Swing accessibility APIs and accessible labels/descriptions. Test the actual packaged build with the intended Java runtime, screen reader, and operating system; static documentation alone does not establish conformance.