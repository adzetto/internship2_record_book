# internship2_record_book

> The second internship record book, written in LaTeX with the supporting documents kept alongside.

<!-- badges -->
![TeX](https://img.shields.io/badge/TeX-008080?style=for-the-badge&logo=latex&logoColor=white)

![last commit](https://img.shields.io/github/last-commit/adzetto/internship2_record_book?style=flat-square&color=informational) ![repo size](https://img.shields.io/github/repo-size/adzetto/internship2_record_book?style=flat-square&color=informational) ![top language](https://img.shields.io/github/languages/top/adzetto/internship2_record_book?style=flat-square) ![language count](https://img.shields.io/github/languages/count/adzetto/internship2_record_book?style=flat-square)

---

## What this is

The record book for the second internship, written in LaTeX. `main.tex` is the
document; the directories beside it hold the sections it includes.

## Structure

| Directory | Contents |
|---|---|
| `about_company` | Company description and organisation |
| `daily_notes` | The day-by-day log |
| `references_for_mentioned_stuffs` | Sources and supporting material for anything cited |
| `requirements_for_notebook` | The course requirements the book has to satisfy |

Keeping the requirements inside the repository is deliberate: the specification
and the document that has to satisfy it stay in the same place, so a missed
requirement is visible while writing rather than at submission.

## Building

```bash
pdflatex main.tex
pdflatex main.tex   # second pass resolves references
```

## Related

- [`internshipDiaryVerificationRobot`](https://github.com/adzetto/internshipDiaryVerificationRobot) — the first internship, with an automated build
- [`CE400_NOTEBOOK_DEFTER`](https://github.com/adzetto/CE400_NOTEBOOK_DEFTER) — the course record book

## Repository layout

```text
internship2_record_book/
├── about_company/
├── daily_notes/
├── references_for_mentioned_stuffs/
├── requirements_for_notebook/
├── main.tex
```

---

**12** tracked files · **12.8 MB** · **1** languages · last pushed **2025-08-29**
