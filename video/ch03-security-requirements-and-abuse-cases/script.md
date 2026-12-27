---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: chapter
  source: manuscript/chapters/ch03-security-requirements-and-abuse-cases.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: chapter 3, Security Requirements and Abuse Cases

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Requirements the pipeline can prove.

Security requirements and abuse cases. Requirements that live outside the backlog are not planned,
estimated or tested.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.13.0,
  `handbook-render/cards/web/ch3-landscape-light.svg`)
- card: ch3
- reveal: main @parts | panel-info @short | panel-takeaways @ideas panel-when

Here is the chapter at a glance. At its center, the parts of the chapter: sources of requirements,
the backlog and definition of done, abuse cases, acceptance criteria, and product obligations. In
short, select requirements by risk tier and make every one testable. The key ideas: abuse cases
describe what attackers and careless users will try, beside the stories for legitimate users.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 2, Section 3.2); the answer in Appendix I
- screen: *Story, definition of done, or acceptance criterion? @story | Answer: a story to build it;
  done for every change; a criterion for one feature @build | More questions in the chapter review
  @more

A question from the chapter review: should a requirement enter as a story, a definition of done
item, or an acceptance criterion? Think about it. A story when someone must build it. A definition
of done item when it applies to every change. An acceptance criterion when it constrains one
feature. The chapter review has more questions, answered in Appendix I.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's practice box and the Study this book
  section
- source: the worked example, the Practice this chapter box and Study this book
- screen: Worked example: security requirements for saved carts @example | Practice: flashcards,
  quiz, mind map, guided tour @practice | *Study this book @study

To see it applied, the worked example derives eighteen requirements for shared saved carts, thirteen
already met by the template, plus an abuse case session. Then practice the chapter with its
flashcards, quiz, mind map and guided tour, then Study this book.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Secure Software Delivery Handbook.
