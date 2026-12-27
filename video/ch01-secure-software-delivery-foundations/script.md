---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch01-secure-software-delivery-foundations.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 1, Secure Software Delivery Foundations

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: The delivery system is part of the product.

Secure software delivery foundations. The systems that build software hold the keys to production,
so the delivery system is itself an attack surface.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch1-landscape-light.svg`)
- card: ch1
- reveal: main @backbone | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the backbone of the approach: a phased lifecycle
with gates, continuous checks with review by risk, or practices each team chooses. In short, treat
the delivery system as part of the product. The key ideas: shift left is only half the picture,
since some checks belong in test or production, and secure defaults beat fixing instances. Six
sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3, Section 1.3); the answer in Appendix I
- screen: *Where should a slow or noisy check run? @slow | Answer: blocking if precise and severe;
  nightly if slow or noisy; in production if it needs a running system @precise | More questions in
  the chapter review @more

A question from the chapter review: where should a slow or noisy security check run? Think about it.
On every pull request only when it is precise and the flaw severe. Slow or noisy checks run nightly,
with findings triaged in batches. Some need a running system, in test or production. The chapter
review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: baseline of the checkout delivery system @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example maps every path from a change to production for the checkout's
forty repositories, and checks each one. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
