# ANMS v0.36 — AI-Native Minimal Spec Template

ANMS (AI-Native Minimal Spec) is a minimal spec template. A person presents a concept, an AI writes a spec from the concept, and an AI in a session separate from the writer's session reviews the spec.

The section "Operations" near the end of ANMS defines the roles of people and the AI and how to proceed with the work. The writer shall write in a spec only the Spec Header (three lines) and the sections of Chapters 1 to 7 with the Appendix, and shall follow the rules of each section. The writer shall keep out of the spec the text of ANMS (Common Rules, Chapter Structure, the lead text of Section Structure, the section tables, rules, and examples of each chapter, the EARS Syntax Patterns table, and the strength table) and everything from Operations on. The writer shall copy the Chapter 7 table and the test matrix of 6.1. In the Chapter 7 table, the writer shall leave the verdicts and the evidence empty. The writer shall fill in the test matrix for the project. In 4.1, the writer shall write the legend in use.

## Spec Design Principle: STFB (Stable Top, Flexible Bottom)

ANMS orders the chapters by the Stable Dependencies Principle (SDP): upper chapters change less, and lower chapters change more. A change in a lower chapter leaves the upper chapters unchanged.

---

## Common Rules

The following four sections hold writing rules for all chapters. Like a requirement sentence, a rule of ANMS carries strength only through the keywords of the strength table in Chapter 3 (`shall`, `should`, `may`, `shall not`, `should not`). A sentence without a keyword explains and carries no strength. In ANMS, "the writer" means the person or the AI who writes the spec. A keyword inside an example or a sample requirement sentence belongs to the example and carries no strength of an ANMS rule.

### Sentence Rules

- The writer shall not use "etc.", "and so on", or "and the like". The writer shall show examples with "Example:" at the start of a sentence and "example:" inside parentheses.
- The writer shall not use "it", "its", "this", "these", "they", "them", "their", or "itself" in any role, and shall not use "that" or "those" as a demonstrative (example: "that value", "those rules"). The writer may keep the listed words inside a full name of a principle (example: "Keep It Simple, Stupid") and inside a glossary term. The writer may use "that" as a relative pronoun ("the value that the user enters") or a conjunction ("verify that the balance is positive"). The writer shall write the name of the thing.
- Except in imperative sentences, every sentence shall have a subject and a verb (a requirement sentence included). If the verb is transitive, the sentence shall also have the object. The rule excludes verb phrases of Purposes and Challenges, headings, and table item names, because verb phrases, headings, and table item names are not sentences. In a rule of ANMS whose subject is the writer, the rule may leave the subject unwritten.
- The writer shall put one strength keyword (`shall`, `should`, or `may`, with or without `not`) and one main verb in one requirement sentence. The writer shall split a series of responses to one trigger into one requirement per response. When the order matters, the writer shall write the previous response as an event in the When of the next requirement (example: "When the system has recorded the transfer, the system shall notify the user of the completed transfer."). For a requirement which applies while a state from the previous response continues, the writer shall write the state in While.
- The writer shall use the active voice only. As an exception, in a requirement sentence, the writer may keep the passive `<feature> is included` of `Where <feature is included>` in the EARS patterns (Optional Feature and Complex), because the words belong to the pattern. The writer shall write the When, While, and If clauses and the main clause in the active voice.
- Except in the cases below, the writer shall write the alternative action instead of a negative form (example: "The system shall mask the password before writing the password to the log.").

Cases in which the writer may use a negative form:

- The whole target and the negated part are fixed, and the negative form reads more clearly (example: "The system shall not show the admin screen to any user other than an administrator.").
- A test checks the absence of an event (example: Gherkin `But`).

The writer shall copy code blocks, identifiers, quotations of a person's words, and the text which the product shows on screen exactly as written. The Sentence Rules exclude the copied text. The writer shall apply the Sentence Rules to the step sentences of Gherkin.

### IDs and Bidirectional Traceability

