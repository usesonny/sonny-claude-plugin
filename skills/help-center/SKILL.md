---
name: help-center
description: Write and update Sonny help center articles. Use when the user wants a new help article, wants to fix or refresh an existing one, or wants to turn a resolved conversation or a repeated customer question into documentation.
---

# Help center articles

Published articles appear in the public help center and are added to the AI assistant's knowledge. Create and edit articles as drafts, and publish only when the user asks.

## 1. Pick the help center

Each channel (`source`) has its own help center. Call `list_sources` and use the right `sourceId`. `get_help_center` shows that help center's settings.

## 2. Look for an existing article

Before writing, call `list_kb_articles` for that `sourceId` and read close matches with `get_kb_article`. If an article already covers the topic, improve it with `update_kb_article` rather than adding a duplicate.

## 3. Write it

- Title: what the reader wants to do, at most 160 characters. For example, "Change your delivery address".
- Excerpt: one sentence, at most 200 characters.
- Body in markdown (`bodyFormat=markdown`). Give the short answer first, then numbered steps, then any exceptions.
- Category: choose a `categoryId` from `list_kb_categories`.
- When you work from a customer conversation, remove the customer's name, email, order numbers and anything else that identifies them.

## 4. Save as a draft

Call `create_kb_article` with `status=draft`, which is the default. Tell the user the title and summarize what the article says.

## 5. Publish when asked

Set `status=published` with `update_kb_article`. Tell the user the article is live, and that the AI assistant will now use it to answer customers.
