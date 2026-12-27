---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch12-dependency-management.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 12, Dependency Management

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Choose dependencies deliberately.

Dependency management. Every dependency is a long term commitment whose risks become yours, so new
ones deserve vetting.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch12-landscape-light.svg`)
- card: ch12
- reveal: main @approved | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, how new dependencies are approved: developer
judgment with a checklist, an approved list with light exceptions, or a strict allow list. In short,
lock every version and install only through a controlled internal registry. The key ideas: update in
small automated steps with a short delay for new releases, and protect internal names from confusion
attacks. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 12.2); the answer in Appendix I
- screen: *Public registries, an internal proxy, or vendoring? @registries | Answer: an internal
  proxy registry suits most @proxy | More questions in the chapter review @more

A question from the chapter review: public registries, an internal proxy registry, or vendored
dependencies? Think about it. Public registries give no control or record. An internal proxy suits
most organizations, adding policy, caching and logging. Vendoring suits embedded products with long
support. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: a curated registry for the storefront @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example puts the storefront's sixteen hundred packages behind a
curated proxy that holds new versions for three days. Then practice the chapter with its flashcards,
quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