- Assigning IDs:
  - The writer shall write each ID as `PREFIX-number` (example: `CH-1`, `FR-1234`). The writer shall start the numbers at 1 (exception: `ADR-0` in 4.6), with no leading zeros and no upper limit. In ANMS, `xxx` (example: `FR-xxx`) stands for the number, not for a fixed number of digits. The writer shall give the IDs of records outside the spec (example: change requests `CR-xxx`, review findings `RVF-xxx`, records of a person's ruling, except a ruling kept in an ADR of 4.6) the same form, and shall list the prefixes in the ID registry. The project shall decide the place and the prefix of the records, and shall write the place of the records in `section`.
  - The writer shall keep each ID fixed after assignment. The writer shall retire the number of a removed or skipped ID permanently. The number and the order of the items are independent.
  - The writer shall keep each ID which an earlier template assigned (example: `FR-001`) in the original form, and shall give the form of ANMS to each new ID. The writer shall not give a new ID a number equal in value to the number of an earlier ID (example: with `FR-001` to `FR-005` present, the next new ID is `FR-6`). The writer shall change an earlier prefix once, and only when the earlier prefix has the same letters as a prefix with another meaning in ANMS, and shall keep the numbers (an exception to keeping each ID fixed). The writer shall choose letters for the new prefix which collide with no prefix of ANMS, shall list the new prefix in the ID registry, shall find, with the search in "Finding children", each place which writes an earlier ID, and shall fix each place.
  - In design (Chapter 4) and detailed specification (Chapter 5), the writer may use a name unique within the spec as the ID (example: component name, API path, the pair of a state machine name and a state name). The writer shall give IMPS IDs to the Chapter 5 implementation specifications (IMPS: Implementation Specification).
  - The writer shall not give an ID to code.
- Chain (the parent on the left):
  - Purposes ← Issues ← Challenges ← Goals ← use cases ← requirements ← design (Chapter 4), detailed specification (Chapter 5), implementation, and tests. The writer may also write an IMPS of the detailed specification as the parent of an implementation or a test. Some links skip a level (the Parent ID columns of the tables of Chapters 1-3 and "Parents and children" define the parents each item can take).
  - The writer shall place a Use Case Flow (UCF) between Goals and use cases only to group connected use cases.
  - The writer shall keep Background, Analysis, Approach, Scope, Constraints, Limitations, Glossary, the JSON of the UI text, Notation, 4.1 Architecture Concept, 4.3 File Structure, 5.x Configuration, Decisions (ADR), Open Items, and Appendix A.1, A.2, and A.4 outside the chain, as items without a parent.
  - The writer shall not use a ruling ID (the ID of the record of a decision which a person made) or a decision ID as a parent. For a requirement, the writer should write the ruling ID or the decision ID in the Basis column of the requirement table.
- Parents and children:
  - A child shall hold one or more IDs of the parents the child derives from.
  - A parent shall not hold child IDs (except the use cases which a UCF diagram shows).
  - A requirement sentence which refers to a table item name or a JSON key makes a reference, not a parent-child link.
  - The writer shall write a use case or a requirement as the parent of a design or a detailed specification (for a use case, the writer shall write the use case ID; example: `UC-10`). The writer shall write a use case, a requirement, or an implementation specification (IMPS) as the parent of an implementation or a test. The traces (the column for parent IDs) of an IMPS shall include one or more requirements. An implementation or a test with an IMPS as the parent also counts as an implementation or a test of the requirements which the IMPS traces. A use case mark (`UC-xxx.OK`, `UC-xxx.RJn`, with n starting at 1) also serves as a parent ID.
  - The writer shall write each parent so that the system meets the parent whenever the system meets all children.
- Number of children:
  - Each item from Purposes down to use cases (and each UCF, when present) shall have one or more children. The children of a use case are the items which hold the ID or a mark of the use case as a parent ID (example: a requirement, a scenario, a UseCase of 4.2).
  - A requirement without child requirements shall have one or more implementations, plus one or more tests or rows in the verification method table of 6.1.
  - When the project defers the implementation of a MAY or SHOULD requirement, the writer shall keep the requirement in Chapter 3, and shall write the requirement ID and the reason in the body of 1.10 Limitations. A requirement with the ID and the reason in the body of 1.10 is an exception to the rule for a requirement without child requirements (implementations and tests). The writer shall count the exceptions by searching 1.10 for the whole ID.
  - Each implementation specification (IMPS) shall have one or more implementations and one or more tests.
  - For a requirement which inspection, analysis, or demonstration checks, the writer shall write the verification method and the verifier in the verification method table of 6.1.
- Finding children: the writer shall search all files for the whole parent ID (match up to a place where a non-digit follows the number; example: `\bFR-1(?![0-9])` matches `FR-1` and skips `NFR-1` and `FR-12`), and shall count as children only the hits in the places for parent IDs (the list below).
- Places for parent IDs:
  - Chapter 1: the Parent ID column.
  - Use cases: `traces:` at the end of the intent field.
  - Requirements: the traces column of the table.
  - UCF and the diagrams of 4.5: `traces:` directly under the heading.
  - 4.2 and 4.4: the traces column of the table of diagram elements (the writer shall keep the IDs out of the diagram).
  - Chapter 5: the traces column of the definition tables (except 5.x Configuration and 5.x State Management; a state transition table traces through the table of diagram elements of 4.4) and the implementation specification tables (in JSON Schema and OpenAPI, `traces: <ID>` at the end of `description`; for `CREATE TABLE`, `traces: <ID>` in the SQL comment just before the statement).
  - The verification method table of 6.1: the requirement ID column. The case tables of 6.x: the traces column.
  - Code: a comment only at each place which implements a behavior of the spec (example: a public function of a UseCase, a function on the public interface of a component, a function which implements an implementation specification) and in each test (example: `// Spec: FR-12`). Other code inherits the parent of the caller. A prompt file in the product which an AI reads at run time (example: `SKILL.md`) also counts as a place which implements a behavior. In a prompt file, the writer shall write `<!-- Spec: FR-12 -->`.
  - Scenarios: tags (example: `@UC-1.OK`).
- The writer shall separate two or more parent IDs with `, ` (example: `UC-10.OK, GL-4`).
- In `// Spec:` and `<!-- Spec: -->`, the writer shall write only IDs from the spec body.

### Machine-Readable Sources (JSON)

- Location: the writer shall keep JSON in files separate from the spec, and shall write the location of each JSON file in the section which holds the matching table. For JSON without a table (example: the UI text), the writer shall write the location in Appendix A.x. The writer shall write the location of the ID registry in Appendix A.4.
- Source of truth: when both JSON and a table exist, the JSON is the source of truth; the writer shall generate the table from the JSON. With a DB in place of JSON, the DB is the source of truth; the writer shall generate the table from the DB.
- Key form: the writer shall write keys in camelCase. The camelCase rule applies to the JSON whose keys ANMS defines (the glossary, the ID registry, the state transition table, and the UI text) and to the JSON of 5.x Configuration (except the language-tag keys). In the JSON whose keys ANMS defines, a key which the project adds shall start with `x` in camelCase (example: `xOwner`). The definition of the data format (example: JSON Schema, XSD, `CREATE TABLE`) defines the form of the keys in the data which the product stores or exchanges.
- Text for each language: the writer shall use the language tag (BCP 47) as the key (example: `{ "en": …, "ja": … }`). A text which the product shows in two or more languages and a text of the glossary shall hold `en`, and the `en` text shall be the source of truth. A text which the product shows in one language only (except a text of the glossary) may hold only the key of the language which the product shows.
- The project shall keep the following JSON:
  - The format of data to store or exchange: JSON Schema (the writer may write an API in OpenAPI). The writer shall write the shape of a DB table as a table or as `CREATE TABLE`; a DB table needs no JSON Schema. The writer shall write a format other than JSON in the schema language of the format (example: XSD for XML, a column table for CSV, ABNF for a custom text format). When an external standard defines the format, the writer shall cite the name and the version of the standard (example: CommonMark 0.31.2), and shall write only what the product adds to the standard or leaves out of the standard.
  - The UI text: when the product has two or more languages (except when the project keeps the UI text only as the table of 5.x UI Elements Map). The UI text means the names of screen parts and the messages. "Rows of the UI text" below defines the form of the rows. When the project keeps the UI text only as a table, the table of 5.x UI Elements Map also serves as the place of the UI text. The project may keep a long document which the product shows (example: help) in one file per language. When the product shows the document in two or more languages, the English file shall be the source of truth.
  - The glossary, the ID registry, and the state transition table: when one reading of the spec and the product code (the source code in the product which a person or an AI writes and fixes, example: programs, styles, and markup; excluding tests, comments, blank lines, code which a tool generates, and build tools) will likely exceed about one tenth of the context window (the number of tokens which the AI in use can read at one time). The project may keep a DB in place of JSON. The rows for the external identifiers in the glossary follow the same threshold as the other rows of the glossary. As a guide, the threshold is about 5,000 lines of product code for a window of 1,000,000 tokens (one line of code takes about 10 to 12 tokens, and the spec takes about 40,000 tokens, so the total comes to about 100,000 tokens). When the AI in use has a smaller window, the project shall lower the threshold line count (example: for a window of 200,000 tokens, the threshold is about 20,000 tokens of code and spec in total; with a spec of about 9,000 tokens, the code comes to about 1,000 lines). When the project uses two or more AIs, the project shall measure by the AI with the smallest window. The decision on whether to keep JSON or a DB belongs in 1.7. At the start of the work, a person shall make the decision by the expected size of the finished product. When the person is in doubt, the project shall keep the glossary, the ID registry, and the state transition table in JSON or a DB. In 1.7, the writer shall write the estimated line count, the window size of the AI in use, and the decision on whether to keep JSON or a DB. When one reading exceeds about one tenth of the window, the AI shall offer candidates and shall ask a person, and after the person revises the decision in 1.7, the AI shall move the glossary, the ID registry, and the state transition table to JSON or a DB.
- The project should keep the following JSON:
  - The glossary, the ID registry, and the state transition table: when one reading will likely stay within about one tenth of the window (as a guide, at or below the line count of the threshold above). The project may keep the glossary, the ID registry, and the state transition table in tables alone, without JSON or a DB.
  - 5.x Configuration (name, default value, range).
  - JSON Schemas for the glossary, the ID registry, and the state transition table.
- When the project keeps JSON or a DB, the writer shall keep the glossary, the ID registry, and the state transition table in separate JSON files (separate DB tables for a DB).
- Source of names: the source of the glossary and the UI text, which the project keeps in a machine-readable form (JSON or a DB) or as tables. Only a source of names in a machine-readable form can hold provisional names ("Deciding Names" 5). Besides the terms, the glossary shall hold rows for the external identifiers (the external names which code and data use as identifiers; example: a name in a public API, a key of stored or exchanged data). The writer shall combine the identifiers for one word into one row, and shall set `key` to the camelCase form of the identifiers (example: the column name `start_date` and the API field `startDate` share one row with the `key` `startDate`). An internal name (example: a local variable, an internal function or type) shall not have a row in the source of names. "Deciding Names" in Operations defines how to decide names.
- Glossary `terms[]`:
  - Each row shall hold the keys `key` (an English word for the term; camelCase; unique), `label` (the name which documents and screens show; text for each language), and `definition` (text for each language). The writer shall not use a number as `key`.
  - Optional keys: `avoid` (rephrasings to avoid), `renames[]` (rename history), `id` (the wording ID. The writer should give a wording ID to a term which changes often. The writer shall keep the wording ID through renames. A row which a `term` of the UI text points to shall hold `id`).
  - Each row shall hold one of `checkedBasis` (the ID of the record of a person's ruling: the ruling which decides the term, or the ruling which gives the AI the authority) or `provisional` (the provisional mark; the ID of an open item). The row of a provisional name shall hold `provisional`. When the project keeps the glossary only as a table, every row shall hold `checkedBasis`.
  - When the English name in `label` is a noun or a noun phrase, the writer shall make the Japanese name a noun or a noun phrase as well, and shall express each action inside the name with a noun (example: Save Button → 「保存ボタン」, not 「保存するボタン」; Deletion → 「削除」, not 「削除する」).
  - `renames[]` shall hold one element per rename, and each element shall hold the keys `from` (the former key), `version` (the spec version which made the rename. For a glossary kept only as a table, the writer shall write the version in the Rename History column. The Rename History column records the version of each rename and does not show the current version), `reason` (text for each language), and `basis` (the ID of the record which requested the change; example: a change request, a review finding, an ADR, an open item).
  - When renaming a term, the writer shall change `key` to the new name and shall keep the former key in `renames[]`. The writer shall not reuse a former key for another term. The writer shall keep former keys out of `avoid` (`renames[]` already holds each former key, and one fact stays in one place; "Renaming Steps" in Operations holds the steps).
  - When a rename changes a key of data to store or exchange, or a name in a public API, the writer shall raise the version of the format, and shall write the handling of the former name (read the former name as the new name, or report an error) in 5.x Data Schema or 5.x API Definition. When a provisional name changes before the acceptance decision, the writer shall keep the version of the format. For a change of a provisional name before the acceptance decision, the writer shall not write the handling of the former name.
- Rows of the UI text:
  - The writer shall keep the JSON of the UI text as an array of rows, and each row shall hold the key `id` (the wording ID; unique) and one of `text` (text for each language) or `term` (for a row which shows a glossary term on screen: the `id` of the glossary row). A glossary row which a `term` points to shall hold `id`. A `term` row shall leave the name to the glossary, so the name stays in one place.
  - A `text` row which holds the name of a screen part shall hold either `checkedBasis` (the ID of the record of a person's ruling) or `provisional` (the provisional mark; the ID of an open item). When the project keeps the UI text only as a table, each row which holds the name of a screen part shall hold `checkedBasis`. For a `term` row, the glossary row shall hold `checkedBasis` or `provisional` in place of the `term` row. ANMS defines no keys for the rows of the UI text other than `id`, `text`, `term`, `checkedBasis`, and `provisional`.
  - Code shall look up the UI text by `id`.
- ID registry `prefixes[]`:
  - Each row shall hold the keys `prefix`, `standsFor` (the English words the prefix stands for), `meaning`, and `section` (the section which uses the ID; for records outside the spec, the place of the records).
  - ANMS defines no optional keys for the ID registry.
- State transition table `stateMachines[]`:
  - Each state machine shall hold the keys `name`, `states` (an array of state names), and `transitions[]` (`source`, `target`, `trigger`; every transition except the initial transition shall hold `trigger`).
  - Optional keys: `guard` and `effect` in `transitions[]`, `unhandled[]` (each element is a pair of a state and an event with no transition, and each element shall hold the keys `source`, `trigger`, and `handling`; `handling` shall hold `ignore` or `error`), and `finalStates` (an array of final state names; the writer shall also write each name in `states`). The writer shall write each optional key only when a value exists.
  - An event means a value which appears in `trigger` of `transitions[]` of the same state machine. The writer shall write every pair of a state and an event in `transitions[]` or in `unhandled[]`. The legend of the table which the writer generates from the JSON shall show `ignore` and `error`. Without JSON, the writer shall write every pair and the legend in the table as well. The every-pair rule excludes the pairs of a final state and an event. In `source` of `transitions[]`, the writer shall write only states other than final states. In the table, the writer shall mark each row of a final state with the legend mark for final states. The writer shall keep `initial` out of `states`.
  - The writer shall write `name` as `<Name>StateMachine`. The writer shall spell the name as the code definition spells the name, and unless the language fixes a notation, shall start the name with an uppercase letter for a type and a lowercase letter for a value. When both a type and a value exist, the project shall decide which name to follow and shall write the choice in 1.12 Notation.
  - The writer shall write identifiers in English. The writer shall match the key names and the initial pseudostate `initial` to UML 2.5.1; for the initial transition, the writer shall set `source` to `initial` and shall omit `trigger`.
  - The writer shall name states with adjectives or participles, and shall name events in the past tense.

### Open Items

- "How to Proceed with Open Items" in Operations defines the handling of an undecided point.
- The writer shall write open items in Appendix A.3, one per row, with the columns "ID / Undecided point / Places searched / Decider / Provisional handling (first candidate and reasons) / Tests to fix on reversal". The writer shall use `OPI-xxx` for the IDs. The writer shall not reuse an open item ID. The writer shall keep all six fixed columns in the order of the list. The project may add columns after the fixed columns. For a stopped open item, the writer shall write the first candidate and the reasons in "Provisional handling", and shall write "—" in "Tests to fix on reversal".
- The writer shall put an unimplemented mark at each stopped place and a provisional mark at each provisionally decided place, and shall write the open item ID in the mark. "Open-item mark" is the name for unimplemented marks and provisional marks together.
  - Spec: the writer shall add `(provisional: OPI-3)` at the end of each provisionally decided sentence, and `(unimplemented: OPI-4)` at the end of each stopped sentence or value.
  - "How to Proceed with Open Items" in Operations defines the form of the marks in code, tests, and prompt files, and the rules of 6.2 define the form of the marks in scenarios.

---

## Chapter Structure

| # | Chapter | Primary Notation | Stability |
| --- | -------------------------------- | ----------------------------------- | ------------------------ |
| H | **Header** | 3 lines (Version, Template, Changelog) | Updated with every change |
| 1 | **Foundation** | Natural language + Tables | Most stable |
| 2 | **Use Cases** | Tables + Sequence diagrams | Stable |
| 3 | **Requirements** | EARS + Formulas + Tables + Diagrams | Stable |
| 4 | **Architecture** | Mermaid + Tables | Moderately stable |
| 5 | **Specification** | Tables + Code blocks | Changes often |
| 6 | **Test** | Tables + Gherkin | Changes often |
| 7 | **Design Principles Compliance** | Tables | Variable (updated at each review) |
| A | **Appendix** | Free-form (A.3 and A.4 are tables) | — |

When the writer splits the spec (ANPS: AI-Native Plural Spec; "Splitting the Spec" in the ANMS Operations defines when to split), the writer shall split the spec starting from the outermost parentheses below. The three outer groups are: requirements; design, implementation, and test; checks on the spec content. When a file is still too large after the split into the three outer groups, the writer shall split the file along the next inner parentheses.

`( ( ( Ch1, Ch2 ), Ch3 ), ( ( Ch4, Ch5 ), Ch6 ), Ch7 )`

- When the writer splits Chapter 3, the writer shall split Chapter 3 by the Use Case Flows (UCF) of 2.2. The writer shall put a requirement which appears in two or more flows, and a requirement which belongs to no flow (including the non-functional requirements), in a common file.
- When the writer splits Chapter 6, the writer shall split the scenarios of 6.2 by the UCF which holds the use case under test, and shall split the scenarios of a use case which belongs to no UCF by use case. The writer shall put 6.1 and the sections from 6.3 on in a common file (example: `spec-ch6-common.md`). The writer shall add the UCF ID or the use case ID to the file name (example: `spec-ch6-ucf-1.md`).
- The writer shall name each file after the chapters inside (example: `spec-ch1-3.md`, `spec-ch4-6.md`, `spec-ch7.md`). After splitting Chapter 3 by UCF, the writer shall add the UCF ID (example: `spec-ch3-ucf-1.md`; the common file: `spec-ch3-common.md`).
- The writer shall put the Version, Template, and Changelog lines in the first file, and the appendix in the last file. At the top of each file after the first, the writer shall write the name of the first file. The writer shall keep every ID unchanged.

---

## Section Structure

The writer shall use the sections of Chapters 1-4 and Appendix A.1-A.4 with the numbers in the tables. For a section with nothing to write, the writer shall keep the heading and write "—" (except 2.2). The writer shall write one or more use cases in 2.1. In the spec, the writer shall replace 5.x and 6.x with the assigned section numbers.

### Spec Header

The writer shall write the following three lines at the top of the spec.

```markdown
**Version:** 20261115T120000Z
**Template:** ANMS v0.36
**Changelog:** spec-changelog.md
```

| Item | Rule |
| --------- | ---- |
| Version | The writer shall write the time when the change finished, in UTC, in the ISO 8601 basic format. Within the spec, the writer shall write the current version only in the Spec Header |
| Template | The writer shall write the ANMS version the spec follows |
| Changelog | The writer shall write the location of the changelog file. The writer shall keep the changelog in a file separate from the spec. For a spec in two or more languages, the writer shall keep one changelog, point to the same file from the Spec Header of every language, and keep the same version in every Spec Header |

The changelog file shall follow the rules below.

- The writer shall write one change per row, with the columns "Version / Change / Changed IDs / Basis".
- In "Changed IDs", the writer shall list added, changed, and removed IDs separately (example: added `FR-31`, changed `FR-12`, removed `FR-50`).
- In "Basis", the writer shall write the ID of the record which requested the change (example: the change request `CR-1`, the review finding `RVF-1`, an ADR ID, the open item `OPI-1`). The writer shall combine the changes up to the end of the review of the initial version into one row, and write "Initial version" as the basis. When the writer fixes the spec on the writer's own initiative after the review of the initial version, the writer shall raise one review finding before the fix, and write the ID of the finding as the basis. For a change which closes an open item after the review of the initial version, the writer shall write the open item and the answer in one sentence each in the Change column.
- After the review of the initial version, when one review changes only Chapter 7 verdicts, the writer shall combine the verdict changes of the review into one row, and write every review finding ID (example: `RVF-1`) as the basis. Without a review finding, the writer shall write "Chapter 7 review" as the basis. The writer shall set the version to the time when the change finished, as for other changes.
- The writer shall keep each row unchanged. The writer shall append each new row at the end. Until the end of the review of the initial version, the writer may rewrite the row whose basis is "Initial version" (an exception to keeping each row unchanged).
- When an existing spec moves to ANMS, the writer shall keep the earlier changelog in a separate file in the original form. The writer shall make the first row of the new changelog the migration, write the ANMS version and the location of the earlier changelog file in the Change column, and write "Template migration" as the basis. In the Changed IDs column, the writer shall write the IDs which the migration added. The writer shall not place an "Initial version" row in a migrated spec. The writer shall treat the time after the migration row as the time after the review of the initial version (the writer shall write one change per row, with the ID of a record as the basis).
- The writer shall make the version in the last row equal to the version in the Spec Header.

### Chapter 1. Foundation

Chapter 1 is the project's "North Star" and the premise for all later chapters. Chapter 1 is the most stable layer and changes least.

| Section | Name        | Content                                                                                                 | ID                            | Parent ID                  |
| ------- | ----------- | ------------------------------------------------------------------------------------------------------- | ----------------------------- | -------------------------- |
| 1.1     | Background  | The current state of the domain and the facts of the domain's problems. The writer shall write free text                | BG-xxx                        | None (outside the trace)   |
| 1.2     | Purposes    | The reasons for the project. The writer shall write verb phrases                                                            | PUR-xxx                       | None (top level)           |
| 1.3     | Analysis    | Observation, organization, comparison, and inference to derive the Issues. The writer shall write free text             | AN-xxx                        | None (outside the trace)   |
| 1.4     | Issues      | The essential questions worth answering to achieve the Purposes. The writer shall write questions                       | ISS-xxx                       | Purpose ID                 |
| 1.5     | Challenges  | What to take on to solve the Issues (strategy). The writer shall write verb phrases                                      | CH-xxx                        | Issue ID                   |
| 1.6     | Goals       | A Goal is the state after overcoming the parent Challenge, as a part of the answer to the Issue. The writer shall write a declarative sentence which an observation can judge as reached or not reached | GL-xxx | Challenge ID |
| 1.7 | Approach | Technology choices which meet the Goals and affect the whole project (example: the estimated line count, the window size of the AI in use, and the decision on whether to keep JSON or a DB). The writer shall write other design decisions in 4.6. The writer shall write each decision in only one of 1.7 and 4.6 | APR-xxx | None (outside the trace) |
| 1.8 | Scope | What the project does (In-scope) and does not do (Out-of-scope) | SCP-xxx | None (outside the trace) |
| 1.9 | Constraints | Constraints which the project keeps (example: technology, laws and regulations, ethics, patents) | CST-xxx | None (outside the trace) |
| 1.10 | Limitations | Known compromises which meet a requirement only in part and remain acceptable. The writer shall also write each MAY or SHOULD requirement whose implementation the project defers, with the requirement ID and the reason | LM-xxx | None (outside the trace) |
| 1.11 | Glossary | Definitions of project-specific terms. The glossary gives AI and people one reading of each term. The writer shall use the table columns Wording ID / Key / Term (label) / Definition / Rephrasings to Avoid / Rename History / Ruling Record / Provisional Mark (the writer shall place the Wording ID column only when a row holds a value; the writer shall place the Provisional Mark column only when the project keeps the glossary in JSON or a DB and a row holds a value). For a glossary kept only as a table, the writer shall also place English text beside the term and the definition (example: the columns "Term (en)" and "Term (ja)"), and shall treat English as the source of truth | Optional wording ID (without the wording ID, `key` identifies the term) | None (outside the trace) |
| 1.12 | Notation | The writer shall align requirement strength with RFC 2119. Unlike RFC 8174, the lower-case `shall`, `should`, and `may` in requirement sentences also carry the RFC 2119 meanings. The strength table in Chapter 3 of ANMS maps each EARS keyword to a strength. For a spec in two or more languages, the writer shall write the language which is the source of truth (example: English is the source of truth, and Japanese is a translation). The text for each language in JSON shall keep English as the source of truth, as the rules of "Machine-Readable Sources (JSON)" in Common Rules state, whatever the source-of-truth language of the spec is. The writer shall write the changelog in the source-of-truth language | NTN-xxx | None (outside the trace) |

The writer shall build a line of reasoning in Sections 1.1 to 1.6 in the order Background → Purposes → Analysis → Issues → Challenges → Goals. The approach in 1.7, the use cases in Chapter 2, the requirements in Chapter 3, and the architecture in Chapter 4 define the means to meet the Goals. The writer shall keep work plans out of the spec.

The writer shall use Purposes and Goals as follows. A Purpose expresses the reason for the project and the direction. A Goal expresses the reached state; a number or an observable fact decides whether the project reached the Goal.

The intent of a use case in Chapter 2 is what an actor wants to achieve in one round of work; an intent differs from both a Purpose (PUR) and a Goal (GL). An intent shall point to a Goal or a UCF through traces.

**Example (connects to UC-10 and UCF-1 in Chapter 2):**

| ID      | Parent ID | Sentence |
| ------- | --------- | -------- |
| PUR-1 | —         | Enable users to send money at any time and from any place |
| ISS-1 | PUR-1 | What is the best system for users to send money safely on the users' own devices alone? |
| CH-1 | ISS-1 | Build a mechanism which completes the procedure for sending money on the user's device alone |
| GL-4 | CH-1 | A user can complete a transfer on the user's own device alone. |
| CH-2 | ISS-1 | Build a mechanism in which a person stops errors and fraud in large transfers before execution |
| GL-5 | CH-2 | An approver can decide whether to approve or reject a large transfer before execution. |

### Chapter 2. Use Cases

The writer shall describe from outside the system what an actor wants to achieve with the system (the intent). The requirements (Chapter 3) and the design (Chapter 4) shall follow the use cases.

| Section | Name           | Content | ID      | Parent ID |
| ------- | -------------- | ------- | ------- | --------- |
| 2.1     | Use Cases      | The writer shall follow the rules and the example below | UC-xxx  | UCF ID (the Goal ID when the use case belongs to no flow) |
| 2.2     | Use Case Flows | The writer shall show in a sequence diagram (Mermaid) a series of use cases, split at a place where the work waits for another person's decision or at a place where the actor ends the work and continues later. The writer shall place 2.2 only when a split exists | UCF-xxx | Goal ID |

**Rules:**

1. Heading:
   - The writer shall write the heading as `#### UC-<number> <Verb> <object> (<PascalCaseName>)` (example: `#### UC-10 Transfer money (TransferMoney)`).
   - The writer shall give the matching UseCase in 4.2 the same PascalCase name.
2. Fields: a use case shall have six fields (intent, trigger, precondition, postcondition, steps, rejection).
3. intent:
   - One use case shall have one intent.
   - An intent is what an actor wants to achieve in one round of work. After achieving the intent, the actor can end the work.
4. precondition:
   - The writer shall write the state which holds before the use case starts.
   - An earlier use case or a requirement for the whole system (example: authentication) guarantees the precondition. The writer shall write the steps on the premise that the precondition holds.
   - The writer shall write "—" when no precondition exists.
5. steps:
   - The writer shall write only the interactions with the system which one actor continues without waiting.
   - The writer shall write the result of an internal process of the system (example: recording, calculation) in postcondition.
   - Each step shall have one subject and one action.
   - The writer shall leave out screens and means of operation, and shall write what the actor does (example: provide, choose).
   - The writer shall write conditions in rejection.
6. rejection:
   - The writer shall write what the system rejects by checking rules or input.
   - `RJn (step m)` marks a rejection in response to step m.
   - The writer shall write "—" when no rejection exists.
   - The writer shall write faults (example: a lost connection) in the non-functional requirements.
7. Marks: the writer shall mark the path ending normally with `UC-xxx.OK` and each rejecting path with `UC-xxx.RJn`. Requirements and scenarios shall point to marks.
8. Splitting and linking use cases:
   - The writer shall split a use case at a place where the work waits for another person's decision, or at a place where the actor ends the work and continues later (example: the next day).
   - The writer shall link two use cases by writing the mark of the earlier use case in the precondition of the later use case (example: the postcondition of UC-9.OK holds).
   - The writer shall draw the linked use cases together as a UCF in 2.2. A use case in a UCF shall point to the UCF with `traces:`. The writer shall draw use cases by ID in the UCF diagram.
9. Actor operations which are not use cases:
   - The writer shall keep operations which are not the actor's aim (example: login, a list for choosing within a step) out of the use cases.
   - The writer shall write login in the precondition and the list in a functional requirement.
   - If a query is the intent (example: check the balance), the writer shall make the query a use case.
10. A use case for a person's decision (example: decide whether to approve or reject an application):
    - The writer shall cover every decision result in one use case.
    - The writer shall write in steps a step in which the actor provides the decision to the system, and shall write in the postcondition that the system has recorded the decision.
    - The writer shall use rejection only when the system rejects.

**Example (write in the following form):**

```markdown
#### UC-10 Transfer money (TransferMoney)

| Field | Content |
| -- | ---- |
| intent | The user sends money to the destination account. traces: GL-4 |
| trigger | When the user starts sending money |
| precondition | The system holds the user's authentication. |
| postcondition | The system has recorded the transfer and has subtracted the amount from the source account balance. |

**steps**

1. The user provides the destination account and the amount to the system.
2. The system shows the transfer details to the user.
3. The user provides the PIN to the system.
4. The system shows the user the transfer receipt number and the balance after the transfer.

**rejection**

- RJ1 (step 1) If the amount exceeds the balance, the system notifies the user of the insufficient balance.
- RJ2 (step 3) If the PIN differs from the registered PIN, the system notifies the user of the wrong PIN.
```

**UCF example:**

````markdown
#### UCF-1 Approve and execute a large transfer

traces: GL-5

```mermaid
sequenceDiagram
    actor U as User
    participant S as System
    actor A as Approver
    U->>S: UC-11 Apply for a large transfer
    Note over S,A: Wait for the approver's decision
    A->>S: UC-12 Decide on the transfer application
```
````

### Chapter 3. Requirements

The writer shall write the requirements the system meets in EARS syntax. The writer may define the details with formulas, tables, and diagrams.

| Section | Name                        | Content                            | ID      | Parent ID |
| ------- | --------------------------- | ---------------------------------- | ------- | --------- |
| 3.1 | Functional Requirements | Requirements for the functions the system provides | FR-xxx | One or more of: a use case mark (`UC-xxx.OK` or `UC-xxx.RJn`), a Goal ID, a parent requirement ID |
| 3.2 | Non-Functional Requirements | Quality requirements other than functions (example: performance, security, availability, fault handling) | NFR-xxx | One or more of: a Goal ID, a use case mark, a parent requirement ID |

**Requirement rules:**

- The writer may arrange requirements in a hierarchy. The writer shall write the parent requirement ID in the traces of a child requirement. The writer shall write the parent requirement so that the system meets the parent requirement whenever the system meets all child requirements.
- A requirement which comes from a use case shall point to the use case mark in the traces column. The writer shall write a requirement which comes from a rejection as Unwanted Behavior (`If` ... `then`).
- For a requirement which assumes a state which another requirement produces, the writer shall write the state as a While condition (the writer shall write the prerequisite as a state which continues while the system runs), and shall write only the parents the requirement derives from in traces.
- The writer shall put the values of thresholds, rates, and time limits in the 5.x Configuration table or in JSON, and shall refer to each value from the requirement sentence by the table item name or the JSON key. The writer shall write each value in one place only.
- When the actor can achieve the intent of a use case through another path instead of a rejection (example: for an unregistered destination, the system asks the user to register the destination first), the writer shall write the path in a functional requirement and shall keep the path out of the use case.
- In the fourth column "Basis" of the requirement table, the writer should write the ID of the record on which the requirement rests (example: a ruling, an ADR, a change request). The writer shall write the reasons in the record of the ID. A basis ID makes a reference, not a parent. For a requirement without a basis record, the writer shall write "—" in the Basis column.
- In the non-functional requirements, the writer shall write the handling for a fault which stops a use case before completion (example: return a partial state to the state before the start; after recovery, show the result of the last request; change the state only once for repeated identical requests).

**Format (write as in the example):**

| ID      | Requirement sentence | traces | Basis |
| ------- | -------------------- | ------ | ----- |
| FR-12  | If the amount exceeds the balance, then the system shall notify the user of the insufficient balance. | UC-10.RJ1 | CR-1 |
| FR-13 | When the user provides a PIN which matches the registered PIN, the system shall record the transfer. | UC-10.OK | ADR-2 |
| NFR-3 | The system shall finish recording a transfer within the "Recording Time Limit" of the 5.x Configuration table. | UC-10.OK | ADR-3 |
| NFR-4 | If the system fails during a transfer, then the system shall return the source balance and the transfer record to the state before the transfer. | UC-10.OK | CR-1 |

EARS Syntax Patterns:

| Pattern           | Syntax                                                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------------------------ |
| Ubiquitous        | `The <system name> shall <system response>.`                                                                       |
| Event-driven      | `When <trigger>, the <system name> shall <system response>.`                                                       |
| State-driven      | `While <precondition(s)>, the <system name> shall <system response>.`                                              |
| Unwanted Behavior | `If <trigger>, then the <system name> shall <system response>.`                                                    |
| Optional Feature  | `Where <feature is included>, the <system name> shall <system response>.`                                          |
| Complex           | `Where <feature is included>, while <precondition(s)>, when <trigger>, the <system name> shall <system response>.` |

- In Complex, the writer shall place the conditions in the order Where → While → When. The writer shall put only one of If and When in one requirement sentence, and shall place If at the position of When (syntax: `Where <feature is included>, while <precondition(s)>, if <trigger>, then the <system name> shall <system response>.`).
- In Where, the writer shall write the product configuration (the included features, and setting values decided before the system runs). For a setting value, the writer shall write the condition as `Where the <setting> is <value>,` in place of `Where <feature is included>,` (example: "Where the display language setting is English, the system shall show dates in month-day-year order.").
- In While, the writer shall describe in `<precondition(s)>` a state which continues while the system runs. The state differs from the precondition of a use case (the state which holds before the use case starts).

**Strength table:**

| Strength   | Keyword    |
| ---------- | ---------- |
| SHALL      | shall      |
| SHOULD     | should     |
| MAY        | may        |
| SHALL NOT  | shall not  |
| SHOULD NOT | should not |

- The writer shall replace `shall` in the EARS pattern with the keyword for the strength.
- The writer shall use SHALL NOT and SHOULD NOT only for the negative-form exceptions of the Sentence Rules.
- The writer shall mark conditions only with the words of the EARS Syntax Patterns table: `When`, `While`, `If` ... `then`, and `Where`. The writer shall use `If` ... `then` only for unwanted behavior (including rejecting paths and faults), and `Where` only for the product configuration.

**Example sentences (one example sentence per pattern):**

| Pattern           | Example sentence |
| ----------------- | ---------------- |
| Ubiquitous | The system shall keep the operation log for the "Log Retention Days" of the 5.x Configuration table. |
| Event-driven      | When the user drops a task onto a date column, the system shall set the start date of the task to the date of the column. |
| State-driven      | While the system is loading a document, the system shall queue the user's edit operations. |
| Unwanted Behavior | If the system finds a corrupted line in the file, then the system shall show the number of the corrupted line. |
| Optional Feature  | Where the product includes the watermark feature, the system shall draw the current user's name on the screen. |
| Complex           | Where the product includes the watermark feature, while the system is preparing a print job, when the user chooses export, the system shall draw the watermark on the exported image. |

### Chapter 4. Architecture

Chapter 4 holds the software structure and the design decisions. Chapter 4 defines the technical structure which realizes the use cases of Chapter 2 and the requirements of Chapter 3.

| Section | Name                 | Content                                                                  |
| ------- | -------------------- | ------------------------------------------------------------------------ |
| 4.1     | Architecture Concept | The type of architecture to adopt (example: CA, Hexagonal, Layered) and the legend definition |
| 4.2 | Components | Division of components and responsibilities. Component diagram (in the colors of the 4.1 legend). The writer shall place one UseCase (a component which implements one use case) with the same PascalCase name for each use case of Chapter 2. The writer may also add a query UseCase which comes from a functional requirement. With AI/LLM integration, the writer shall also define the placement of prompt templates (example: `src/prompts/`), input and output schemas, test policy, and hallucination countermeasures |
| 4.3     | File Structure       | Directory structure. Mapping between components and folders             |
| 4.4 | Domain Model | Definition of structure, relationships, and states. Class diagram (in the colors of the 4.1 legend), ER diagram, state transition diagram (the writer shall put the state transition table in 5.x State Management) |
| 4.5     | Behavior             | Process flows and interactions. Component sequence diagrams, activity diagrams |
| 4.6 | Decisions | ADR (Architecture Decision Records). The writer shall write the design decisions other than the decisions in 1.7 (technology which affects the whole project). The writer shall use the form ADR-xxx for the IDs. The writer shall place ADR-0 (the writer shall use the number 0 only for ADR-0; when an earlier template left `ADR-000`, the writer shall use `ADR-000` in place of ADR-0). In ADR-0, the writer shall write the simplest configuration which meets the requirements (the minimum configuration) and the reason for each element which the design adds to the minimum configuration. When an added element is a decision in 1.7, the writer shall write the APR ID in place of the reason. In each ADR, the writer shall write the reasons for the decision, the alternatives, and the decider. As the record format, the writer should use Michael Nygard's ADR format (Status / Context / Decision / Consequences) plus a Decider entry |

The writer shall place a table of diagram elements (name, responsibility, public interface, traces) in 4.2, and a table of diagram elements (name, responsibility, traces) in 4.4. In the public interface column, the writer shall write what the component lets other components use (example: function signatures, API paths, accepted events). For each diagram of 4.5, the writer shall write `traces:` directly under the heading.

The writer shall color component diagrams and class diagrams by architecture layer. The default is the four layers of Clean Architecture (legend below). When the project adopts another architecture, the writer shall define the legend of the adopted architecture in 4.1.

**Default Legend: Clean Architecture Layers (for both component and class diagrams):**

```mermaid
graph RL
    subgraph Legend["CA Layer Legend (dependency direction)"]
        direction RL

        L_F["Framework"]:::framework -->|"depends on"| L_A["Adapter"]:::adapter
        L_A -->|"depends on"| L_U["Use Case"]:::usecase
        L_U -->|"depends on"| L_E["Entity"]:::entity
    end

    classDef entity fill:#FF8C00,stroke:#333,color:#000
    classDef usecase fill:#FFD700,stroke:#333,color:#000
    classDef adapter fill:#90EE90,stroke:#333,color:#000
    classDef framework fill:#87CEEB,stroke:#333,color:#000
```

| CA Layer  | Role                           | Color  | Hex       |
| --------- | ------------------------------ | ------ | --------- |
| Entity    | Domain data and core logic     | Orange | `#FF8C00` |
| Use Case  | Business logic orchestration   | Gold   | `#FFD700` |
| Adapter   | External interface adaptation  | Green  | `#90EE90` |
| Framework | UI, devices, external services | Blue   | `#87CEEB` |

### Chapter 5. Specification

Chapter 5 is the concrete layer which changes often. Chapter 5 defines items at a level which the AI can turn directly into code.

- Chapter 4 defines structure; Chapter 5 defines values, formats, and the implementation specifications of behavior.
- The writer shall write externally visible behavior in the Chapter 3 requirements, and shall write the internal decisions which satisfy the requirements in Chapter 5.
- The writer shall write data structures and values with tables, JSON Schema, and OpenAPI.
- The writer shall write the implementation specifications of behavior as sentences in the EARS patterns, and shall place the implementation specifications in an "ID / Implementation Specification / traces" table. The writer shall use the form `IMPS-xxx` for the IDs.
  - The writer may make an element whose name and responsibility the design fixes (example: a component, a state machine, a class) the subject of an implementation specification. The writer shall keep the system name as the subject of the Chapter 3 requirements.
  - The writer shall put the implementation specifications which belong to no other section in 5.x Natural Language Implementation Specification.
  - The writer shall write an implementation specification which belongs to another section (example: error handling, an algorithm) in the same table form inside the owning section.
- The writer shall choose the sections from the Section Candidates below, and shall number the chosen sections from 5.1. The writer shall make 5.x UI Elements Map the list of screen parts, with the columns Wording ID / Screen / Part / Name (`text` or `term`) / Ruling Record or Provisional Mark / traces. For a message row, the writer shall write the part which shows the message (example: a dialog) in the Part column. The writer shall fill in the Ruling Record or Provisional Mark column only on a `text` row which holds the name of a part; when the project keeps the UI text only as a table, the writer shall fill in only a ruling record.

**Example (5.x Natural Language Implementation Specification):**

IMPS = Implementation Specification (an implementation specification in natural language).

| ID | Implementation Specification | traces |
| -- | ---- | ------ |
| IMPS-1 | When TransferMoneyUseCase records a transfer, TransferMoneyUseCase shall commit the transfer record and the update of the source balance in one transaction. | NFR-4 |

#### Section Candidates

| Candidate | Name             |
| --------- | ---------------- |
| 5.x | Natural Language Implementation Specification |
| 5.x       | UI Elements Map  |
| 5.x       | Configuration    |
| 5.x       | API Definition   |
| 5.x       | Data Schema      |
| 5.x       | State Management |
| 5.x       | Algorithm        |
| 5.x       | Error Handling   |

### Chapter 6. Test

The writer shall write 6.1 and 6.2. The writer shall choose 6.3 onward from the candidates at the end of the chapter.

#### 6.1 Test Strategy

The writer shall write the policy for each test level. The writer shall leave the details of individual test cases to the AI, and shall define in 6.1 "what to test at which level".

Test matrix (the writer shall copy the matrix into the spec, add or remove rows for the project, and fill in each [ ]):

| Test Level       | Target                       | Policy                                   | Tool / Framework        | Pass Criteria            |
| ---------------- | ---------------------------- | ---------------------------------------- | ----------------------- | ------------------------ |
| Use case test    | All marks in Chapter 2       | Scenarios in 6.2                         | [example: Playwright]   | All scenarios passed     |
| Performance test | [Target API / process] | Follow the values in 5.x Configuration which the Chapter 3 non-functional requirements point to | [example: k6] | [Criterion values] |
| Integration test | [List of integration points] | [Policy]                                 | [example: Vitest]       | Pass rate 100%           |
| Unit test        | All business logic           | The AI generates the tests. Coverage criterion: [X]% | [example: Vitest] | Pass rate 100% |

- The writer shall check the functional and non-functional requirements with unit tests, integration tests, or performance tests. A scenario of 6.2 with a requirement ID tag also counts as a test of the requirement.
- For a requirement which inspection, analysis, or demonstration checks, the writer shall write one row in a verification method table (columns: requirement ID / verification method / verifier), separate from the test matrix.
- In each test, the writer shall write the ID of the parent under test (example: a requirement, a use case mark, an IMPS) as a comment (example: `// Spec: FR-12`).
- The writer shall keep the cases of unit, integration, and performance tests in the test code. The writer shall write the cases in 6.3 onward only when a person needs to check the cases in advance (example: money calculations, laws and regulations, external commitments).

**`@manual` tests:** The writer shall mark each test which a person checks (example: appearance, usability) with the `@manual` tag ("How to Proceed with Tests" in Operations defines who checks and when).

**Test record:** The project shall write the test results in a file separate from the spec (the test record). The writer shall write the location of the test record in 6.1 (example: `test-results/`).

#### 6.2 Use Case Tests

The writer shall check the use cases of Chapter 2 with concrete values. The writer shall write the scenarios in Gherkin. The scenarios also serve as the acceptance criteria. The writer shall keep the source of the scenarios in 6.2. With a Gherkin tool, the writer shall generate the `.feature` files from 6.2, and to change a scenario, shall change 6.2 first and then regenerate the `.feature` files. With another test tool (example: node:test), the writer shall write one test for each scenario, put the scenario ID at the start of the test name, and write the IDs of the scenario tags in the comment (example: `// Spec: UC-10.RJ1, FR-12`). To change a scenario, the writer shall change 6.2 first, then change the test.

- The writer shall place one or more scenarios for every mark of every use case.
- The writer shall map precondition to `Given`, trigger and intent to one `When`, and postcondition and the rejection response to `Then`.
- In an RJn scenario, the writer shall write a value which meets the rejection condition in `Given` or `When` (example: Given the balance is $1,000, When the user sends $2,000).

Test record format for `@manual` tests (the table goes in the test record file):

| Scenario | Result | Remark |
| -------- | ------ | ------ |
| SCN-1  | passed |        |
| SCN-2  | failed | Write the reason |

The person who checked the test shall write a Cucumber result value (passed, failed, skipped, pending, undefined, ambiguous) in Result. For any value other than passed, the person who checked the test shall write the reason in Remark. For automated tests, the test record holds the reports from the tool ("How to Proceed with Tests" in Operations).

The writer shall use the Gherkin keywords (Feature, Rule, Background, Scenario, Scenario Outline, Examples, Given, When, Then, And, But, data tables, Doc Strings, tags) as needed. The format of each scenario has the three rules below. The writer shall write each scenario as in the example.

- The writer shall put the scenario ID (`SCN-xxx`) at the start of the scenario name.
- The writer shall add one tag with the use case mark the scenario checks (example: `@UC-10.OK`, `@UC-10.RJ1`). The writer shall add the ID of a requirement under test (example: `@FR-12`) and `@manual` when needed.
- Open item comments: the writer shall write `# Unimplemented: OPI-xxx` or `# Provisional: OPI-xxx` as a `#` comment just before the tag line of the scenario.

```gherkin
Feature: UC-10 Transfer money

  @UC-10.RJ1 @FR-12
  Scenario: SCN-2 The system rejects a transfer of more than the balance
    Given the balance is $1,000
    When the user sends $2,000
    Then the system notifies the user of the insufficient balance
```

#### Section Candidates for 6.3 Onward

The writer shall place a section only when a person needs to check the cases in advance (6.1), in the order of the chapters under test. The writer shall give the table of each section a traces column, and shall write in the traces column the IDs which can serve as parents of a test (use cases, requirements, IMPS):

| Candidate | Name              | Chapter Under Test                    | Content |
| --------- | ----------------- | ------------------------------------- | ------- |
| 6.x       | Performance Tests | Chapter 3 non-functional requirements | Table of conditions and values |
| 6.x       | Integration Tests | Chapter 4                             | Cases at component boundaries |
| 6.x       | Unit Tests        | Chapter 3 functional requirements, Chapter 5 | Table of cases |

### Chapter 7. Design Principles Compliance

Chapter 7 checks whether the architecture and the implementation comply with software design principles. Chapter 7 is a quality assurance layer at a different meta-level from the "define, design, test" work of Chapters 1-6.

The project may add principles to suit the nature of the project. For an inapplicable principle, the reviewer AI shall keep the row, write NA as the verdict, and write the reason as the evidence.

The reviewer AI shall write PASS, FAIL, or NA as the verdict, and shall write the checked location as the evidence. NA means only "not applicable". When the architecture or the implementation breaks a principle, the reviewer AI shall write FAIL as the verdict, even when the project has a reason for the breach. The reviewer AI shall write the verdicts at each review, and shall make each FAIL a review finding. When the project keeps a FAIL finding without a fix, the reviewer AI shall write FAIL as the verdict again at the next review, and shall write the same finding ID as the evidence instead of a new finding. The Target column shows what the row checks (Design, Code, or Both). Design means Chapters 4 and 5, and Code means the product code and the tests. Until the code exists, the reviewer AI shall keep the verdict of a row whose target is Code empty, and shall judge a row whose target is Both by the design alone. The project shall write a target also on each row which the project adds.

| Category | Identifier | Full Name | Review Perspective | Target | Verdict | Evidence |
| -------- | -------------------- | ------------------------------------- | -------------------------------------------------------------------------- | ---- | ---- | ---- |
| Names and Values | NEIM | Name Explaining Its Meaning | Can a reader tell the meaning, function, and responsibility of the target from the name? Does the name match a term of the Glossary (1.11)? (A place which looks up the source of names by a wording ID needs no meaning in the ID.) | Both |  |  |
| Names and Values | OKPN | One Kind Per Name | Does one name (example: variable, argument, key, API field) take values of only one kind? | Both |  |  |
| Names and Values | OMPV | One Meaning Per Value | Does one value carry only one meaning (example: no extra meaning on -1 or an empty string)? | Both |  |  |
| Names and Values | Null Trap | — | Does the design define the handling of an omitted value and the handling of null? | Design |  |  |
| Naming | NDD | Naming Driven Development | Does each name come only from how well the name fits what the name refers to? | Both |  |  |
| Dependencies | Dependency Direction | — | Does the dependency direction follow the architecture layers of 4.1? | Both |  |  |
| Dependencies | SDP | Stable Dependencies Principle | Does each module depend on modules more stable (lower change frequency) than the depending module? | Both |  |  |
| Simplicity | KISS | Keep It Simple, Stupid | Does the design choose the simplest working solution? | Design |  |  |
| Simplicity | YAGNI | You Aren't Gonna Need It | Does the code leave out features with no current need, and does the design avoid over-engineering? | Both |  |  |
| Simplicity | Minimal Comparison | — | Does ADR-0 in 4.6 compare the design against the minimum configuration and give the reason for each addition? | Design |  |  |
| Simplicity | Design Patterns | — | Does the design use a pattern only when meeting a requirement needs the pattern, with no sign of overuse? | Design |  |  |
| Simplicity | DRY | Don't Repeat Yourself | Are code, logic, and definitions free of duplication? | Both |  |  |
| Separation | SoC | Separation of Concerns | Does the design keep UI, business rules, and data access in separate elements? | Design |  |  |
| Separation | SRP | Single Responsibility Principle | Does each class or module have a single responsibility? | Both |  |  |
| Separation | SLAP | Single Level of Abstraction Principle | Does each function keep one level of abstraction? | Code |  |  |
| SOLID | OCP | Open-Closed Principle | Is each module open for extension and closed for modification? | Both |  |  |
| SOLID | LSP | Liskov Substitution Principle | Does the program still work correctly when a child class replaces the parent class? | Code |  |  |
| SOLID | ISP | Interface Segregation Principle | Does each interface hold only the methods which the users of the interface need? | Both |  |  |
| SOLID | DIP | Dependency Inversion Principle | Does the code depend on abstractions rather than concretions? | Code |  |  |
| Coupling | LoD | Law of Demeter | Does the code use only direct collaborators, without reaching into the internal structure of objects? | Code |  |  |
| Coupling | CQS | Command-Query Separation | Does the code separate commands from queries? | Code |  |  |
| Readability | POLA | Principle of Least Astonishment | Does the code behave as the reader expects? | Code |  |  |
| Readability | PIE | Program Intently and Expressively | Does the code convey the intent clearly? | Code |  |  |
| Testing | Testability | — | Does the design make unit testing easy? Can a test inject mocks and stubs easily? | Both |  |  |
| Purity | Pure / Semi-pure-immutable / Semi-pure-mutable / Non-pure | — | Does each function belong to exactly one category: pure, semi-pure-immutable, semi-pure-mutable, or non-pure? Does the code push side effects and external reads outward (functional core / imperative shell)? | Code |  |  |
| Structure | Collect-Process Separation | Collect, then Process | Within a function or class, does input collection (all reads) finish before processing (transformation), keeping results independent of timing? | Code |  |  |
| State Transition | State Transition | — | Does the code separate getting the transition condition from executing the transition? | Code |  |  |
| State Transition | State Machine | — | Does each state machine pair a diagram with a state transition table, name the definition apart from the current state, fire at most one transition per event (except when several state machines share the event and the result is the same in any order), and define the transitions on a fault? | Both |  |  |
| Concurrency | Concurrency Safety | — | Is the code free of deadlocks, race conditions, and glitches? | Code |  |  |
| Errors | Error Propagation | — | Does the code propagate and handle errors instead of swallowing errors? | Code |  |  |
| Resource Management | Resource Lifecycle | — | Does each acquisition of a resource (example: connection, file, memory) pair with a release? | Code |  |  |
| Immutability | Immutability | — | Does the code keep each value immutable when the value needs no change? | Code |  |  |
| Data | Compatibility | — | Does each format to store or exchange carry a version and separate compatible changes from incompatible changes? | Both |  |  |
| Security | Least Privilege | Principle of Least Privilege | Does each process run with only the minimum privileges the process needs? | Both |  |  |
| Resource Efficiency | Resource Efficiency | — | Does resource use (example: CPU load, memory use, storage wear) stay within the values of the Chapter 3 non-functional requirements? | Code |  |  |

### Appendix

| Section | Name       | Content                                          |
| ------- | ---------- | ------------------------------------------------ |
| A.1     | References | Standards and links to external materials        |
| A.2     | Licenses   | License information for the dependency libraries |
| A.3 | Open Items | The list of undecided points (see "Open Items" in the ANMS Common Rules) |
| A.4 | ID Registry | The list of prefixes (columns: prefix / standsFor / meaning / section). The writer shall list the prefixes which the spec uses, the prefixes of records outside the spec, and the prefixes of wording IDs |
| A.x     | (Other)    | Project-specific supplementary materials         |

---

> The "Operations", "Design Rationale", "Changelog (ANMS)", and "References" below record the operations, the design rationale, the changelog, and the references of ANMS. The opening of ANMS states what the writer copies into a spec. The AI shall read ANMS both when writing the spec and when building from the spec.

## Operations

Operations describes how to proceed when writing the spec and when building from the spec.

### Roles of People and the AI

Even in fully automated development, people shall lead the following three areas of work.

1. **Presenting the concept** — why, for whom, what, and how.
2. **Key decisions** — decisions in 1.7 Approach, the decisions in 4.6 Decisions which are stopping choices in "How to Proceed with Open Items" (example: technology selection, architecture policy), and the external names and the glossary terms ("Deciding Names"). "How to Proceed with Open Items" sets the handling of the other decisions in 4.6.
3. **Acceptance decision** (Chapter 6) — a person shall use the use case test results in the test record to judge whether the product meets the Goals, and shall check the `@manual` tests which the AI requests.

The writer shall write the spec, and a reviewer AI in a session separate from the writer's session shall review the spec. Besides presenting the concept, key decisions, and the acceptance decision, a person shall check the result of the AI review, the open items, and the selection of the `@manual` scenarios.

### Splitting the Spec

- The writer shall write the spec in one file until the split condition below holds.
- When the file grows beyond about 100 KB and working on the spec in one session becomes hard, the writer shall split the spec in the way which Chapter Structure describes.
- When a file with only Chapter 3 or only Chapter 6 meets the condition above, the writer shall split the chapter of the file as well (Chapter Structure describes the way to split).

### How to Proceed with Open Items

- Before adding an open item, the writer shall search the spec, the glossary, and the ADRs for the words and IDs of the point in question. When an answer exists, the writer shall follow the answer.
- Both when writing the spec and when building from the spec, the AI shall not decide an undecided point silently. For the following choices (stopping choices), the AI shall ask a person without deciding, stop only the work which depends on the undecided point, and continue the other work:
  - Choices hard to undo: the format of data to store or exchange, public boundaries (example: APIs, the public interface of a component), the line between accepting and rejecting input, values on which the correctness of other rules depends (example: thresholds and limits in 5.x Configuration), and a provisional decision built on another provisional decision.
  - Behavior where a mistake causes serious harm: safety, cybersecurity, laws and regulations, money, rights, and losses hard to recover.
- The AI shall not decide a stopped open item provisionally.
- For other choices, the AI shall decide provisionally and continue. Whether the AI stops or decides provisionally, the AI shall add an open item. A decision of 1.7 Approach is a stopping choice; the AI shall offer candidates and ask a person ("Roles of People and the AI").
- However, for a decision which the AI makes in 4.6 (limited to design decisions which users and other systems cannot see), the AI shall not add an open item and shall not write an OPI ID. In the ADR, the AI shall name the AI as the decider.
- Open-item marks in code and tests: the writer shall write `// Unimplemented: OPI-xxx` in a comment just before a stopped place, and `// Provisional: OPI-xxx` in a comment just before a provisionally decided place. The writer shall write only one open item ID in the comment, and shall write the undecided point, the places searched, and the provisional handling in the row of Appendix A.3. The writer shall not copy the undecided point, the places searched, or the provisional handling into the comment. In a prompt file, the writer shall write `<!-- Unimplemented: OPI-xxx -->` or `<!-- Provisional: OPI-xxx -->`.
- For an undecided name, the writer shall follow the rules for provisional names in "Deciding Names".
- The writer shall find stopped places and provisionally decided places by searching for the ID. The writer shall find each decision which the AI makes in 4.6 by searching the ADRs for the AI as the decider.
- When an answer arrives, the writer shall write the answer in the spec body, and delete `(provisional: OPI-xxx)` or `(unimplemented: OPI-xxx)` from the spec sentences and the row from Appendix A.3. In the changelog, the writer shall follow the changelog rules, and write the open item ID in the "Basis" column (after the review of the initial version). At each place which implements a behavior and in each test (code and prompt files), the writer shall replace `Unimplemented` or `Provisional` in the comment with `Spec`, and the ID with the ID in the spec body (example: `// Spec: FR-31`). At other places, the writer shall delete the comment. In a scenario of 6.2, the writer shall delete the `#` comment, and add the requirement ID to the tags when needed. When the open item of a provisional name gets an answer, the writer shall record the candidates, the reasons, and the choice in a record of a person's ruling (example: an ADR), change the name by "Renaming Steps" when the decided name differs from the provisional name, delete `provisional` from the row of the name in the source of names, and write the ID of the record of the person's ruling in `checkedBasis`.

### Deciding Names

The order of deciding names is as follows.

1. Who decides:
   - The AI shall decide each internal name (example: a local variable, an internal function or type).
   - A person shall decide each external name (example: a name at a public boundary, a name which users see, a name which needs discussion with another department, a key of stored or exchanged data) and each glossary term (item 2 describes how).
2. How to choose: a person shall decide each external name and each glossary term in one of the following two ways. In the glossary, the writer shall write the ID of the record of either way in `checkedBasis`.
   - The AI shall offer candidates (example: two to four) which the AI checks against the naming principles of Chapter 7 (NEIM, OKPN, NDD), each with the reason, and put the candidate which the AI recommends most at the top as the first candidate. The person shall choose a candidate or propose a name of the person's own invention. The writer shall record the candidates, the reasons, and the choice in a record of a person's ruling (example: an ADR).
   - For glossary terms only (excluding the rows for external identifiers), the person may give the AI the authority to decide. The writer shall write the scope of the authority (example: one name, a group of terms) in the record of the grant.
3. Checking a name which the AI gives: when the AI gives a name (an internal name, a candidate which the AI offers to a person, a provisional name, a name which a person gave the AI the authority to decide), an AI in a session other than the session of the AI which gave the name shall review the name adversarially. The reviewer AI shall check the name against the naming principles of Chapter 7, show only the name to an AI which has no context, compare the meaning which the AI with no context guesses against the spec, and keep the result in the review record.
4. Wording IDs: each row of the UI text, in JSON or in a table, shall carry a wording ID ("Rows of the UI text" in Common Rules). The writer should give a unique wording ID also to each other name which changes often (example: a glossary term, a name which needs discussion with another department), on the row of the name in the source of names. The writer shall list the prefix of each wording ID in the ID registry. To change the name, the writer shall change only the name in the source of names. The writer shall keep the wording ID. The writer shall look up the name by the wording ID wherever a lookup works (example: the UI, document generation, a row of another JSON). The writer shall fix each place which writes the name directly (example: a code identifier, a data key) by the bulk replacement of "Renaming Steps".
5. Provisional names:
   - When the person cannot choose at once, the AI shall set the first candidate as a provisional name and add an open item. The AI shall write the candidates, with the first candidate at the top and each with the reason, in the column "Provisional handling (first candidate and reasons)" of Appendix A.3. The AI shall make each provisional name a meaningful word as well (example: avoid `tempName1`).
   - The AI shall use a provisional name only when the source of names in a machine-readable form holds a row for the name, and write the open item ID in `provisional` of the row. When the row of the name has no machine-readable form (example: a term of a glossary which the project keeps only as a table), the AI shall stop the work which depends on the name and ask a person.
   - The writer shall put the mark of a provisional name in one place only: `provisional` in the row of the name in the source of names. The writer shall not write `(provisional: OPI-xxx)` or `// Provisional: OPI-xxx` in text, code, tests, or scenarios of 6.2 using the name (the search in "Renaming Steps" finds the places using the name).
   - For a key of stored or exchanged data and a name in a public API, the AI shall stop with `(unimplemented: OPI-xxx)` instead of setting a provisional name, and ask a person. When the person decides to set a provisional name, the writer shall delete `(unimplemented: OPI-xxx)` and each `Unimplemented` comment with the same ID, write the same ID in `provisional` of the row of the name in the source of names, and go on with the provisional name.
   - A decision to use a provisional name is not "a provisional decision built on another provisional decision" of "How to Proceed with Open Items".
   - Before setting any provisional name, the writer shall prepare a mechanism which replaces names in bulk ("Renaming Steps").
   - Before the acceptance decision, and before showing names to another department (except when showing candidates in discussions to decide a name), the person shall choose the names and bring the provisional marks in the source of names to 0. The project may finalize the spec and start the implementation with provisional names.

### Renaming Steps

Before setting any provisional name, the writer shall prepare a mechanism (a tool or a procedure) which carries the names which a person or an AI changes in the source of names into the spec, the code, and the tests in bulk, and shall check that the mechanism passes the following two cases. Changing a provisional name to the decided name is also a rename, so the writer shall make the change by "Renaming Steps".

- Shared leading characters: the mechanism leaves a name on another row of the source of names unchanged (example: replacing `abc` leaves `abcd` on another row unchanged).
- Circular replacements: the mechanism applies the set of replacements at once, with no chained replacement (example: applying `abc` → `bca`, `bca` → `cab`, and `cab` → `abc` turns `abc` into `bca`, not into `cab`).

1. Before a rename, the writer shall search every file (example: spec, code, tests, JSON) for the former `key`, the former `label`, and the code identifier forms of the former name (example: camelCase, PascalCase), and list each place where the name appears. The writer shall also list the other names holding the former name at the head or inside (example: `saveLocation` and `autoSave` when renaming `save`). The writer shall keep names on other rows of the source of names out of the replacement. The writer shall change each compound identifier with no row of the identifier's own in the source of names (example: `taskCount` when renaming `task`) to follow the new word.
   - The writer should apply the replacement, in spec sentences, to names inside quotes, backticks, or 「」 and to table cells whose whole content matches, and in code, to whole identifiers (matches which end at token boundaries) and to the word inside each compound identifier with no row in the source of names. A mechanism which replaces provisional names shall apply the replacement to the same places. The writer shall list each name standing bare in a sentence (including sentences of the spec which tests quote). A person shall read and fix each listed name.
   - Before the replacement, the mechanism shall report to a person each set which sends one former name to two new names, and each set which would make one name point to two terms.
2. The writer shall change each listed place to the new name, and update `key`, `renames[]`, and the format version as the glossary rules in "Machine-Readable Sources (JSON)" of Common Rules state. When a provisional name changes, the writer shall write the ID of the answered open item in `basis` of `renames[]`.
3. After the rename, the writer shall search for the former name, and check that every hit lies in `renames[]`, `avoid`, the handling of the former name, the changelog, a change request, a review finding, an ADR, or an open item (apart from hits inside names on other rows of the source of names).

### How to Proceed with Tests

- At every level, the AI shall run the tests with tools whenever possible.
- When writing a scenario which a person checks (example: appearance, usability), the AI shall add `@manual`.
- When checking the result of the review by the reviewer AI, a person shall check the selection of the scenarios which carry `@manual`.
- After every automated test of the function which the `@manual` test checks has passed, the AI shall ask a person to check the `@manual` tests in one batch.
- For automated tests, the test record shall hold the report from the tool (example: Cucumber JSON, JUnit XML) of each run on which a decision to move to the next stage (example: the acceptance decision) relies.
- For `@manual` tests, the person who checked the test shall write Result and Remark in the test record (format in 6.2).

---

## Design Rationale

| Decision | Rationale |
| -------- | --------- |
| Keep bidirectional traceability with upward IDs and search | A downward list as well would hold the same link in two places, and the downward list and the upward IDs would drift apart. Design and detailed specification take use cases or requirements as parents, implementation and tests take use cases, requirements, or IMPS as parents (an implementation or a test under an IMPS also counts for the requirements which the IMPS traces), and each requirement without child requirements (except a MAY or SHOULD requirement with the ID and the reason in the body of 1.10) has one or more implementations, plus tests or rows in the verification method table of 6.1; the chain rules let anyone count the requirements without an implementation and the requirements without a check (neither a test nor a row in the verification method table of 6.1) |
| Keep the glossary, ID registry, and state transition table in JSON or a DB | One source generates tables, code, and tests, and a machine checks the consistency. When one reading of the spec and the code fits in about one tenth of the window, the AI can survey the whole, so ANMS demands neither JSON nor a DB (ANMS only advises JSON or a DB). The remaining nine tenths of the window serve changes to the spec, test output, rereading after fixes, reviews, and handovers. Beyond one tenth, the room in the window for the work of the AI runs short, so ANMS demands JSON or a DB |
| Keep the changelog in a separate file | A separate changelog keeps the AI from spending context on history each time the AI reads the spec. The Spec Header holds the current version |
| EARS patterns and requirement sentence rules | The patterns and rules remove the variation in writing among AIs and make each sentence testable for pass or fail. The examples stay at one example per pattern, with no wrong examples (an AI tends to copy a wrong form) |
| Allow negative forms under conditions | A positive form shows what to do and is easier to check in a test. When the whole target and the negated part are fixed, a negative form still gives a stable pass or fail, and the negative form sometimes reads more clearly |
| Color-code the Mermaid layers | Mermaid has weak layout control. Without color coding, readers cannot tell responsibility boundaries apart visually |
| Separate results into the test record | Each test run would otherwise add spec versions and changelog rows (the same reason as the separate changelog file). Standard Gherkin also keeps results out of scenario files and puts results in tool reports. ANMS keeps the Result and Remark format for `@manual` tests |
| Tag scenarios with use case marks | Use case tests check whether users can reach the Goals, so the tests map to the use case marks (`.OK`, `.RJn`). Tags are a standard Gherkin feature, and tools can filter by tag. Unit tests, integration tests, and scenarios with a requirement ID tag check the functional requirements |
| Make use cases a separate Chapter 2 | Chapters 1-3 match the three levels business requirements → user requirements (use cases) → functional requirements (Wiegers & Beatty), and chapter boundaries line up with file boundaries. Use cases leave out screens and operations, so the use cases survive UI changes |
| Write use cases per intent in six fields | The actor's side decides the granularity, and the system's convenience stays out. "intent" is a word distinct from Purpose (PUR) and Goal (GL) (OKPN). Interactions without waiting become steps, and a wait for another person marks a split. Each use case has one UseCase in 4.2, so the component design can follow the use cases |
| Separate precondition and rejection | An assumption which an earlier use case or a requirement for the whole system guarantees goes in precondition, and a condition under which the system rejects by rules or input goes in rejection; the boundary stays single (Design by Contract). A check on every run (example: authentication) belongs to a requirement for the whole system |
| Show Use Case Flows (UCF) as sequence diagrams in 2.2 | A Mermaid sequence diagram can show a series of use cases with several actors and an order, and the diagram renders anywhere Mermaid works (Mermaid cannot draw activity diagrams with lanes). Each UCF has an ID and serves as the parent of the use cases in the flow, so tracing works per flow. A UCF is a parent but comes after the use cases, so that the writer can list each use case first and then correct the whole flow. A UCF appears only when use cases connect, so the writer always knows whether to write a UCF |
| Split the spec at 100 KB | The split keeps each file within the size which an AI reads in one pass. The split points sit at the boundaries of three groups: requirements; design, implementation, and test; checks on the spec content |
| Keep open items in Appendix A.3, and delete each row once answered | An AI in doubt keeps the doubt silent and instead decides plausibly and moves on. Collecting the doubts in one place and moving each answer into the body keeps the list short and prevents asking the same question twice. The AI stops only for choices hard to undo, for behavior where a mistake causes serious harm, and for decisions of 1.7, and decides the rest provisionally, so development keeps moving |
| Keep renames in the glossary `renames[]` | A name is a first-class identifier, and a rename changes the identity of the concept. The record lets an AI recognize a former name as a renamed term and prevents reverting the same rename. A search finds every use (for the same reason the spec keeps no downward lists) |
| A person decides external names and glossary terms, and another AI checks each name which the AI gives | External names reach users, other departments, and stored data, and are hard to undo. A name which an AI gives tends to carry an intent clear only to the AI which gave the name, so another AI checks whether the intent comes across from the name alone |
| Give wording IDs to names which change often | Stakeholders take time to agree on class names and the content of JSON Schemas. An ID which stays fixed from before the name settles keeps every reference intact through renames, and keeps the naming rules from becoming a formality. The UI text changes especially often, so ANMS chose to have each row of the UI text carry a wording ID |
| Set provisional names with one mark in the source of names, and replace names in bulk | Work keeps moving while a name is undecided. The mark sits in one place, the row in the source of names, and a check for 0 provisional marks in the source of names before the acceptance decision and before showing names to another department keeps provisional names from going out |
| Separate Operations from the body | Mixing the rules for the writer and the ways to proceed in one section makes the section name point to two kinds of things (OKPN). Operations, at the end of ANMS, collects the ways to proceed which a project spec does not copy |
| The AI runs tests whenever possible | AI-run tests limit the work of people to the tests which need a person's judgment. The AI asks for the tests which carry the `@manual` tag in one batch after every automated test of the function which the `@manual` test checks has passed, so a person checks only once |

---

## Changelog (ANMS)

The changelog of ANMS shows the main changes of each version and a summary of the fixes for existing specs. For line-by-line differences, a reader can open the history of the ANMS file (`process-rules/spec-template-en.md`) on GitHub and view the commit for each version.

| Version | Main Changes | Fixes for Existing Specs |
| ------- | ------------ | ------------------------ |
| v0.36 | Added Chapter 2 Use Cases and moved the requirements to Chapter 3 (each later chapter moves down by one). Made Chapter 1 a line of reasoning: Background → Purposes → Analysis → Issues → Challenges → Goals. Placed "Common Rules" before the chapters (Sentence Rules, IDs and Bidirectional Traceability, Machine-Readable Sources (JSON), Open Items), and put the list of open items in Appendix A.3. Added the rename history `renames[]` to the glossary. Set the boundary between Chapters 3 and 5, and gave IMPS IDs to the Chapter 5 implementation specifications. Moved the ways to proceed into Operations at the end of ANMS. Aligned the EARS patterns with the official wording (Complex adds Where at the front) and added the Japanese patterns (in the Japanese edition) and examples of requirement writing. Moved Gherkin to Chapter 6 (Test) and moved the results to a separate test record. Set the three lines of the Spec Header and the separate changelog file. Changed the Chapter 7 verdicts to PASS / FAIL / NA, and added rows. Added traces columns to the tables of Chapters 4 and 5 and to the 6.x case tables. Added the Basis column to the requirement table, limited each requirement sentence to one main verb, and had every spec write the use cases of 2.1. Changed the ID numbers to start at 1 with no leading zeros. Changed the threshold for keeping JSON to whether one reading of the spec and the code fits in about one tenth of the window of the AI in use (about 5,000 lines of product code for a window of 1,000,000 tokens), and allowed a DB in place of JSON. Added "Deciding Names" to Operations (who decides, how to choose, checking a name which the AI gives, wording IDs, provisional names), and added the bulk replacement mechanism to "Renaming Steps", and set the form of the rows of the UI text and the place of the ID registry (Appendix A.4). Added the Target column to the Chapter 7 table, and set the columns of 5.x UI Elements Map. Wrote the rules of ANMS, too, with the keywords of the strength table in Chapter 3 (shall, should, may, shall not, should not), and kept sentences without a keyword for explanations. Renamed open questions to open items (IDs `OPI-xxx`), and named the unimplemented mark, the provisional mark, and the open-item mark | Renumber the sections to the new chapter structure. Give IDs and parent IDs to the items of Chapters 1-3. Write the use cases in Chapter 2. Write the requirements in an "ID / Requirement sentence / traces / Basis" table. Order the conditions of Complex requirements as Where → While → When. Tag the scenarios with use case marks, and move the results to the test record. Write the three lines of the Spec Header, and move the changelog to a separate file. Add a traces column to the tables of Chapters 4 and 5 and to the 6.x case tables. Move the undecided points to Appendix A.3. Add `renames[]` to the glossary JSON. Give IDs (`IMPS-xxx`) to the Chapter 5 implementation specifications. Change the Chapter 7 verdicts to PASS / FAIL / NA, and add the rows NDD, Minimal Comparison, Design Patterns, State Machine, Compatibility, and Least Privilege. Split each requirement with two or more responses into one requirement per response. Give each new ID the form `PREFIX-number` (example: `FR-1`), and keep the earlier IDs in the original form. Add rows for the external identifiers to the glossary. Give each row of the UI text an `id` and one of `text` or `term`, and give each `text` row which holds the name of a screen part `checkedBasis` or `provisional`. Place the ID registry in Appendix A.4. In 1.7, write the estimated line count, the window size of the AI in use, and the decision on whether to keep JSON or a DB. For a spec whose one reading exceeds about one tenth of the window, move the glossary, the ID registry, and the state transition table to JSON or a DB. Give each glossary row `checkedBasis` or `provisional`. When an earlier prefix collides with a prefix of ANMS, change the earlier prefix once. Add the Target column to the Chapter 7 table. In a glossary kept only as a table, add English columns for the term and the definition. Change 5.x UI Elements Map to the columns Wording ID / Screen / Part / Name / Ruling Record or Provisional Mark / traces. Change the prefix `OPQ` of open question IDs to `OPI` (example: `OPQ-12` becomes `OPI-12`), also in the `Unimplemented:` and `Provisional:` comments. Change the mark of a stopped place in spec sentences from `(undecided: …)` to `(unimplemented: …)` |

---

## References

1. Martin, R.C. "[The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)" — Stable Dependencies Principle (SDP), Stable Abstractions Principle (SAP)
2. Mavin, A., et al. "[EARS: Easy Approach to Requirements Syntax](https://ieeexplore.ieee.org/document/5328509)" — IEEE, 2009
3. Cucumber. "[Gherkin Reference](https://cucumber.io/docs/gherkin/reference/)"
4. Starke, G. "[arc42 Architecture Template](https://arc42.org/)"
5. ISO/IEC/IEEE. "[29148:2018 — Requirements Engineering](https://www.iso.org/standard/72089.html)"
6. Bradner, S. "[RFC 2119 — Key words for use in RFCs to Indicate Requirement Levels](https://datatracker.ietf.org/doc/html/rfc2119)" — IETF, 1997
7. Leiba, B. "[RFC 8174 — Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://datatracker.ietf.org/doc/html/rfc8174)" — IETF, 2017
8. Nygard, M. "[Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)" — ADR format reference
