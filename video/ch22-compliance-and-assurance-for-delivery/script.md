---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch22-compliance-and-assurance-for-delivery.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 22, Compliance and Assurance for Delivery

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Map each control once.

Compliance and assurance for delivery. Mapping delivery controls once to several standards avoids
parallel compliance programs.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch22-landscape-light.svg`)
- card: ch22
- reveal: main @parts | panel-info @short | panel-takeaways @ideas panel-when

Here is the chapter at a glance. At its center, the parts of the chapter: mapping controls to
standards, product conformity, evidence from pipelines, attestations, and auditing continuous
delivery. In short, map each delivery control once to all the standards it satisfies. The key ideas:
the delivery system already records almost everything an auditor needs; the work is collecting it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3, Section 22.3); the answer in Appendix I
- screen: *How should auditors access pipeline evidence? @auditors | Answer: exports from the
  evidence store, then read only queries @exports | More questions in the chapter review @more

A question from the chapter review: how should auditors access evidence from pipelines? Think about
it. Prepared packs are familiar but costly per audit. Exports from the evidence store let auditors
test whole populations. Read only query access takes the least effort, once trust exists. The
chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: payment card evidence without screenshots @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example maps each payment card requirement to controls and queries, so
release records become the evidence. Then practice the chapter with its flashcards, quiz, mind map
and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
