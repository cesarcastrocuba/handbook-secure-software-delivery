---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch10-securing-ai-assisted-development.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 10, Securing AI-Assisted Development

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Assistants are powerful but untrusted contributors.

Securing development assisted by artificial intelligence. Coding tools range from autocomplete to
autonomous agents, and each step adds capability and risk.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch10-landscape-light.svg`)
- card: ch10
- reveal: main @example | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the worked example: letting a coding agent open pull
requests safely across forty repositories. In short, treat assistants as powerful but untrusted
contributors. The key ideas: guardrails sit around the tool, its environment and its output, and
what an assistant sees decides what it can leak. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4, Section 10.4); the answer in Appendix I
- screen: *How should the provenance of generated code be recorded? @provenance | Answer: trailers
  and labels for agent changes @trailers | More questions in the chapter review @more

A question from the chapter review: how should the provenance of generated code be recorded? Think
about it. No record makes investigation impossible. Trailers and labels on agent changes cover the
useful cases at low cost. Full session logs suit regulated products with heavy agent use. The
chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: letting a coding agent open pull requests safely @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example runs each agent task in a disposable sandbox, with network
access only to source control, packages and the approved model. Then practice the chapter with its
flashcards, quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
