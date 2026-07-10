# Student Enrollment Form — SCHOOL-DB

A single-page HTML/JavaScript form for enrolling and maintaining student records in the `STUDENT-TABLE` relation of a `SCHOOL-DB` database, built as a microproject to demonstrate primary-key-driven Save / Update / Reset workflows.

## Table of Contents

- [Description](#description)
- [Scope of Functionalities](#scope-of-functionalities)
- [Benefits of Using JsonPowerDB](#benefits-of-using-jsonpowerdb)
- [Examples of Use](#examples-of-use)
- [Project Status](#project-status)
- [Release History](#release-history)
- [Sources](#sources)

## Description

This project is a data-entry form for a school's student records. It captures **Roll No.** (primary key), **Full Name**, **Class**, **Birth Date**, **Address**, and **Enrollment Date**.

The form follows a strict interaction flow:

1. On page load — or after any button click — the form appears empty, with the cursor on the **Roll No.** field. Every other field and all three buttons (**Save**, **Update**, **Reset**) start disabled.
2. As soon as a Roll No. is entered:
   - If it **doesn't exist** in the database, the remaining fields unlock, the cursor advances, and **Save** + **Reset** become active.
   - If it **already exists**, the stored record loads into the form, the Roll No. field locks, and **Update** + **Reset** become active.
3. Every field is required — **Save** and **Update** validate that nothing is empty before writing to the database, and both return the form to its empty starting state afterward.

## Scope of Functionalities

- Primary-key lookup with automatic New Entry / Existing Record detection
- Field-level required validation with inline error messages
- Save (insert), Update, and Reset operations against the STUDENT-TABLE relation
- Automatic focus management, so users never have to click into the "next" field manually
- A live catalog view listing every enrolled student, with click-to-load for quick edits

## Benefits of Using JsonPowerDB

[JsonPowerDB (JPDB)](https://www.jsonpowerdb.com/) is a lightweight, real-time, REST-API-based multi-mode DBMS, and it's a natural fit for a form like this one:

- **No server setup required.** JPDB is a database server reachable purely over HTTP, so a form like this can talk to it directly from JavaScript using `fetch`/AJAX calls, without writing any server-side code.
- **Works with any programming language or none at all.** Because everything happens through a REST API, the same JPDB backend can serve this HTML form today and a PHP, Java, or Python front end tomorrow.
- **Schema-free JSON storage.** Records are stored and returned as JSON documents, so adding a new field to the STUDENT-TABLE relation (say, a phone number) needs no migration step.
- **Built-in primary-key semantics.** JPDB's key-value and document-DB modes map naturally onto this project's "does the Roll No. already exist?" check — a single `GET` by key tells you whether to branch into the Save flow or the Update flow.
- **Fast, in-memory performance.** JPDB is built on an in-memory indexing engine, so lookups and writes for a form of this size return with very low latency.
- **Multiple layers of security.** Access is gated by short-lived connection tokens rather than exposing raw database credentials to the browser.

In short, swapping this project's storage layer for JsonPowerDB turns it from a single-browser demo into a real, shareable, multi-user student record system — without standing up a traditional database server.

## Examples of Use

**Enrolling a new student**
1. Type a Roll No. that isn't on file (e.g. `1042`) and press Tab.
2. The "New Entry" stamp appears; fill in Name, Class, Birth Date, Address, and Enrollment Date.
3. Click **Save**. The record is written to STUDENT-TABLE and the form resets.

**Editing an existing student**
1. Type a Roll No. that's already on file, or click its card in the catalog below the form.
2. The stored record loads and the "On Record" stamp appears.
3. Edit any field, then click **Update** to write the changes back.

## Project Status

🟢 **Active / functional** — the core Save / Update / Reset workflow and validation are complete and working against browser storage. Migrating the storage layer to a live JsonPowerDB instance is the planned next step.

## Release History

* **v1.1.0** — Switched persistence layer to browser `localStorage` so the form runs standalone in any browser, no external services required.
* **v1.0.0** — Initial release: Student Enrollment Form with Roll-No-driven Save / Update / Reset flow, field validation, focus management, and a student catalog view.

## Sources

- [JsonPowerDB official site](https://www.jsonpowerdb.com/)
- [JPDB — REST API JSON Database, Login2Xplore](https://login2explore.com/jpdb/)
- [JsonPowerDB on GitHub](https://github.com/BeAgarwal/JsonPowerDB)
