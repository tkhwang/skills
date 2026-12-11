---
module:
created: {{DATE}}
updated: {{DATE}}
---
# {{TITLE}}

<!--
You write this first. Each section starts with a guide comment like this one;
tk-intent removes the comment once the section has content.
It does not have to be complete. Leave a section empty and tk-intent will ask
about it in the interview. It will not ask what the code can answer.
This file stays here while the work is open; at signoff it gets its ID
(e.g. AGENT001) and moves to the intents folder.
When you are done: /tk-intent
-->

## Background
<!-- What hurts today, who feels it, and in which situation. Why now. -->

## Goal
<!-- What is different once this ships, in one or two sentences, from the user's
     or the system's point of view. Say what, not how. -->

## Non-goals
<!-- What this change deliberately does not do. Name the things that look
     related and would otherwise creep in. -->

## Success criteria
<!-- How you will know it is done: something observable (a number, a state,
     a screen). "It works well" is not a criterion. -->

## Constraints
<!-- Hard limits, not preferences: compatibility, performance, security,
     deadlines, external systems, things that must keep working. -->

## Requirements
<!-- What it has to do, as free bullets. tk-intent numbers them (R1, R2, ...),
     marks MUST / SHOULD, and attaches an acceptance criterion to each.
     If you already know, write it in that form:
     - R1 (MUST) <requirement> — acceptance: <observable condition> -->
- 

## Open questions
<!-- Decisions you have not made yet. tk-intent asks them one at a time and
     moves each answer to the Decision Log. -->

## Planning hints
<!-- Implementation ideas: file names, libraries, schemas. These guide tk-plan
     without becoming requirements. Implementation detail written under
     Requirements is moved here by tk-intent. -->

## Decision Log
<!-- Filled by tk-grill. One line per answer:
     YYYY-MM-DD · Q<n> [1|2] <title> → <answer> · <why>
     [1] policy / architecture, [2] implementation choice -->
