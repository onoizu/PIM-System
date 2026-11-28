# 📝Personal Information Manager

A local command-line app for notes, tasks, events and contacts. Keep different
record types in one collection, find them with Boolean search expressions, and
save your data to a `.pim` file. 
The application runs offline and uses only the
Java standard library.

## What it does

- Create, display, update and delete records using stable numeric IDs.
- Search by record type, text or time, with `&&`, `||`, `!` and parentheses.
- Update several fields together. If a value is invalid, the whole edit is rejected.
- Save and restore the collection, including record IDs and the next available ID.
- Ask before overwriting a file, loading over unsaved changes or exiting with unsaved data.

Event alarm times are stored for display and search; the app does not send notifications.

## Get started

Install JDK 17 or later. On macOS or Linux, run these commands from the project root:

```bash
./scripts/build.sh
java -jar build/pim.jar
```

In IntelliJ IDEA, open the project folder, select an installed JDK, and run
`app.Main`. Use the project root as the working directory.

At the `pim>` prompt, try:

```text
create note text="Book a meeting room"
create task description="Prepare meeting agenda" deadline="2026-11-20 09:00"
search type = task && description contains "meeting"
update 2 deadline="2026-11-20 10:00"
print 2
save "organizer.pim"
exit
```

These IDs assume a fresh session. Use the IDs returned by the app in your own session.
Type `help` for commands or `help search` for search syntax. Text matching is
case-sensitive, and times use `yyyy-MM-dd HH:mm`. Data stays in memory until
you explicitly save it.


## Architecture

The app follows MVC, with the model independent of console input and output:

- **Model** (`model`): records, field validation, ID allocation, search criteria and file storage.
- **Controller** (`controller`): command parsing, operation dispatch, confirmations and unsaved state.
- **View** (`view`): terminal input, prompts and formatted output.
- **Entry point** (`app.Main`): constructs the services and starts the command loop.

Records are immutable. Updates construct and validate a replacement before
changing the collection. Search expressions are parsed into a criterion tree;
matching records are returned in ID order. Loading validates the complete file
before replacing the active collection. Saving writes a temporary file before
replacing the destination.

## Build and test

```bash
./scripts/test.sh
```

The script rebuilds the app and runs 28 model tests and 7 console tests.
JUnit and Hamcrest are bundled in `lib/test/` for offline testing; the running
application has no external dependencies. The source is under `src/main/java/`,
and tests are under `src/test/java/`.
