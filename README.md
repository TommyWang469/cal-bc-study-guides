# Calculus BC Study Guides

Practice guides, class source materials, and the workflows used to prepare them.

## Study guides

Each folder keeps the guide's TeX source, available PDF, and required figures together.

| Guide | Files |
|---|---|
| Test practice for sections 9.1–9.5, Techniques of Integration | [PDF](guides/test-9.1-9.5/study-guide-test-9.1-9.5.pdf) · [TeX](guides/test-9.1-9.5/study-guide-test-9.1-9.5.tex) |
| Precalculus practice test: Ch. 1–3 + basic trig (50 MCQ), Test 1 | [PDF](guides/precalc-test-ch1-3/practice-test-precalc-ch1-3.pdf) · [TeX](guides/precalc-test-ch1-3/practice-test-precalc-ch1-3.tex) |
| Precalculus practice test: Ch. 1–3 + basic trig (50 MCQ), Test 2 | [PDF](guides/precalc-test-ch1-3-v2/practice-test-precalc-ch1-3-v2.pdf) · [TeX](guides/precalc-test-ch1-3-v2/practice-test-precalc-ch1-3-v2.tex) |
| Test: Sections 7.3–7.6 | [PDF](guides/test-7.3-7.6/study-guide-test-7.3-7.6.pdf) · [TeX](guides/test-7.3-7.6/study-guide-test-7.3-7.6.tex) · [Overleaf ZIP](guides/test-7.3-7.6/study-guide-test-7.3-7.6-overleaf.zip) |
| Test: Sections 5.7–6.2a | [PDF](guides/test-5.7-6.2a/study-guide-test-5.7-6.2a.pdf) · [TeX](guides/test-5.7-6.2a/study-guide-test-5.7-6.2a.tex) · [Overleaf ZIP](guides/test-5.7-6.2a/study-guide-test-5.7-6.2a-overleaf.zip) |
| Weekly: Sections 5.7–6.2 | [PDF](guides/5.7-6.2/study-guide-5.7-6.2.pdf) · [TeX](guides/5.7-6.2/study-guide-5.7-6.2.tex) · [Overleaf ZIP](guides/5.7-6.2/study-guide-5.7-6.2-overleaf.zip) |
| Midterm 1: Sections 2.1–4.4 | [PDF](guides/midterm-1/midterm1-study-guide-2.1-4.4.pdf) · [TeX](guides/midterm-1/midterm1-study-guide-2.1-4.4.tex) |
| Related rates | [PDF](guides/related-rates/related-rates-study-guide.pdf) · [TeX](guides/related-rates/related-rates-study-guide.tex) · [Overleaf ZIP](guides/related-rates/related-rates-overleaf.zip) |
| Sections 4.3–4.6 | [PDF](guides/4.3-4.6/study-guide-4.3-4.6.pdf) · [TeX](guides/4.3-4.6/study-guide-4.3-4.6.tex) |
| Sections 3.4–3.9 | [TeX and available figure](guides/3.4-3.9/) |
| Sections 2.1–2.5 | [TeX and legacy separate answer key](guides/2.1-2.5/) |

**Existing missing figure:** `guides/3.4-3.9/fig-3.4-3.9-q17.png` was already missing before this reorganization. That guide cannot compile until the figure is restored from the old Overleaf project. The other figures remain beside their TeX files.

## Source materials

| Folder | Contents |
|---|---|
| [Section quizzes](sources/section-quizzes/) | [Combined 42-page PDF for 2.1–4.4](sources/section-quizzes/section-quizzes-2.1-4.4.pdf) and [PNG screenshots](sources/section-quizzes/screenshots/) including two questions each for 9.1, 9.2, 9.4, and 9.5 |
| [Textbook](sources/textbook/) | Homework PDFs by section; [9-page screenshot supplement](sources/textbook/textbook-screenshot-supplement.pdf) for sections 2.2, 3.5, 4.1, and 4.2; renamed originals in `screenshots/` |
| [Chapter 9 textbook photos](sources/textbook/photos/) | Eight PNGs covering exercises in sections 9.1–9.5. Each filename lists the section, printed page, and exercise range. |
| [AP packets](sources/ap-packets/) | Original AP packet PDFs, retaining their source filenames |
| [Course calendar](sources/course-calendar/) | Calendar workbook and a September–October screenshot from the 2026–2027 sheet |

Always [organize incoming screenshots and photos](docs/WORKFLOW.md#organize-incoming-screenshots-and-photos) as full-resolution PNGs in the matching source folder. Quiz filenames use the section and the question number displayed in Schoology, for example `section-2.1-quiz-question-02.png`. Textbook screenshots use a sequence number. Textbook photos use the printed page and exercise range.

The combined PDFs preserve the screenshots for their listed sections at full resolution, one image per page. [File move history](docs/file-moves.csv) records original filenames, new locations, and original SHA-256 checksums.

## Workflows and building

- [Weekly study-guide workflow](docs/WORKFLOW.md)
- [Midterm 1 workflow](docs/midtermworkflow.md)

Compile from the guide's own folder so relative figure paths resolve:

```sh
cd guides/4.3-4.6
tectonic study-guide-4.3-4.6.tex
```

For Overleaf, upload the TeX and figures from the same guide folder, or use the related-rates ZIP. New guides should follow the current workflow's questions → answer key → source list layout; older guides retain their original content.

Source exercises and figures are reproduced for classroom practice; rights remain with their respective publishers.
