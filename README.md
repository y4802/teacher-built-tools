# Three Tools I Built for Teaching

I am a high school teacher in South Korea. I built three Windows apps to support everyday school work: 출결마스타 helps homeroom teachers manage student attendance; PDF마스타 helps teachers prepare teaching and assessment materials; and 복무마스타 helps teachers handle staff requests. Each began with a task I kept repeating, from retyping the purpose of a request to rebuilding a table just to change one question.

**[Watch the two-minute walkthrough](videos/portfolio-120s.mp4)** · [English captions](captions/portfolio-120s.en.srt) · [Engineering notes](docs/engineering.md)

**What I want to build with Grok** · With access to Grok's strongest models, I hope to build more educational apps that help students and teachers. I want to turn assessment results into practice materials for students and lesson plans for teachers. [See one worked example and my development plan](docs/with-grok.md).

## Three working apps

The apps run in Korean on **synthetic data**. The silent videos include English captions. The three apps run without Grok.

**About the simulations** · NEIS is the school administration system used in these workflows. I built two offline forms for this portfolio. A demo adapter takes values prepared by each app, fills the fields and reads them back. No live NEIS session is involved.

| Start | Windows app | Task | Demo | Captions |
| --- | --- | --- | --- | --- |
| 0:08 | 출결마스타 | Check a field trip and fill a mock attendance form | [40 s](videos/attendance-40s.mp4) | [SRT](captions/attendance-40s.en.srt) |
| 0:48 | PDF마스타 | Compare a PDF with the converted and edited pages | [35 s](videos/worksheets-35s.mp4) | [SRT](captions/worksheets-35s.en.srt) |
| 1:23 | 복무마스타 | Fill a mock staff request from a saved template | [30 s](videos/staff-30s.mp4) | [SRT](captions/staff-30s.en.srt) |

## Attendance · 출결마스타

A student in Grade 1, Class 1 has two entries in January. Which one was the literature field trip? I select January 4, check the reason and find the same day in the monthly grid. In the demo, I can see all 12 students and eight records together.

I built the interface in **Python and Tkinter**. Separate rules handle school days and class periods. The monthly calculation flags duplicate entries and counts each affected period once.

At 0:41 in the walkthrough, the selected record fills five fields in the offline form. All five values matched when read back.

![Offline attendance form showing Grade 1, Class 1 and the January 4 literature field trip. All five fields matched the prepared record.](screenshots/attendance-simulation.png)

[Watch the attendance demo](videos/attendance-40s.mp4) · [Follow an entry from the form to the grid](docs/engineering.md#attendance)

## Worksheet conversion · PDF마스타

When I reuse a reading exercise, I want to edit a question inside a table without rebuilding the page. In the demo, I convert two PDFs in one batch. Both produce HWPX documents for editing in Hancom Hangul, a Korean word processor.

The **Python conversion pipeline** analyzes page layout, reconstructs text and tables, and writes HWPX. Per-file notes help me spot issues with graphics or page numbering before I teach the lesson.

I opened both converted documents in Hancom Hangul. Each fit on one page. The example below shows a real difference in the footer. I also changed one question in a copy and [compared the two renderings](screenshots/worksheets-edit.png).

![Original PDF beside the converted HWPX page rendered by Hancom Hangul. The passage and questions are visible, and the footer has moved.](screenshots/worksheets-comparison.png)

[Watch the conversion demo](videos/worksheets-35s.mp4) · [Compare both worksheets at full size](docs/engineering.md#worksheets)

## Staff requests · 복무마스타

Professional development requests often repeat the same details. I open a saved template for reading lessons and check the hours, location and purpose. After reviewing the approval route, I choose January 11. The offline form fills the date, start and end times, location and purpose. All five values matched the draft. Nothing was submitted.

I used **Python, JavaScript and WebView2** to pair a compact launcher with a detailed form. The app stores reusable templates separately from previous requests.

![Offline staff request form filled with January 11, the eight-hour schedule, a fictional location and a reading-materials project.](screenshots/staff-simulation.png)

[Watch the staff request demo](videos/staff-30s.mp4) · [See the approval review](docs/engineering.md#staff-requests)

## What I would build with Grok

- **Assessment feedback.** I would build an app that analyzes scores by question and skill. Students would get a progress summary and practice questions. Teachers would get a class overview, an item analysis and short lessons for skills worth revisiting.
- **Learning and teaching tools.** I would use Grok to help develop a reading coach and a writing revision tool for students, plus a discussion planner and a rubric editor for teachers.
- **Worksheet testing.** I would ask Grok to propose variations on synthetic Korean worksheets and check whether PDF마스타 preserves the text and position of each table cell.

I would start with invented examples, keep score calculations local and have a teacher review the materials before students see them. [Read the proposed workflow, example outputs and tests](docs/with-grok.md).

---

This portfolio includes documentation and recorded demos. Application source code, installers, licensing materials and school records remain private.
