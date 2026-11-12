# 🌱 Plant Seed

**An exam-practice web app for Thai students in Grades 7–9 (math and science) that finds out *why* a student got an answer wrong, not just the score.**

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude%20API-D97757?logo=anthropic&logoColor=white)
![Status](https://img.shields.io/badge/status-built%20%26%20tested%2C%20not%20yet%20piloted-orange)

**Solo developer** · Aug 2026 – present · by [Hidayat Buha](https://github.com/Balakkak)

> The source code is in a private repository. This page explains the project: the problem, how it works, and what is done.

<p>
  <img src="screenshots/results.png" width="54%" alt="Result page: each answer with its time, result and diagnosis">
  <img src="screenshots/diagnosis-types.png" width="44%" alt="The four kinds of wrong answer the app tells apart">
</p>

*Left: the result page of a demo exam. Each answer shows its time, whether it was right, and what the app thinks went wrong. Right: the app does not only check right or wrong, it checks* how *the answer was wrong.*

---

## Contents

1. [The problem](#1-the-problem)
2. [What the app does](#2-what-the-app-does)
3. [How the diagnosis works](#3-how-the-diagnosis-works)
4. [Tracking progress with Bayesian Knowledge Tracing](#4-tracking-progress-with-bayesian-knowledge-tracing)
5. [The question bank](#5-the-question-bank)
6. [Other features](#6-other-features)
7. [How it uses the Claude API](#7-how-it-uses-the-claude-api)
8. [Architecture](#8-architecture)
9. [Testing](#9-testing)
10. [Status and next steps](#10-status-and-next-steps)
11. [What I learned](#11-what-i-learned)

---

## 1. The problem

Two students who both score 6/10 can need very different help:

| Student | What is really going on | What helps |
|---|---|---|
| A | Uses a wrong method every time (a **misconception**) | Fix the idea first. More practice only makes the wrong method stronger. |
| B | Never learned this topic (a **knowledge gap**) | Go back and learn the basic topic. |
| C | Knows it, but is **slow** | Timed practice. No need to learn it again. |

A score alone cannot tell these students apart. Plant Seed looks at **how** each student answers to find out which case it is.

## 2. What the app does

Every question, result and review slide is linked to an official **indicator code** from the Thai national curriculum (Basic Education Core Curriculum B.E. 2551, revised B.E. 2560), for example `ค 1.1 ม.2/1`. Results are not "Chapter 3: 4 wrong".

**The student loop**

```
Sign up → pick a character → take an exam (5–20 questions) → see the diagnosis for each indicator
   ↑                                                                   │
   │                                                                   ▼
   └──── practice only the weak indicators ←──── review slides on the weak points
```

| | A normal question bank | Plant Seed |
|---|---|---|
| Result | "Chapter 3: 4 wrong" | "`ค 1.1 ม.2/1` not passed yet, because of a misconception about negative signs" |
| Wrong options | Random distractors | Every wrong option is linked to a specific misconception |
| Diagnosis | Right / wrong | Behavior: time, answer changes, coming back to change an answer |
| Progress | Latest score | Chance that the student really knows each indicator, and how fast it is rising |

## 3. How the diagnosis works

The app compares the time spent on each question with **the student's own median time**, not with other students.

| Signal | Diagnosis | What to do |
|---|---|---|
| Wrong, not slow, no hesitation | **Misconception** | Fix the idea first |
| Wrong and slow (more than 2× the median) | **Knowledge gap** | Go back to the basic indicator |
| Right but slow (more than 2× the median) | **Not fluent yet** | Timed practice |
| Changed the answer 2+ times, or came back to change it | **Unsure between options** | Practice telling similar ideas apart |
| Right, not slow, no hesitation | **Mastered** | Move on |

**The app can say "not sure yet".**

- A very fast wrong answer (under 0.4× the median, picked within 2.5 seconds) looks more like a guess. It is marked as low confidence, and it is not used to build review slides.
- If fewer than 3 answers have a time, the median means little, so the app does not judge speed at all.

**The diagnosis is plain code, not AI.** It gives the same result every time, it can be explained to the student, and it costs nothing to run. AI only writes the explanation text. If AI is down or out of quota, the student still gets the full diagnosis.

## 4. Tracking progress with Bayesian Knowledge Tracing

For each indicator, the app keeps the probability that the student **really knows it**, and updates it after every exam.

**Growth is the slope, not the level.** A student who goes from 20% to 80% in 3 tries is learning faster than one who stays at 75%, even though a report card ranks the second student higher. Because students practice many times, the app can measure that slope.

Standard Bayesian Knowledge Tracing only sees right or wrong. Plant Seed adjusts it with the behavior it already records:

| Behavior | Adjustment | Reason |
|---|---|---|
| Right, fast, no hesitation | Guess chance 0.25 → 0.15 | Probably not luck |
| Wrong on a known distractor | Slip chance 0.10 → 0.05 | Not a slip, a real misconception |
| Changed the answer back and forth | Widen both | Weak evidence either way |
| Looks like random clicking | Widen the most | Barely moves the estimate |

Progress is shown as **levels, not percentages** ("not enough data yet", "not secure yet", "getting there", "secure"). Showing "63%" would claim more accuracy than a 6-question exam can support.

## 5. The question bank

- **852 questions across 71 curriculum indicators** (12 per indicator), for every grade and term from Grade 7 to Grade 9.
  - Math: all **33 of 33** official indicators.
  - Science: **38 of 147** official indicators so far.
- **All 2,556 wrong options are each linked to a specific misconception.** This is why two students who pick different wrong answers get different diagnoses.
- Built with AI assistance. Every run of the test suite checks every question: 4 choices, exactly one correct, every wrong option names a misconception, and no repeated IDs. The content has not been reviewed by teachers yet.
- Questions are **written and checked ahead of time**, not generated live. A live question is first seen by a student, so a mistake reaches the student before anyone can check it. A fixed bank also costs nothing per use and makes it easy to count coverage.
- The app remembers which questions a student has seen and serves new ones first.

Example question (from the real bank, in Thai):

```json
{
  "id": "rat-01", "bloomLevel": "apply", "difficulty": "easy",
  "stem": "(−8) + 5 มีค่าเท่ากับข้อใด",
  "choices": [
    { "label": "ก", "text": "−3",  "isCorrect": true,  "misconception": null },
    { "label": "ข", "text": "−13", "isCorrect": false,
      "misconception": "บวกขนาดของทั้งสองจำนวนแล้วติดลบ ทั้งที่เครื่องหมายต่างกันต้องหาผลต่าง" }
  ]
}
```

The misconception for "−13" says: *the student added the two sizes and made the result negative, but when the signs are different you must find the difference.*

## 6. Other features

- **Two ways to sign up:** email with a one-time code, or username with a recovery code for students who have no email.
- **PDPA (Thai data protection law):** versioned consent records, and students can delete all their own data.
- **A character that grows:** students pick a fruit plant (6 kinds) and change its color, name, hat and glasses. It grows with the number of indicators marked "secure".
- **Unfinished exams are saved.** Answers and times are saved as the student goes. A page refresh is not counted as "coming back to change an answer", so a dropped connection is not mistaken for confusion.
- **Focused practice:** one button builds an exam from the student's weakest indicators (up to 4).
- **Limits:** an AI quota per account and a rate limit on login.

## 7. How it uses the Claude API

| Task | When |
|---|---|
| Write the explanation of the diagnosis | When an exam is submitted |
| Build review slides for the weak points | When the student opens the review page |
| Write an aptitude profile from many results | When the student asks for it on the profile page |
| Generate a new exam live (optional) | Only if an API key is set. The question bank is used by default. |

Every task has a fallback (rules or sample content), so the app still works without an API key.

**Prompt caching:** all curriculum indicators go into one system prompt that is cached, and all four tasks share that same prefix. Nothing that changes on every request (time, session ID) is allowed before the cache breakpoint.

## 8. Architecture

| Part | Choice |
|---|---|
| Web app | Next.js (App Router) + TypeScript |
| Database | MongoDB: accounts, exam history, and (optionally) the question bank |
| Short-lived data | Redis for one-time codes (optional elsewhere) |
| AI | Claude API with structured outputs |
| Hosting | Vercel |

```
Browser ──► middleware (security headers, origin check, login check)
              │
              ├─► session check: an exam can only be opened by its owner
              ├─► storage: sessions · seen questions · quota · one-time codes
              ├─► analysis: diagnosis + knowledge tracing   (plain code, no I/O)
              └─► Claude: explanation text                   (always has a fallback)
```

When an exam is submitted: clean the input from the browser → analyze each answer → group by indicator → diagnose → (Claude writes the explanation) → save. **The diagnosis is always calculated before AI is called.**

## 9. Testing

- **308 automated tests** (`node --test`) cover the diagnosis engine, knowledge tracing, choosing practice topics, cleaning browser input, resuming unfinished exams, passwords and one-time codes, quotas, character rules, and every question in the bank.
- **Smoke test:** real HTTP calls through the whole flow. Sign up → create an exam → save halfway → reload → submit and see results → check that another user cannot open the exam → change password and check that other devices are logged out.
- **CI on every push:** type check → tests → build, then the smoke test against a real MongoDB 7.

## 10. Status and next steps

**Works now:** the full student loop (exam → diagnosis → review → focused practice → progress profile), the 852-question bank, both sign-up options, PDPA consent and data deletion, the growing character, saved unfinished exams, quotas and rate limits.

**Not used by real students yet.** Before launch:

1. Teachers review the term and topic labels, the prerequisite links between indicators, and the question content.
2. A real domain and an email provider in production.
3. A payment system and plans.
4. More science questions (38 of 147 indicators so far), and more questions per indicator.

## 11. What I learned

- **Pattern over score.** Two students with 4/10 can need very different help, so the report shows why each answer went wrong.
- **Admit uncertainty.** A very fast wrong answer still gets a diagnosis, but with a note that it may be a guess.
- **Test the logic.** If a diagnosis rule is wrong, the advice is wrong, so every rule is covered by automated tests.
