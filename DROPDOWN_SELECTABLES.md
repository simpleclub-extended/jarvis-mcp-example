# Dropdown / Selectable Markdown Support

Jarvis exercise and lesson markdown now supports dropdown-based selectable answers.

This document is a short consumer-facing update focused only on that capability.

## What changed

You can now embed dropdown placeholders directly inside exercise and lesson question content.

Jarvis converts each placeholder into a selectable answer component during import.

Supported endpoints:

- `POST /v2/exercises:validateMarkdown`
- `POST /v2/lessons:validateMarkdown`
- `POST /v2/exercises:extractFromMarkdown`
- `POST /v2/lessons:extractFromMarkdown`

## Syntax

Use this placeholder format inside question content:

```text
▼「Option A▿✓Option B✓▿Option C」
```

Notes:

- the prefix must be exactly `▼「`
- options are separated with the `▿` delimiter and the placeholder closes with `」`
- the correct option must be marked inline with `✓...✓`
- whitespace around options is trimmed automatically
- dropdowns can appear in normal text and in markdown table cells

## Required metadata

Whenever a question contains dropdown placeholders, the question metadata must include `questionType: "selectables"`.

Example:

```html
<!-- { "contentType": "task", "answerType": "regular", "points": 1 } -->

<!-- { "collectionType": "question", "questionType": "selectables" } -->

Die Nennspannung des Motors beträgt ▼「230V▿✓400V✓▿690V」. Deshalb wird eine ▼「✓Stern✓▿Dreieck▿Reihen」-Schaltung verwendet.

<!-- { "collectionType": "solution" } -->

Die Nennspannung beträgt 400V. Deshalb wird die Stern-Schaltung verwendet.
```

## Validation rules

Jarvis rejects dropdown questions when any of the following is true:

- `questionType` is missing or is not `"selectables"`
- a dropdown does not mark exactly 1 correct option inline with `✓...✓`
- legacy `selectableAnswers` metadata is still provided
- a dropdown has fewer than 2 options
- a dropdown contains an empty option
- dropdown syntax is mixed with checkbox syntax like `- [x]` or `- [ ]` in the same question

Lesson-specific rule:

- dropdowns are allowed only in `answerType: "regular"` lesson tasks
- dropdowns are not allowed in `answerType: "next"` lesson tasks

## Import behavior

During import, Jarvis creates one selectable answer group per dropdown placeholder.

For each dropdown:

- the correct answer comes from the inline `✓...✓` marker
- the remaining placeholder options are stored as additional options
- the visible placeholder is converted into a selectable component inside the question body

## Migration notes for existing consumers

If you already support checkbox MCQs or free-text tasks, dropdown questions add only two new requirements:

1. render dropdowns in markdown using `▼「...」`
2. mark the correct option inline using `✓...✓` and set `questionType` to `"selectables"`

You do not need a different endpoint. Use the existing exercise and lesson validation/import endpoints.

## Recommended rollout

1. validate dropdown content first with the specialized exercise or lesson validator
2. only import when `isValid` is `true`
3. keep using a non-empty solution section so authors can explain the correct answers to learners

For the full API guide, see [MARKDOWN_IMPORT_AND_VALIDATION_API.md](./MARKDOWN_IMPORT_AND_VALIDATION_API.md).
