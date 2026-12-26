<div align="center">

<img src="images/icon.png" alt="Knott icon" width="96" height="96" />

# Knott

**A student planner that answers "what do I do right now" the moment it opens.**

[Open Knott](https://www.getknott.dev) ·
[See it](#see-it) ·
[What it does](#what-it-does) ·
[The design](#the-design) ·
[How it is built](#how-it-is-built) ·
[Download](#download)

<img src="images/welcome.png" alt="The Knott welcome page" width="100%" />

</div>

This is the public home of Knott: what it is, how it looks and why it works the
way it does. The app itself is at **[getknott.dev](https://www.getknott.dev)**
and it is free. Its source code is kept private.

## Why it exists

A planner that is correct but feels like a chore fails quietly: one day you
stop opening it. Knott is built against that. Capturing a thought, ticking
something off and seeing what is next never gain a required step, and the
deeper tools stay one tap away for whoever wants them.

It replaces the usual stack of a notes app, a to-do list, a calendar and a
timetable with one place that already knows your courses, your classes and your
deadlines.

## See it

Every picture uses a made-up student and sample courses.

### 1. Paste a course outline and check what it found

Knott reads the dates out of your syllabus and shows each one beside the
original text. Nothing is added until you say so, and an item with no date stays
undated. Knott never guesses one.

<img src="images/check-the-dates.png" alt="A syllabus on the left, and the assignments and exam Knott found in it on the right, ready to check" width="100%" />

### 2. Turn an exam into a few short sessions

Add the topics, and Knott spaces the studying over the days before the exam.
Drop a session or rewrite it before anything reaches your week.

<img src="images/study-plan.png" alt="A midterm six days away, its topics, and three study sessions leading up to it" width="100%" />

### 3. See a week that fits around your classes

Work is placed in the free time between lectures and labs, and it moves when
your week does.

<img src="images/week.png" alt="A week with lectures, labs and planned work side by side" width="100%" />

## What it does

| | |
| --- | --- |
| **Today** | A board of widgets you arrange yourself: what is due next, the class under way, a focus timer, goals, marks so far and more. |
| **Capture** | Type "lab report fri 5pm" and it becomes dated work, with a preview of what was read before it is saved. |
| **Schedule** | Overdue work, each day of the week, later, and undated work in one list, plus week and month views you can drag things around in. |
| **Calendars** | Bring in Google Calendar, Outlook or your school's calendar, and send your deadlines out to the calendar already on your phone. |
| **Courses** | A page for each course with what is coming up, office hours, contacts, links and notes. |
| **Grades** | "What do I need on the final?" answered with the arithmetic shown. |
| **Abood** | A companion you can ask or text. Abood answers from your own planner, says so when something isn't there, and can undo any change you asked for. |
| **Reminders** | A daily digest at the time you choose, and nudges only for work that is still open. |
| **Offline** | Keep working with no connection. Changes wait on your device and sync when you are back. |
| **Yours** | Five themes and seventeen colour schemes, each in light and dark, and parts you don't use can be switched off. |

## The design

Seven rules decide what goes in and how it behaves.

1. **Today comes first.** Opening the app answers the question without any
   navigation.
2. **Ask for as little as possible.** If a field can be optional, it is.
3. **Never lose or write anything silently.** A failed sync is visible and
   recoverable, and dates read from a syllabus are confirmed before they are
   saved.
4. **No guilt.** There are no streaks. A missed day is shown plainly and can be
   filled in later.
5. **Colour has a job.** Urgency, courses and the brand never blur into one
   another, and colour is never the only signal.
6. **Every change is felt.** Each tap that changes something moves, and with
   Reduce Motion on, that movement becomes a gentle fade.
7. **Readable by everyone.** Every theme is held to the WCAG 2.1 AA contrast
   standard, in light and in dark.

## How it is built

Knott is one web app that installs on a phone, tablet or computer, with small
desktop apps for Mac and Windows around it. It is written in TypeScript with
React, runs on Supabase and Vercel, and is tested automatically, accessibility
included, before a change goes out.

Your planner belongs to your account alone. What is stored, and which services
handle it, is set out in plain words on the
[privacy page](https://www.getknott.dev/privacy.html).

## Download

| | |
| --- | --- |
| **Phone, tablet or any browser** | Open [getknott.dev](https://www.getknott.dev) and add it to your home screen. |
| **Mac** (Apple silicon and Intel) | [Knott-mac.dmg](https://github.com/ZayaanV1/Knott/releases/download/desktop/Knott-mac.dmg) |
| **Windows** | [Knott-windows.msi](https://github.com/ZayaanV1/Knott/releases/download/desktop/Knott-windows.msi) |

The desktop apps are not signed yet, so your computer will ask you to confirm
before it opens one for the first time.

## Questions and ideas

Found something broken, or missing something you need?
[Open an issue](https://github.com/ZayaanV1/Knott/issues). Issues are public, so
leave out anything private from your planner.

## Rights

© 2026 Zayaan Vastani. All rights reserved. You are welcome to look around,
link here and use the app. Copying Knott's design, text or pictures, or using
them to build another product or train an AI model, needs written permission.
See [LICENSE](LICENSE) and [NOTICES.md](NOTICES.md).
