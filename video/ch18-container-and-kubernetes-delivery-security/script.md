---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch18-container-and-kubernetes-delivery-security.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 18, Container and Kubernetes Delivery Security

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Minimal, hardened, frequently rebuilt images.

Container and cluster delivery security. The image is the unit of delivery, and its contents decide
what an attacker finds after a compromise.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch18-landscape-light.svg`)
- card: ch18
- reveal: main @image | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, a base image strategy: public general purpose bases,
public minimal bases pinned, or minimal bases built internally. In short, build every image from a
few minimal, hardened, frequently rebuilt bases. The key ideas: an image is secure only on the day
it is built, and workload settings limit what a compromise can do. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3, Section 18.3); the answer in Appendix I
- screen: *How should workload security settings be applied? @settings | Answer: template defaults
  plus admission enforcement @template | More questions in the chapter review @more

A question from the chapter review: how should workload security settings be applied? Think about
it. Guidance alone drifts, and template defaults can be edited away. For shared clusters, template
defaults plus admission enforcement keep settings consistent, with an exception process. The chapter
review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: rebuilding every image within two days @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example consolidates to four approved bases and an automated rebuild
chain that refreshes every image within two days. Then practice the chapter with its flashcards,
quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
