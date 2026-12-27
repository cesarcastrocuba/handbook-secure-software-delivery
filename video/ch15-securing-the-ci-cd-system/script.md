---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch15-securing-the-ci-cd-system.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 15, Securing the CI/CD System

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: The delivery platform is tier zero.

Securing the delivery pipeline. A pipeline has entry points, privileges and assets like any system,
and a threat model reveals risks invisible from one repository.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch15-landscape-light.svg`)
- card: ch15
- reveal: main @checklist | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, a review checklist: the platform threat modeled and
classified as tier zero, trust zones for builds and releases, and ephemeral, isolated runners. In
short, treat the delivery platform as tier zero infrastructure. The key ideas: every job runs code,
sometimes an attacker's, so isolation limits its reach, and pipelines authenticate without stored
secrets. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 3, Section 15.3); the answer in Appendix I
- screen: *How should deployment to production be authorized? @deployment | Answer: automated for
  routine, manual for high risk @routine | More questions in the chapter review @more

A question from the chapter review: how should deployment to production be authorized? Think about
it. Manual approval of every deployment slows delivery. Automated checks are fast with strong tests
and provenance. Most combine both: automated for routine changes, manual for high risk. The chapter
review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: hardening the shared build platform @example | Practice: flashcards, quiz,
  mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example hardens the shared build platform in stages ordered by risk,
starting with hardware keys for administrators. Then practice the chapter with its flashcards, quiz,
mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
