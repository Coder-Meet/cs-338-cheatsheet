# CS 330 — Open-Book Exam Prep Pack

Two printable study documents built from the 10 graded chapter quizzes, the merged
slide deck, and the merged mini-textbooks.

## Files

| File | What it is |
|---|---|
| `CS330_Quiz_Bank.docx` / `.tex` | All **90 quiz questions** with full option lists, correct answer bolded and check-marked. 2-column, ~2 double-sided letter sheets. |
| `CS330_Key_Concepts.docx` / `.tex` | Chapter-by-chapter high-yield concepts for MCQs, including every point the quizzes touched (correct *and* distractor options) plus gaps filled from the slides and mini-textbooks. Diagrams included. |
| `figs/` | Diagrams extracted from the comprehensive notes, auto-cropped, referenced by both Key Concepts files. |

## Reading key used in the documents

- **T** — true statement to accept
- **F** — false statement to reject
- **TRAP** — the wrong option the exam wants you to reject
- **→ derived** — see below

## Provenance of the answer key

Answers were recovered directly from the D2L quiz-result PDFs by decoding the
radio-button and check-mark vector graphics, so 85 of the 90 answers are the
official key.

For the 5 questions answered incorrectly, D2L shows only the selected option and
never reveals the key. Those answers are deduced by elimination plus the slide /
mini-textbook source, and are flagged inline as **derived**:

- Ch2 Q4 (intranet / outsiders)
- Ch6 Q1 (motivations for changing business processes)
- Ch6 Q2 (radical change justified by new goals)
- Ch9 Q9 (GDPR opt-in and spam laws)
- Ch10 Q7 (analyzing work-related email)

Graded total across the 10 quizzes: **85 / 90**.

## Printing

The `.docx` files are already set to letter, 2 columns, 0.25" margins, 9 pt —
open in Word and print double-sided, black and white.

The `.tex` files need `extsizes` (for the `extarticle` class) and compile with
pdfLaTeX; they produce a tighter 8 pt layout.

## Coverage notes

Content the instructor excluded is skipped: RAID and SSD-vs-HDD internals (Ch 2),
the key IT-governance model acronyms in the Ch 3 Managing Risks section, and the
fine details of Grover's algorithm, the bitcoin Proof-of-Work puzzle, and the
Genesis Block (Ch 10).
