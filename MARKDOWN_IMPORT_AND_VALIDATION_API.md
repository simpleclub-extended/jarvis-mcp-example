# Jarvis Markdown Import and Validation API

This document describes the current public markdown validation and markdown import endpoints in the Jarvis domain.

It is intended for external API consumers who want to:

- validate markdown before import
- import exercises from markdown
- import lessons from markdown
- import text explanations from markdown
- understand the currently supported markdown structures, metadata, and warnings

## Overview

Jarvis exposes two related endpoint families:

- validation endpoints: check whether submitted markdown can be processed and whether it follows the required content-type rules
- import endpoints: convert markdown into Jarvis content and create the corresponding entities

For exercises and lessons, Jarvis uses HTML comments containing JSON metadata to split the markdown into tasks and sections.

For text explanations, Jarvis accepts normal markdown without task markers.

## Authentication

All endpoints in this guide require authentication accepted by the Jarvis API.

The API accepts either:

- internal API authentication
- an ID token accepted by the Jarvis API

## Base Behavior

Jarvis processes markdown in this order:

1. standardize the markdown input
2. tokenize the markdown with GitHub-Flavored Markdown parsing enabled
3. apply content-type-specific validation rules if you called a specialized validation endpoint
4. convert markdown tokens into Jarvis content components during import

Important implementation details:

- validation endpoints return HTTP `200` for semantically invalid markdown if the request itself is valid JSON and passed schema validation; semantic problems are reported inside `isValid`, `errors`, and `warnings`
- malformed request bodies return HTTP `400`
- validation requests accept a single `content` field and reject content above `40000` characters
- HTML comments used as metadata must contain valid JSON using double quotes
- invalid JSON inside a metadata HTML comment is ignored by the parser, which often results in follow-up errors such as missing task or missing question section

## Endpoint Summary

### Validation

| Endpoint | Purpose |
| --- | --- |
| `POST /v2/markdown:validate` | Generic markdown parse/component validation only |
| `POST /v2/text-explanations:validateMarkdown` | Validate text-explanation markdown |
| `POST /v2/exercises:validateMarkdown` | Validate exercise markdown |
| `POST /v2/lessons:validateMarkdown` | Validate lesson markdown |

### Import

| Endpoint | Purpose |
| --- | --- |
| `POST /v2/text-explanations:extractFromMarkdown` | Create a text explanation from markdown |
| `POST /v2/exercises:extractFromMarkdown` | Create an exercise from markdown |
| `POST /v2/lessons:extractFromMarkdown` | Create a lesson from markdown |

## Validation Endpoints

### Shared request schema

All validation endpoints use the same request body:

```json
{
  "content": "...markdown..."
}
```

### Shared response schema

All validation endpoints return:

```json
{
  "isValid": true,
  "errors": [],
  "warnings": []
}
```

When validation fails semantically:

```json
{
  "isValid": false,
  "errors": [
    {
      "message": "Task 1: Missing question section with <!-- { \"collectionType\": \"question\", ... } -->",
      "severity": "error"
    }
  ],
  "warnings": []
}
```

Response field details:

- `isValid`: `true` when no validation errors were produced
- `errors`: semantic validation failures
- `warnings`: non-blocking issues
- `line`: part of the DTO contract, but current validation rules usually do not populate it

### `POST /v2/markdown:validate`

This is the generic markdown validator.

Use it when you only need to know whether Jarvis can parse the markdown and convert it into components.

This endpoint does not enforce exercise or lesson task structure. It is therefore not a substitute for the specialized exercise or lesson validators.

Recommended use cases:

- validating text explanations
- checking general markdown syntax/conversion compatibility
- confirming that content produces components at all

### `POST /v2/text-explanations:validateMarkdown`

This endpoint validates text explanations using the generic markdown validation flow.

Use this for explanatory content that does not use task metadata comments.

Supported content includes standard markdown features such as:

- headings
- paragraphs
- lists
- blockquotes
- tables
- code fences
- inline code
- TeX formulas
- images
- horizontal rules

The only hard validation failures currently enforced here are generic parsing failures and empty content.

### `POST /v2/exercises:validateMarkdown`

This endpoint validates exercise-specific structure, metadata, and question content.

