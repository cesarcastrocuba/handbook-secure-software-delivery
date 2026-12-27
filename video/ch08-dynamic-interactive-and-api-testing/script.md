---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch08-dynamic-interactive-and-api-testing.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 8, Dynamic, Interactive and API Testing

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Test running software, continuously.

Dynamic, interactive and interface testing. Moving dynamic testing from a release event into
pipelines changes how it is configured and where it runs.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch8-landscape-light.svg`)
- card: ch8
- reveal: main @parts | panel-info @short | panel-takeaways @ideas panel-when

Here is the chapter at a glance. At its center, the parts of the chapter: dynamic testing in
pipelines, interactive testing, interface testing, fuzzing, and testing who may do what. In short,
test running software continuously and specifically. The key ideas: interfaces are the main attack
surface, so testing needs an inventory from specifications, gateway and traffic.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 4, Section 8.4); the answer in Appendix I
- screen: *Fuzz from outside, in process, or both? @fuzzed | Answer: outside for memory safe
  services; in process for parsers; both for critical input @outside | More questions in the chapter
  review @more

A question from the chapter review: when should a component be fuzzed from outside, in process, or
both? Think about it. From outside for memory safe services, with low effort. In process, guided by
coverage, for parsers and memory unsafe code. The most critical services with complex input justify
both. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: testing the order interface for broken authorization @example | Practice:
  flashcards, quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example models five roles and ownership, and generates over a thousand
authorization tests after a bounty report. Then practice the chapter with its flashcards, quiz, mind
map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
