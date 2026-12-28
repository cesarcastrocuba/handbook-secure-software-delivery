---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch16-infrastructure-as-code-security.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 16, Infrastructure as Code Security

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Changes only through reviewed code.

Infrastructure as code security. One line of infrastructure code can make a database public or grant
administrator rights.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch16-landscape-light.svg`)
- card: ch16
- reveal: main @example | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the worked example: secure modules for the landing
zone that provides accounts, networks, identity and logging. In short, infrastructure changes flow
only through reviewed code and pipelines. The key ideas: checking code and plans before they apply
is far cheaper than fixing running infrastructure, and real infrastructure drifts. Six sections
cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 16.2); the answer in Appendix I
- screen: *Where should infrastructure policy be evaluated? @policy | Answer: source plus plan
  checks; add runtime for regulated estates @plan | More questions in the chapter review @more

A question from the chapter review: where should infrastructure policy be evaluated? Think about it.
Scanning source alone misses resolved values. Adding plan checks sees the final configuration.
Regulated estates add runtime compliance, because drift is possible. The chapter review has more
questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: secure modules for the landing zone @example | Practice: flashcards, quiz,
  mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example builds secure modules for the five most used resource types,
and blocks five high impact conditions at plan time. Then practice the chapter with its flashcards,
quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
