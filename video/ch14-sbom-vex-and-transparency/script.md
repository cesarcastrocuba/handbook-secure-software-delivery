---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch14-sbom-vex-and-transparency.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 14, SBOM, VEX and Transparency

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Know what is inside every artifact.

Software bills of materials and transparency. A bill of materials is useful only if machines can
read it and people agree on what it contains.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch14-landscape-light.svg`)
- card: ch14
- reveal: main @parts | panel-info @short | panel-takeaways @ideas panel-when

Here is the chapter at a glance. At its center, the parts of the chapter: formats, generation across
the lifecycle, exploitability statements, supplier bills, and regulatory obligations. In short,
generate them at build time for every artifact, and keep them searchable. The key ideas: each
lifecycle stage sees different things, and exploitability statements tell consumers which
vulnerabilities matter.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 14.2); the answer in Appendix I
- screen: *When should bills of materials be generated? @generated | Answer: at build time per
  artifact, plus runtime observation @build | More questions in the chapter review @more

A question from the chapter review: when should bills of materials be generated? Think about it.
From source manifests is easy but misses system packages. At build time per artifact, they are
accurate and tied to digests. Runtime observation adds reachability. The chapter review has more
questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: answering are we affected in one hour @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example links bills of materials to running workloads, so one query
answers whether a new flaw affects the retailer. Then practice the chapter with its flashcards,
quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
