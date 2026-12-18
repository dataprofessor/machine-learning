# Data Professor notebook design standard

A learner should be able to run the lesson, explain each decision and reproduce the final result from a fresh kernel. Keep the worked example and optional depth in one notebook.

## Give learners a route

- Open with a question, the expected outcome and how to run the notebook. Put installation and troubleshooting in the lesson README.
- Use the roadmap’s stage numbers and titles as numbered second-level headings. Link directly to them from the contents table. Place prompts one level below stages and keep their numbering aligned with the prompt file. Give Review and reflection, Model report card, Frequently asked questions and Bonus their own unnumbered second-level headings after the final stage. Put whole-lesson review prompts under Review and reflection. Link these sections below the stage table.
- Put a distinct [curriculum roadmap](README.md#curriculum-roadmap) directly below every stage heading. Highlight only the current stage. Use `#FB61D7`, `#A58AFF`, `#00B6EB`, `#00C094`, `#53B400`, `#C49A00` and `#F8766D` in stage order. Use white numbers and titles with a soft shadow on colored arrows. Use `#EEEEEE` with black text and no shadow for inactive stages. Show all seven colors together in the README and review. Follow each map with a short introduction explaining the task, why it matters and what learners should check before moving on. Keep the arrows in a single row and show observability across the workflow. Explain how far the lesson goes when it stops short of deployment.
- Offer a direct path through the core cells. Put optional theory, derivations and FAQs in Markdown details blocks. No required step should depend on opening one.

## Teach one decision at a time

Use this pattern where it helps. Combine short explanations and skip unnecessary labels.

> ## Stage 4 · Train models
>
> How well does linear regression predict values it hasn’t seen?
>
> ### Prompt 3 · Establish a baseline
>
> Use the exact prompt from the lesson.
>
> Show the split, fit and score in separate runnable cells. Label the output with the metric and the split.
>
> **Checkpoint** · Compare training and validation scores. A narrow gap alone cannot rule out leakage.
>
> **Your turn** · What would a high training score and a low validation score suggest?

Place a short explanation immediately above every learner code cell. Say what the code does and what to check. Put this guidance after any quoted prompt, image or optional challenge. Give consecutive code cells separate introductions.

Keep model choices, transformations and checks visible. Move figure generation into a companion `diagrams.ipynb` that runs the lesson. Save PNGs in `images/` and insert them in Markdown cells with descriptive alt text. Include a concrete interpretation under important outputs.

## Make evidence easy to read

- Generate plots from computed values. Label saved diagrams as reference results and keep the corresponding live measurements in the lesson. Refresh images after changes to the data or model. Use short titles, labeled axes, units, consistent scales for comparisons and direct labels where space permits.
- Use dark ink `#122C42` on white. Pair blue `#165C9C` with teal `#006C60` for comparisons and reserve amber `#914707` for emphasis. Include text or shape cues alongside color.
- Show individual folds alongside their mean and variation. Identify the statistic behind an error bar. Link unusual examples across related charts with matching labels.
- Close with a report card generated from the run. Include data counts, decision criterion, selected model, evaluation metrics, software version and saved artifact where applicable.

## Verify before publishing

- [ ] Restart and run all cells in order. Test bundled data and any remote fallback separately. Save useful outputs and remove warnings, secrets and local machine paths.
- [ ] Check duplicates and split overlap. Fit learned preprocessing inside the training fold. Compare candidates on the same folds. Reserve final test data until selection is complete.
- [ ] Explain which fitted model earned each score. If you refit on all rows, distinguish that saved model from the evaluated fit. Reload the artifact and test a prediction.
- [ ] Check links, headings, prompt numbering, chart labels and optional sections in the rendered notebook. Verify the README agrees with the saved results.
- [ ] Validate the notebook format and check that any distributed copies match the published lesson.
