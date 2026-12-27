---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch23-measuring-and-scaling-secure-delivery.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 23, Measuring and Scaling Secure Delivery

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Measure security and delivery together.

Measuring and scaling secure delivery. Security programs often measure activity and delivery teams
measure flow; a balanced scorecard looks at both.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch23-landscape-light.svg`)
- card: ch23
- reveal: main @checklist | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, a review checklist: outcome, coverage, delivery and
experience measured together, each headline metric with a counter metric. In short, improve neither
security nor delivery at the other's expense. The key ideas: slow, noisy tools get worked around,
and practices spread when the secure way is also the easy way. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 23.2); the answer in Appendix I
- screen: *How should a noisy but important check be handled? @noisy | Answer: block if severe; warn
  while tuning; or move it later @block | More questions in the chapter review @more

A question from the chapter review: how should a noisy but important check be handled? Think about
it. Keep it blocking when the risk is severe and a fix is near. Make it warn while you tune it. Or
move it to a later stage with triage, so engineers are unblocked. The chapter review has more
questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: two years of the program in numbers @example | Practice: flashcards, quiz,
  mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example reports two years of the program, with long lived pipeline
credentials down from fourteen to none. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
