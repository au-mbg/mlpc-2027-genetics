# Quarto lesson-based multiple-choice practice

This independent demo has a single fixed set of ten genetics questions, one correct answer per question, general explanatory feedback, a score, retry, and two browser print modes. It does not use or modify mcqpy, the exam bank, JupyterLite or a Python kernel. No results are collected.

## Run locally

Unzip, open Terminal in this directory (the directory with `_quarto.yml`) and run:

```bash
quarto preview
```

If you prefer to use the Quarto installation in an existing Pixi environment, copy the quiz directory into that Quarto project and run its usual preview task.

Use `quarto render` to build the standalone website in `_site/`. Publish that output using your existing GitHub Pages workflow. The JavaScript is included in the generated HTML, and the CSS is a normal Quarto HTML asset.

## Try the quiz

Select one answer, then choose **Check answer** for immediate correct/incorrect feedback and an explanation. Select all answers and choose **Check all answers** to evaluate the entire set. Checked questions are locked until **Start again** resets the quiz.
At the bottom choose **Save questions + solutions as PDF** and choose **Save as PDF** in the browser print dialog. This prints the entire set with correct answers and explanations, even if not attempted. **Print questions only** omits the explanations and answer markers. PDFs are not personalized, and there is no server-side PDF generator. Browser print layout may vary.

## Author new lesson quizzes

Duplicate `quizzes/TE11.qmd`, rename it, change its title, and replace the questions. Keep the existing HTML metadata and outer `::::: {.mcq-quiz}` container. Every question follows this template:

```markdown
:::: {.mcq-question data-correct="B"}
### 1. Question title

Write the question here. You can use Markdown, math, images or tables.

::: {.mcq-options}
- First answer
- Second answer
- Third answer
- Fourth answer
:::

::: {.mcq-solution}
Explain why the correct answer is correct.
:::
::::
```

`data-correct` is the correct answer letter, in list order. Keep the options in one ordinary Markdown list. The code creates the radio controls and answer letters. Update the letter whenever you rearrange the options. The demo uses four options; the script supports other counts with one correct answer. You may use a non-executable fenced code block with language `python` for questions about code.

## Integrate with an existing course

Copy the `quizzes/` directory into your existing Quarto project (e.g. into `course-notes/` alongside the existing `lessons/` directory). Do not copy the demo's root `_quarto.yml` or `index.qmd` over your course configuration. Add the quiz to your sidebar or link from the lesson, e.g. `[Practice questions](../quizzes/TE11.qmd)`. Render the quiz as HTML only; interaction is intended for the website, not the exported notebook. If your profiles or teaching filters affect this page, check the generated student HTML and keep the two quiz assets included. The class `.mcq-solution` is separate from the course's instructor-only `.callout-solution`.

The answers are public in the generated HTML, so never use confidential exam questions.

## Verification and limitations

The prototype uses Quarto's standard CSS and include-after-body features rather than an extension. Its Markdown was rendered using Pandoc 3.1.11.1, and its source and generated HTML were checked. Quarto CLI and a functional browser executable were not available in the creation environment, so Quarto-specific rendering, actual browser interaction and printing still need a local smoke test. This is a prototype, not a fully tested extension.
