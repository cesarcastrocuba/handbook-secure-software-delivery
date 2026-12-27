---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch21-product-security-incident-response-and-disclosure.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 21, Product Security Incident Response and Disclosure

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: A response team, even a small one.

Product security incident response and disclosure. A product response team focuses on the
organization's products and their users, not its own infrastructure.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch21-landscape-light.svg`)
- card: ch21
- reveal: main @takeaway | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the key takeaway in five parts, from setting up the
team to coordinated disclosure, advisories and regulatory reporting. In short, establish a response
team with defined services, even a small virtual one. The key ideas: coordinated disclosure lets
reporter and vendor work together so a fix exists before details are published. Six sections cover
it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 1, Section 21.1); the answer in Appendix I
- screen: *How should a product response team be staffed? @staffed | Answer: dedicated for many
  products; a virtual team with a small core for few @dedicated | More questions in the chapter
  review @more

A question from the chapter review: how should a product response team be staffed? Think about it. A
dedicated team suits many products and many reports, at a cost. A virtual team with a small core
suits few products, but depends on product teams being available. The chapter review has more
questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: disclosing a flaw in the mobile app @example | Practice: flashcards, quiz,
  mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example confirms a mobile app flaw within a day, finds no
exploitation, and discloses in coordination with the reporter. Then practice the chapter with its
flashcards, quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
