---
name: jarvis-search-content
description: Search and explore Jarvis content — topics, exercises, lessons, and topic trees. Use when asked to find content, inspect topic structure, browse a subject, list what's in a topic, or get content as markdown for reference/inspiration.
argument-hint: <search query or topic identifier>
---

# Jarvis Search Content

Use this skill to search and explore content in the Jarvis CMS on **staging**.

## Scope

Use this skill when the user wants to:

- Find existing topics, exercises, or lessons by keyword
- Browse the topic tree (subject → topic → subtopic → content topic)
- List what content (exercises, lessons, videos) is linked to a topic
- Export a text explanation, exercise, or lesson as markdown
- Get inspiration or examples from existing content before creating new content

Do not use this skill for:

- Creating or modifying content (use `jarvis-create-content` instead)
- Linking or publishing content (use `jarvis-publish-content` instead)

## Topic Hierarchy

Jarvis organises content in a tree:

```
subject (e.g. "Informatik")
  └── topic (e.g. "Netzwerke und Netzwerktechnik")
        └── subtopic (e.g. "Netzwerkgrundlagen")
              └── content topic (e.g. "Client in Netzwerk einbinden")
                    ├── textExplanation (the main article)
                    ├── exercise(s)
                    └── lesson(s)
```

Topic identifiers always follow the pattern `content/internal/topics/<id>`.
Exercise identifiers follow `content/internal/exercises/<id>`.

## Workflow

### 1. Search for content

Use `jarvis_search_content` to find topics, exercises, or lessons by keyword:

```
jarvis_search_content({
  query: "Netzwerk",
  types: ["topic"],       // optional: "topic", "exercise", "lesson"
  topicType: "subject",   // optional: "subject", "topic", "subtopic", "content"
  limit: 10               // default 10, max 50
})
```

Search returns short identifiers (e.g. `xzPjX9M0FfrfIeYVqMYf`). To use them with other tools, prefix with `content/internal/topics/` or `content/internal/exercises/`.

### 2. Get topic details and tree

Use `jarvis_list_topics` to get full metadata for a topic:

```
jarvis_list_topics({
  filter: "topicIdentifier:content/internal/topics/<id>",
  pageSize: 1
})
```

This returns: type, name, alternativeNames, parents, children, status, lastPublished, color, exerciseIdentifiers.

Use `jarvis_get_topic_tree` to see the full root-to-leaf path:

```
jarvis_get_topic_tree({
  topicIdentifier: "content/internal/topics/<id>",
  fields: "identifier,name,type"    // default: "identifier,name"
})
```

Returns all paths from root to the given topic. Useful for understanding where a topic sits in the hierarchy and which subjects it belongs to.

### 3. List content linked to a topic

Use `jarvis_list_topic_content` to see exercises, lessons, and videos in a topic's story:

```
jarvis_list_topic_content({
  filter: "topicIdentifier:content/internal/topics/<id>",
  pageSize: 50
})
```

### 4. Export content as markdown

Use `jarvis_get_content_as_markdown` to export existing content:

**Text explanation:**
```
jarvis_get_content_as_markdown({
  contentType: "textExplanation",
  topicIdentifier: "content/internal/topics/<id>"
})
```

**Exercise:**
```
jarvis_get_content_as_markdown({
  contentType: "exercise",
  exerciseIdentifier: "content/internal/exercises/<id>"
})
```

**Lesson:**
```
jarvis_get_content_as_markdown({
  contentType: "lesson",
  lessonIdentifier: "content/internal/lessons/<id>"
})
```

Note: Some older exercises may fail to export due to schema validation issues with legacy data. This is expected — try a different exercise or skip.

#### Roundtrip behavior

When exporting content as markdown and re-importing it, be aware of these transformations:
- **Text explanations**: `<!-- theme: info -->` blockquotes may get an additional `<!-- theme: important -->` comment added during roundtrip. Code blocks without a language get tagged as `generic`.
- **Exercises**: `points` moves from the task comment to the question comment. JSON in comments gets minified (no spaces). Dropdown selectables in inline text may get broken onto separate lines.
- **Export for editing**: Use `jarvis_get_content_as_markdown` to get the current content, modify it, then use `jarvis_create_content_from_markdown` with `overwriteExisting: true` to update (see `jarvis-create-content` skill for editing workflow details).

## Reporting

Always report:

- What was searched for and the search parameters used
- Number of results found
- For topic trees: the full path from root to topic
- For content exports: a summary of the content structure and key sections

When showing identifiers, always include the full path form (e.g. `content/internal/topics/abc123`).

## Tips

- Start broad with search, then narrow using topic trees
- Use `topicType` filter to find only subjects, topics, subtopics, or content topics
- A topic with `type: "content"` is a leaf node that holds text explanations and exercises
- The `fields` parameter on `jarvis_get_topic_tree` controls verbosity — add `type`, `children`, `status` etc. as needed
- Export existing content as markdown for inspiration before creating similar content
