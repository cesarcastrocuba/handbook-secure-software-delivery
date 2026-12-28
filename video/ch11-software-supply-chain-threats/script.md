---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch11-software-supply-chain-threats.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 11, Software Supply Chain Threats

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Consider attacks on every link.

Software supply chain threats. A taxonomy of attacks by where the attacker intervenes helps check
that controls cover every link.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch11-landscape-light.svg`)
- card: ch11
- reveal: main @takeaway | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the key takeaway in four parts: sources,
dependencies, build and distribution, and the delivery system itself. In short, map the whole chain,
from source to running service. The key ideas: public incidents are the best teachers, and not every
link carries the same risk: reach and health signals rank them. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4, Section 11.4); the answer in Appendix I
- screen: *A component with high reach and weak health? @component | Answer: pin and review, fork
  it, or replace it @pin | More questions in the chapter review @more

A question from the chapter review: how do you handle a component with high reach but weak health
signals? Think about it. Pin it and review updates when it is stable and needed. Fork it internally
when it is small and highly privileged. Replace it when a healthier alternative exists. The chapter
review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: mapping the checkout's supply chain @example | Practice: flashcards, quiz,
  mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example maps the checkout's chain from manifests, lock files,
pipelines and runners, and ranks components by reach. Then practice the chapter with its flashcards,
quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
