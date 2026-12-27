---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch02-secure-development-programmes-and-maturity.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 2, Secure Development Programmes and Maturity

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Assess, then fund a roadmap.

Secure development programs and maturity. One framework states what must be achieved, one model
assesses maturity per practice, and one survey compares with peers.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch2-landscape-light.svg`)
- card: ch2
- reveal: main @functions | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the five business functions of the maturity model,
which group fifteen security practices. In short, turn the gaps into a funded roadmap tied to the
organization's risks. The key ideas: a descriptive survey should inform choices, not be copied, and
security champions need protected time, a mandate and a community. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 2.2); the answer in Appendix I
- screen: *How should the scope of a maturity assessment be chosen? @scope | Answer: whole
  organization if small; per unit if units differ; per critical product if a few carry the risk
  @small | More questions in the chapter review @more

A question from the chapter review: how should you scope a maturity assessment? Think about it. The
whole organization when it is small, with one delivery model. Per business unit when units differ in
risk or stack. Per critical product when a few products carry most of the risk. The chapter review
has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: from assessment to an eighteen month plan @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example assesses a product line of a hundred and forty engineers and
turns the gaps into an eighteen month plan. Then practice the chapter with its flashcards, quiz,
mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
