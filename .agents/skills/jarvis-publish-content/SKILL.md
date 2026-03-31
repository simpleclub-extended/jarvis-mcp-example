---
name: jarvis-publish-content
description: Link content to topics and publish topics, exercises, lessons, and text explanations in Jarvis. Use when asked to link an exercise to a topic, publish content, make content live, or complete the content creation workflow.
argument-hint: <topic identifier or content identifier to publish>
---

# Jarvis Publish Content

Use this skill to link content into topic stories and publish content in the Jarvis CMS on **staging**.

## Scope

Use this skill when the user wants to:

- Link an exercise or lesson to a content topic's story
- Link a text explanation to a content topic
- Publish a topic, exercise, lesson, or text explanation
- Unpublish content
- Complete the content creation workflow (link + publish)

Do not use this skill for:

- Searching content (use `jarvis-search-content` instead)
- Creating topics or writing content (use `jarvis-create-content` instead)

## Workflow

### 1. Link content to a topic

After creating content, it must be linked to a topic's story before it appears in the learning flow.

**Link an exercise to a topic:**
```
jarvis_link_content_to_topic({
  contentType: "exercise",
  topicIdentifier: "content/internal/topics/<content-topic-id>",
  exerciseIdentifier: "content/internal/exercises/<exercise-id>"
})
```

**Link a lesson to a topic:**
```
jarvis_link_content_to_topic({
  contentType: "lesson",
  topicIdentifier: "content/internal/topics/<content-topic-id>",
  lessonIdentifier: "content/internal/lessons/<lesson-id>"
})
```

**Link a text explanation to a topic:**
```
jarvis_link_content_to_topic({
  contentType: "textExplanation",
  topicIdentifier: "content/internal/topics/<content-topic-id>",
  parentTopicIdentifier: "content/internal/topics/<content-topic-id>"
})
```

Note: For text explanations, `parentTopicIdentifier` is typically the same as `topicIdentifier` — the content topic itself owns its text explanation.

### 2. Verify links

After linking, verify the content appears in the topic story:

```
jarvis_list_topic_content({
  filter: "topicIdentifier:content/internal/topics/<content-topic-id>",
  pageSize: 50
})
```

This returns all exercises, lessons, and videos linked to the topic.

### 3. Publish content

Publish each piece of content individually. You should publish in bottom-up order: content first, then topics.

**Publish a text explanation:**
```
jarvis_publish_content({
  contentType: "textExplanation",
  action: "publish",
  topicIdentifier: "content/internal/topics/<content-topic-id>"
})
```

**Publish an exercise:**
```
jarvis_publish_content({
  contentType: "exercise",
  action: "publish",
  exerciseIdentifier: "content/internal/exercises/<exercise-id>"
})
```

**Publish a lesson:**
```
jarvis_publish_content({
  contentType: "lesson",
  action: "publish",
  lessonIdentifier: "content/internal/lessons/<lesson-id>"
})
```

**Publish a topic:**
```
jarvis_publish_content({
  contentType: "topic",
  action: "publish",
  topicIdentifier: "content/internal/topics/<topic-id>"
})
```

### 4. Unpublish content

To take content offline, or **before editing published content** (required for text explanations):

```
jarvis_publish_content({
  contentType: "topic",
  action: "unpublish",
  topicIdentifier: "content/internal/topics/<topic-id>"
})
```

### 5. Edit published content (unpublish → overwrite → republish)

Published text explanations **cannot be overwritten** directly. You must unpublish first:

```
# 1. Unpublish the text explanation
jarvis_publish_content({
  contentType: "textExplanation",
  action: "unpublish",
  topicIdentifier: "content/internal/topics/<content-topic-id>"
})

# 2. Overwrite with new content (see jarvis-create-content skill)
jarvis_create_content_from_markdown({
  contentType: "textExplanation",
  topicIdentifier: "content/internal/topics/<content-topic-id>",
  content: "<updated markdown>",
  overwriteExisting: true
})

# 3. Republish
jarvis_publish_content({
  contentType: "textExplanation",
  action: "publish",
  topicIdentifier: "content/internal/topics/<content-topic-id>"
})
```

For exercises/lessons, overwriting creates a **new identifier**. You must re-link the new content:

```
# 1. Overwrite exercise (creates new identifier)
jarvis_create_content_from_markdown({
  contentType: "exercise",
  topicIdentifier: "content/internal/topics/<content-topic-id>",
  name: "Updated Exercise",
  content: "<updated markdown>",
  overwriteExisting: true
})
# Response: { identifier: "content/internal/exercises/<new-id>" }

# 2. Link the new exercise to the topic
jarvis_link_content_to_topic({
  contentType: "exercise",
  topicIdentifier: "content/internal/topics/<content-topic-id>",
  exerciseIdentifier: "content/internal/exercises/<new-id>"
})
```

Note: The old exercise link remains as a stale entry in the topic story. This cannot currently be cleaned up via the MCP tools.

## Full End-to-End Example

After creating a content topic with a text explanation and an exercise using `jarvis-create-content`, the complete linking and publishing flow is:

```
# 1. Link the exercise to the topic story
jarvis_link_content_to_topic({
  contentType: "exercise",
  topicIdentifier: "content/internal/topics/<content-topic-id>",
  exerciseIdentifier: "content/internal/exercises/<exercise-id>"
})

# 2. Verify links
jarvis_list_topic_content({
  filter: "topicIdentifier:content/internal/topics/<content-topic-id>"
})

# 3. Publish text explanation
jarvis_publish_content({
  contentType: "textExplanation",
  action: "publish",
  topicIdentifier: "content/internal/topics/<content-topic-id>"
})

# 4. Publish exercise
jarvis_publish_content({
  contentType: "exercise",
  action: "publish",
  exerciseIdentifier: "content/internal/exercises/<exercise-id>"
})

# 5. Publish the content topic itself
jarvis_publish_content({
  contentType: "topic",
  action: "publish",
  topicIdentifier: "content/internal/topics/<content-topic-id>"
})

# 6. Publish parent topics up the chain (subtopic, topic) if they are new
jarvis_publish_content({
  contentType: "topic",
  action: "publish",
  topicIdentifier: "content/internal/topics/<subtopic-id>"
})
```

## Known Issues

- **Exercise publishing may return 400**: Some exercises fail to publish if the exercise data doesn't pass server-side validation (e.g. missing difficulty, level, or draw mode). The exercise is still created and linked — it just can't be published until any validation issues are resolved in Jarvis UI.
- **Parent topic publishing may return 400**: Higher-level topics (topic, subtopic) sometimes fail to publish if not all children or content meet validation requirements. Publish what you can and report failures to the user.
- When publish fails with a 400, the content is NOT lost — it remains in draft/unpublished state and can be published later via the Jarvis UI.

## Safety Rules

- Always confirm with the user before publishing to ensure they are happy with the content
- Publishing on staging is safe — it does not affect production
- Unpublishing is reversible, but confirm before doing so
- Verify content is linked correctly before publishing

## Reporting

Always report:
- Each link created (content type, content identifier, target topic)
- Each publish/unpublish action taken (content type, identifier, action)
- The final state: list of published content in the topic
- Any errors or warnings from the API
