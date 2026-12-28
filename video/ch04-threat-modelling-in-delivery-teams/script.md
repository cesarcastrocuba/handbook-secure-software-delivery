---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch04-threat-modelling-in-delivery-teams.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 4, Threat Modelling in Delivery Teams

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Model threats of changes, not only of systems.

Threat modeling within delivery teams. Teams need threat models smaller and more frequent than the
classic design document.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch4-landscape-light.svg`)
- card: ch4
- reveal: main @checklist | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, a review checklist: a living threat model stored
with the code of each important service, and triggers that decide when a change needs one. In short,
model the threats of changes, not only of systems. The key ideas: match the technique to the change,
keep the model as code, and remember that events and agents bring new threats. Six sections cover
it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 1, Section 4.1); the answer in Appendix I
- screen: *What does modeling a change add? @change | Answer: it keeps pace with frequent delivery
  @pace | More questions in the chapter review @more

A question from the chapter review: what does modeling a change add to a living model of the whole
system? Think about it. A periodic system model is complete but soon outdated. Modeling each change,
on a living model kept with the code, keeps pace with frequent delivery. Important services need
both. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: threat modeling a change, not a system @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example models one change: signing in with a code sent by text
message, updating the living model with three new flows. Then practice the chapter with its
flashcards, quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
