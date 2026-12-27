---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch07-static-and-composition-analysis.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 7, Static and Composition Analysis

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Run few tools well.

Static and composition analysis. The advice is to run few tools well. Most code comes from open
source, so composition analysis is essential.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch7-landscape-light.svg`)
- card: ch7
- reveal: main @signal | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, which signal answers which question about a
vulnerability: severity, exploitation, exposure, and reachability. In short, static analysis ranges
from pattern matchers to whole program engines, each fit for a different place. The key ideas:
credentials in repositories are among the most exploited weaknesses, and push protection and
federation stop them better than scanning. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3, Section 7.3); the answer in Appendix I
- screen: *Where should secrets be stopped? @secrets | Answer: remove long lived secrets with
  federation @federation | More questions in the chapter review @more

A question from the chapter review: where should secrets be stopped? Think about it. Scanning after
commit means every finding needs rotation, and push protection misses generic secrets. Removing long
lived secrets with federation is strongest, because it leaves the fewest to leak. The chapter review
has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: forty repositories under one baseline @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example replaces four analyzers and two composition tools with one
reusable pipeline baseline for forty repositories. Then practice the chapter with its flashcards,
quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
