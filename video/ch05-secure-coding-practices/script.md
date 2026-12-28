---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch05-secure-coding-practices.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 5, Secure Coding Practices

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Eliminate classes, not instances.

Secure coding practices. Working on vulnerability classes, families of weaknesses with a common
cause, lets teams remove whole classes instead of chasing bugs.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch5-landscape-light.svg`)
- card: ch5
- reveal: main @example | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the worked example: removing a class of injection
bugs from an old reporting and search module of the order service. In short, eliminate vulnerability
classes instead of fixing instances. The key ideas: memory safe languages remove many serious bugs,
and modern frameworks prevent whole classes when used as intended. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3, Section 5.3); the answer in Appendix I
- screen: *Where should security settings live? @settings | Answer: a shared library, plus the
  template, plus checks @library | More questions in the chapter review @more

A question from the chapter review: where should security settings live so that defaults hold across
services? Think about it. Per service is flexible but inconsistent, and a template alone drifts. For
many teams, use a shared library plus the template plus checks, owned by the platform. The chapter
review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: removing a class of injection bugs @example | Practice: flashcards, quiz,
  mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example finds thirty seven places that built queries from strings and
replaces them with a typed query builder. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
