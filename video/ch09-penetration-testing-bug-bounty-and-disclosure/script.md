---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch09-penetration-testing-bug-bounty-and-disclosure.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 9, Penetration Testing, Bug Bounty and Disclosure Programmes

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Human testing as a continuous program.

Penetration testing, bug bounty and disclosure programs. The value of a penetration test is decided
before it starts, by its scope.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch9-landscape-light.svg`)
- card: ch9
- reveal: main @checklist | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, a review checklist: each test has a fixed core and a
variable part, and testers receive specifications, accounts and threat models. In short, run human
testing as a continuous program. The key ideas: a disclosure policy tells researchers how to report
safely, a bounty pays them, and an unfixed finding has no value. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4, Section 9.4); the answer in Appendix I
- screen: *Who should rate the severity of findings? @severity | Answer: tester, team and product
  security agree @agree | More questions in the chapter review @more

A question from the chapter review: who should rate the severity of findings from human testers?
Think about it. The tester's rating lacks business context, and the owning team may downgrade. For
critical services, the tester, the team and product security agree the rating. The chapter review
has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: the annual test before the sale season @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example moves the annual core test to April, leaving months to fix
findings, and adds tests driven by change. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
