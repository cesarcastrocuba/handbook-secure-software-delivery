---
book: secure-software-delivery-handbook
book_commit: acfe12dab7003973b3697cfa39852432e5416db1
subject:
  kind: overview
language: en
target_seconds: 120
voice: owner-clone
status: approved
---

# Secure Software Delivery Handbook: overview

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned.

## 1. Title

- layout: title
- visual: "Secure Software Delivery Handbook" and the catalog summary, in the book's theme
- source: Introduction, Purpose (second paragraph)

Most delivery organizations do not lack security tools. They lack a delivery system in which those
tools fit: fast checks, findings that reach the people who can fix them, and pipelines an attacker
cannot turn into a distribution channel.

## 2. Purpose

- layout: statement
- visual: four stages appear one by one: shape, verify, build, keep secure
- source: Introduction, Purpose
- screen: Shape the change @requirements | Verify it @code | Build and ship it @pipelines | Keep it
  secure @vulnerability

The Secure Software Delivery Handbook follows a change from the requirements and threat models that
shape it, through the code, reviews and tests that verify it, the supply chain and pipelines that
build it, to the vulnerability management and assurance that keep it secure.

## 3. Three books, three questions

- layout: diagram
- visual: three columns, security architecture, secure software delivery, detection and response,
  each with its question and time horizon; this book's column is highlighted
- source: Introduction, Secure Delivery and the Two Trilogies
- shape: columns
- screen: Security architecture: which controls, where, and why @controls | *Secure software
  delivery: build and ship them @build | Detection and response: detect, contain, recover @detects

It is the second book of a security trilogy. The first decides which controls are needed and where.
This one shows how software is built and shipped so that it implements them, commit by commit. The
third detects, contains and recovers when they fail.

## 4. What it covers

- layout: list
- visual: the five parts of the book, each lighting up as it is named
- source: Introduction, Structure of the Handbook (Parts of the handbook table)
- screen: Foundations and program @foundations | Secure code @code | The supply chain @supply |
  Infrastructure and release @infrastructure | Vulnerabilities and compliance @vulnerabilities

Five parts. Foundations and program, from risks to requirements and threat models. Writing,
reviewing and testing code, including with artificial intelligence assistants. The software supply
chain: dependencies, builds and pipelines. Infrastructure, containers and release. Then
vulnerabilities, disclosure, compliance, and measuring the program.

## 5. Every chapter, the same anatomy

- layout: diagram
- visual: a decision table becomes a worked example, a review checklist and review questions
- source: Introduction, Structure of the Handbook (chapter anatomy)
- shape: flow
- screen: Decision and tradeoffs @decision | Worked example @worked | Review checklist @checklist |
  Review questions @questions
- caption: Each review question names the section that answers it.

Every chapter has the same anatomy: a decision table with its tradeoffs, a worked example with its
costs and a failure scenario, a review checklist, and review questions, each answered in an
appendix.

## 6. One running example

- layout: diagram
- visual: the checkout's delivery system: five teams and a platform team, forty repositories, sixty
  services, a hundred and twenty deployments a week
- source: Introduction, Reference Scenario
- shape: boxes
- screen: Five delivery teams @five | A platform team @platform | About 40 repositories @repositories
  | 120 deployments a week @deployments
- caption: Plus connected products under the Cyber Resilience Act.

Examples share one retailer's checkout: five delivery teams and a platform team, about forty
repositories, and a hundred and twenty production deployments a week. The retailer also makes
connected products, with firmware and apps, under new product regulation.

## 7. Who it is for

- layout: list
- visual: reader profiles appear as tags
- source: Introduction, Audience and Prerequisites
- screen: Product security engineers @product | Security champions @champions | Software and
  platform engineers @software | Managers, risk and audit @managers

It is written for product security engineers, application security leads and security champions.
Software and platform engineers use it to secure their own changes and pipelines, and managers,
risk and audit professionals to sponsor and assess the program.

## 8. Close

- layout: closing
- visual: the handbook's web address and its two sibling books
- source: `book.yaml` (licence, repository); Introduction (the two trilogies)
- screen: Security Architecture Handbook @Architecture | Detection and Incident Response Handbook
  @Detection

The handbook is free to read online, with two siblings: the Security Architecture and the
Detection and Incident Response Handbooks. This voice was generated with artificial intelligence
from my own.