Use this before calling the exercise import endpoint.

Exercise validation enforces task separators, question metadata, and supported question types. Detailed rules are documented in [Exercise Format](#exercise-format).

### `POST /v2/lessons:validateMarkdown`

This endpoint validates lesson-specific structure, metadata, and answer-type behavior.

Use this before calling the lesson import endpoint.

Lesson validation enforces task separators, required `answerType`, required solution sections, and different rules for `next` versus `regular`. Detailed rules are documented in [Lesson Format](#lesson-format).

## Import Endpoints

All three import endpoints create content in Jarvis and return the created entity identifier plus a Jarvis URL.

### Shared overwrite header

All import endpoints support the optional header:

```http
simpleclub-overwrite: true
```

Accepted truthy values:

- `true`
- `1`

When this header is truthy, Jarvis deletes existing content of the same target type for the target topic before importing the new content.

### Shared import response schema

```json
{
  "identifier": "content/internal/...",
  "jarvisUrl": "https://..."
}
```

### `POST /v2/text-explanations:extractFromMarkdown`

Request body:

```json
{
  "topicIdentifier": "topics/internal/<topic-id>",
  "content": "# Title\n\nNormal markdown content"
}
```

Behavior:

- the target topic must exist
- no task/question/solution comment structure is required
- markdown is converted directly into presentation components
- if overwrite is enabled, existing presentations for the topic are deleted first

### `POST /v2/exercises:extractFromMarkdown`

Request body:

```json
{
  "topicIdentifier": "topics/internal/<topic-id>",
  "name": "My exercise set",
  "content": "<!-- { \"contentType\": \"task\" } -->\n..."
}
```

Behavior:

- the target topic must exist
- the markdown is split into tasks using task metadata comments
- each task creates a question and a solution entity
- if overwrite is enabled, existing exercises for the topic are deleted first

### `POST /v2/lessons:extractFromMarkdown`

Request body:

```json
{
  "topicIdentifier": "topics/internal/<topic-id>",
  "name": "My lesson",
  "content": "<!-- { \"contentType\": \"task\", \"answerType\": \"next\" } -->\n..."
}
```

Behavior:

- the target topic must exist
- the markdown is split into tasks using task metadata comments
- lesson tasks are imported sequentially
- if overwrite is enabled, existing lessons for the topic are deleted first

## Common Markdown Structure for Exercises and Lessons

Exercises and lessons are divided into tasks.

Each task starts with an HTML comment containing JSON metadata:

```html
<!-- { "contentType": "task" } -->
```

Inside each task, Jarvis expects sections identified by `collectionType` metadata comments:

```html
<!-- { "collectionType": "question" } -->
Question content

<!-- { "collectionType": "solution" } -->
Solution content
```

Important notes:

- metadata comments must be valid JSON
- JSON keys and string values must use double quotes
- for lessons and exercises, Jarvis groups content by these metadata comments rather than by visual markdown layout alone
- task-level and question-level metadata are merged during processing
- if the same key is present in both, task metadata takes precedence during import/validation merging

## Exercise Format

Exercises are task-based assessment content.

### Required structure

Every exercise task must have:

- a task comment with `contentType: "task"`
- a question section with `collectionType: "question"`
- question content

The solution section is supported and recommended, but current validation treats an empty solution as a warning rather than an error.

### Exercise metadata

Question metadata supports:

- `collectionType`: must be `"question"`
- `points`: positive number, either on the task metadata or on the question metadata
- `questionType`: optional for most questions; use `"selectables"` for dropdown questions. Other supported values are `"freeTextTask"` and `"multipleChoiceTask"`
- `freeTextTaskType`: required if `questionType` is `"freeTextTask"`
- `freeTextTaskExpectation`: supported by import for free-text tasks and strongly recommended, but it is not currently enforced by schema validation

Supported `freeTextTaskType` values:

- `describe`
- `name`
- `compare`
- `explain`
- `coding_sql`
- `coding_python`
- `coding_java`
- `coding_math`
- `calculate`

### Example exercise task

```html
<!-- { "contentType": "task", "points": 1 } -->

<!-- { "collectionType": "question", "questionType": "freeTextTask", "freeTextTaskType": "explain", "freeTextTaskExpectation": "Explain why the value changes." } -->

### Explain the result

Why does the output increase over time?

<!-- { "collectionType": "solution" } -->

Because each step adds another positive contribution.
```

### Exercise question types

Exercises currently support three practical patterns:

- free-text tasks
- checkbox-based multiple choice questions
- dropdown/selectable questions

#### Checkbox MCQ behavior for exercises

Checkbox syntax:

```md
- [x] Correct option
- [ ] Incorrect option
```

Current validation behavior for exercises is intentionally tolerant:

- missing correct answers produce a warning, not an error
- fewer than 2 options produce a warning, not an error

This is different from lessons, which still validate MCQs strictly.

#### Dropdown/selectable behavior for exercises

Exercises support dropdown placeholders using this syntax:

```text
▼「Option A▿✓Option B✓▿Option C」
```

Dropdown questions must set `questionType` to `"selectables"`, and each placeholder must mark its correct answer inline with `✓...✓`.

Detailed dropdown rules are documented in [Dropdown / Selectable Questions](#dropdown--selectable-questions).

## Lesson Format

Lessons use the same task-and-section mechanics as exercises, but add `answerType` and stricter structure rules.

### Required structure

Every lesson task must have:

- a task comment with `contentType: "task"`
- a question section with `collectionType: "question"`
- a solution section with `collectionType: "solution"`

### Lesson metadata

Question metadata supports:

- `collectionType`: must be `"question"`
- `answerType`: required and must be `"next"` or `"regular"`
- `points`: optional, but if present for `regular` it must be a positive number
- `questionType`: optional for most questions; use `"selectables"` for dropdown questions. Other supported values are `"freeTextTask"` and `"multipleChoiceTask"`
- `freeTextTaskType`: required if `questionType` is `"freeTextTask"`

### `answerType: "next"`

Use `next` for contextual or flavor-text steps.

Rules:

- question content must not be empty
- checkbox items are not allowed
- dropdown placeholders are not allowed
- a solution section is still required
- the solution section may be empty
- `points` should not be present; if it is present, validation produces a warning

Example:

```html
<!-- { "contentType": "task", "answerType": "next" } -->

<!-- { "collectionType": "question" } -->

### Introduction

You are preparing a motor for installation in a factory setting.

<!-- { "collectionType": "solution" } -->
```

### `answerType: "regular"`

Use `regular` for actual interactive tasks.

Rules:

- supports free text, checkbox MCQ, and dropdown/selectable questions
- if `points` is present, it must be positive
- if the solution is empty, validation produces a warning
- during import, points default to `1` when omitted

Example:

```html
<!-- { "contentType": "task", "answerType": "regular", "points": 1 } -->

<!-- { "collectionType": "question" } -->

### Choose the correct answer

- [x] Correct
- [ ] Incorrect

<!-- { "collectionType": "solution" } -->

Explain why the correct option is right.
```

### Checkbox MCQ behavior for lessons

Lessons validate checkbox MCQs strictly:

- at least 2 checkbox options are required
- at least one option must be marked with `[x]`
- checkbox items must not have empty text

## Dropdown / Selectable Questions

Dropdowns are supported in both exercises and lessons for interactive questions.

Syntax:

```text
▼「230V▿✓400V✓▿690V」
```

Rules enforced by validation:

- dropdown placeholders cannot be mixed with checkbox MCQ syntax in the same question
- `questionType` must be `"selectables"`
- each dropdown must mark exactly 1 correct option inline using `✓...✓`
- legacy `selectableAnswers` metadata is rejected
- each dropdown must contain at least 2 options
- dropdown options cannot be empty
- in lessons, dropdowns are only allowed for `answerType: "regular"`

Example:

```html
<!-- { "contentType": "task", "answerType": "regular", "points": 1 } -->

<!-- { "collectionType": "question", "questionType": "selectables" } -->

### Choose the correct values

The motor is rated for ▼「230V▿✓400V✓▿690V」. Therefore a ▼「✓Stern✓▿Dreieck▿Reihen」 connection is used.

<!-- { "collectionType": "solution" } -->

The correct values are 400V and Stern.
```

Implementation notes relevant to API consumers:

- tables are supported; dropdowns can appear in table cells
- each placeholder becomes its own selectable answer group during import
- the correct answer is read from the inline `✓...✓` marker, and the remaining placeholder options are stored as additional options

See also [DROPDOWN_SELECTABLES.md](./DROPDOWN_SELECTABLES.md) for a shorter consumer-facing update focused only on dropdown support.

## Text Explanations

Text explanations do not use task metadata comments.

Use them for explanatory or instructional content that should be converted directly into presentation components.

Characteristics:

- pure markdown input
- no `contentType` or `collectionType` HTML comments required
- no exercise/lesson structural validation rules
- suitable for headings, prose, tables, code blocks, formulas, blockquotes, and images

Example:

````md
# Ohm's Law

Ohm's law describes the relation between voltage, current, and resistance:

$U = R \cdot I$

```python
voltage = resistance * current
```
````

## Common Error and Warning Patterns

These are common response messages you may see.

### Structural errors

- `Task 1: Must start with <!-- { "contentType": "task" } -->`
- `Task 2: Missing question section with <!-- { "collectionType": "question", ... } -->`
- `Task 3: Missing solution section`
- `No tasks found in exercise markdown`
- `No tasks found in lesson markdown`

### Metadata errors

- `Task 1: answerType: Required`
- `Task 1: points must be defined as a positive number in either task header or question metadata`
- `Task 1: freeTextTaskType is required when questionType is "freeTextTask"`

### Dropdown errors

- `Task 1: Dropdown placeholders require questionType "selectables"`
- `Task 1: selectableAnswers metadata is no longer supported for dropdown questions`
- `Task 1: Dropdown 1 must have at least 2 options`
- `Task 1: Dropdown 1 must mark exactly 1 correct option inline using ✓...✓`
- `Task 1: Dropdown 1 marks more than 1 correct option inline`
- `Task 1: Dropdown selectable syntax cannot be mixed with checkbox MCQ syntax`

### Warnings

- `Task 1: Solution is empty`
- `Task 1: Solution is empty for regular question`
- `Task 1: points should not be present for answerType "next"`
- `Task 1: Context separator (---) found. Ensure context and question are properly structured.`

## Recommended Integration Flow

For external consumers, the safest workflow is:

1. call the specialized validation endpoint for the content type you want to import
2. stop if `isValid` is `false`
3. review and optionally fix warnings before import
4. call the corresponding `extractFromMarkdown` endpoint
5. store the returned `identifier` and `jarvisUrl`

### Example validation request

```bash
curl -X POST "$JARVIS_API_BASE/v2/exercises:validateMarkdown" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data @- <<'JSON'
{
  "content": "<!-- { \"contentType\": \"task\", \"points\": 1 } -->\n\n<!-- { \"collectionType\": \"question\", \"questionType\": \"selectables\" } -->\n\nDie Spannung ist ▼「230V▿✓400V✓▿690V」.\n\n<!-- { \"collectionType\": \"solution\" } -->\n\nDie richtige Spannung ist 400V."
}
JSON
```

### Example import request

```bash
curl -X POST "$JARVIS_API_BASE/v2/exercises:extractFromMarkdown" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "simpleclub-overwrite: true" \
  --data @- <<'JSON'
{
  "topicIdentifier": "topics/internal/<topic-id>",
  "name": "Electrical basics",
  "content": "<!-- { \"contentType\": \"task\", \"points\": 1 } -->\n\n<!-- { \"collectionType\": \"question\", \"questionType\": \"selectables\" } -->\n\nDie Spannung ist ▼「230V▿✓400V✓▿690V」.\n\n<!-- { \"collectionType\": \"solution\" } -->\n\nDie richtige Spannung ist 400V."
}
JSON
```

## Summary of Current Differences by Content Type

| Content type | HTML metadata required | Specialized validation | Solution required | `answerType` required | Dropdowns supported |
| --- | --- | --- | --- | --- | --- |
| Text explanation | No | Yes, generic | No | No | Not as a question mechanic |
| Exercise | Yes | Yes | Optional but recommended | No | Yes |
| Lesson | Yes | Yes | Yes | Yes | Yes, only for `regular` |
