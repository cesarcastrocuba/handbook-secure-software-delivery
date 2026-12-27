---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch13-build-integrity-and-provenance.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 13, Build Integrity and Provenance

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Every artifact carries evidence of its origin.

Build integrity and provenance. A build is trustworthy if its inputs are known and its process
cannot be influenced from outside.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch13-landscape-light.svg`)
- card: ch13
- reveal: main @verification | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the verification points, who verifies at each, and
which path for an unverified artifact each one stops. In short, make every artifact carry evidence
of its origin. The key ideas: build levels add assurance step by step, provenance is one kind of
attestation, and signatures bind artifacts to identities. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3, Section 13.3); the answer in Appendix I
- screen: *Which attestations should production artifacts carry? @attestations | Answer: provenance,
  bill of materials, scans and tests for critical services @provenance | More questions in the
  chapter review @more

A question from the chapter review: which attestations should production artifacts carry? Think
about it. Provenance alone verifies origin but not checks. Adding a bill of materials shows
contents. Critical services should carry provenance, bill of materials, scan and test attestations.
The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: reaching build level three for the order service @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example builds the order service with a trusted template that
application repositories reference but cannot change. Then practice the chapter with its flashcards,
quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
