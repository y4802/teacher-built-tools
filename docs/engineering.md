# Engineering notes

[Portfolio](../README.md) · [Full walkthrough](../videos/portfolio-120s.mp4) · [Plans for Grok](with-grok.md)

The examples below follow the three recorded Windows workflows. The counts describe these particular synthetic examples. The screenshots are frames from the recordings, with English labels and highlights added during editing.

## Attendance

**How do I check a monthly mark against the original entry?**

The student list filters the event history. Selecting an event loads its date and reason into the form. In the demo, the first student has entries on January 4 and January 12. The January 4 entry is for a literature field trip.

![Close-up of the selected attendance record with the date and the fictional literature field trip reason.](../screenshots/attendance-entry.png)

Python and Tkinter handle the interface. The app loads local JSON records and validates their structure. The monthly calculation expands date ranges into school days, applies the selected month's boundaries and groups records by student, day, attendance type and period. When two entries cover the same student, date, attendance type and period, the calculation counts that period once and flags the entries for review.

All 12 student rows and all eight event rows fit in the same monthly view. The first student's January 4 mark corresponds to the entry shown above. The demo uses Grade 1, Class 1. On the app's input preparation screen, the demo adapter takes the January 4 record from the batch prepared by the attendance app. It transfers the class, student, date, attendance category and reason to a local test form. The form starts empty and all five values match on read-back.

![The attendance app showing the eight synthetic records available for input in Grade 1, Class 1.](../screenshots/attendance-queue.png)

[Mock form](../screenshots/attendance-simulation.png) · [Monthly view](../screenshots/attendance-month.png) · [40-second demo](../videos/attendance-40s.mp4) · [Captions](../captions/attendance-40s.en.srt)

## Worksheets

**How much structure survives the conversion?**

A page can look convincing even if the text inside a table is just an image. For a worksheet I plan to revise, I care whether the cells contain text I can work with.

![The PDF app processing the first document in a two-file batch while the second waits in the queue.](../screenshots/worksheets-batch.png)

A worker thread handles conversion and reports progress through a queue. The Tkinter event loop updates each file's status. The converter analyzes regions of the page, assembles text and table structures, and writes the HWPX document. Some graphics remain images. The notes call out layout details that need a second look.

Both conversions completed. I inspected the section XML in each generated HWPX package and counted the table elements and cells containing nonempty text.

| Synthetic input | HWPX created | Table elements | Cells containing text | Total cells |
| --- | --- | ---: | ---: | ---: |
| DEMO-01.pdf | Yes | 3 | 4 | 4 |
| DEMO-02.pdf | Yes | 3 | 4 | 4 |

**What the pages look like.** I rendered the original PDFs and opened the HWPX outputs in Hancom Hangul. Both converted worksheets fit on one page. Open any image below for a full-size view.

| Synthetic worksheet | Original PDF page | HWPX rendered by Hangul |
| --- | --- | --- |
| Reading a short story | [Original 01](../worksheets/reading-pdf.png) | [Converted 01](../worksheets/reading-hwpx.png) |
| Writing an argument | [Original 02](../worksheets/writing-pdf.png) | [Converted 02](../worksheets/writing-hwpx.png) |

**What changed.** In the reading worksheet, the footer moved to the center and the vertical accent beside the passage disappeared. The activity grid looks like one table, but the document represents it with multiple table elements and a paragraph. One of the three table elements in the count above holds the reading passage itself. This is why I want to [test the cell mapping separately](#proposed-grok-experiment).

**Edit check.** I replaced the text of one question in the XML of an HWPX copy and rendered it again in Hangul. At 160 dpi, the changed pixels were confined to the edited line. The first prompt asks the reader to find the narrator. The revised prompt asks for one sentence about the narrator's action. [Open the edited page](../worksheets/reading-edited.png).

![The same area of the HWPX page before and after replacing one question.](../screenshots/worksheets-edit.png)

[Conversion notes](../screenshots/worksheets-notes.png) · [35-second demo](../videos/worksheets-35s.mp4) · [Captions](../captions/worksheets-35s.en.srt)

## Staff requests

**Which details can I reuse, and what still needs my attention?**

The launcher opens a professional development form. A saved template fills the hours, location and purpose. The date remains open for the teacher to choose. I review the proposed approval route from applicant to department head to vice principal.

![The request form showing three fictional approval roles and an English label confirming that nothing was submitted.](../screenshots/staff-approval.png)

A JavaScript interface runs in WebView2 windows hosted by Python through pywebview. The launcher and the detailed form share a local state store. A lock protects updates, and the store writes a temporary file before replacing the previous JSON file.

The demo starts with three fictional history entries. I select January 11 for a single-day request. The app builds a draft from the selected day and template. The demo adapter passes only the date, start time, end time, location and purpose to the offline form. I checked all five values against the draft. After the review, the template, history and approval data still matched the sample set. The submission queue remained empty. No school account was used.

[Mock form](../screenshots/staff-simulation.png) · [Prefilled form](../screenshots/staff-template.png) · [30-second demo](../videos/staff-30s.mp4) · [Captions](../captions/staff-30s.en.srt)

## Proposed Grok experiment

Can a worksheet converter preserve the relationship between a Korean prompt and its answer cell when the table layout changes?

1. Write a small fictional worksheet and a reference table locally. Give each cell a row, column, span and expected text.
2. Ask Grok for variations that change one property at a time. Give it only invented text and the structure of the test table.
3. Build each PDF locally and retain the expected cell map before conversion. Review the generated cases for ambiguity.
4. Convert the PDFs with PDF마스타. Compare each output cell's position, span and text with the reference. Check overflow and visual alignment separately.

| Variation | What would count as a failure? |
| --- | --- |
| A header spans two columns | The first answer moves into the neighboring column. |
| A long Korean phrase wraps onto a second line | The converter splits the phrase into two cells. |
| A blank answer cell sits between two filled cells | The empty cell disappears and shifts the next answer left. |

I would report the fraction of expected cells with matching position, span and text, plus a separate count of unexpected cells. This experiment is part of my [proposed work with Grok](with-grok.md#testing-the-existing-worksheet-converter).

## Demo boundaries

Each app ran in a separate Windows AppContainer with synthetic files. The two NEIS simulations use local test forms and a demonstration adapter. They verify that the selected data reaches the mock fields. They do not test real authentication, production browser controls, saving, approval or submission. The timing is paced for readability.

I captured the selected app windows and test forms. The worksheet panels use rendered pages from the generated files. The final frames exclude the contact field, desktop and local file paths. The media has English captions and no audio track. The source materials and raw capture sessions are outside this repository.

[Back to the portfolio](../README.md)
