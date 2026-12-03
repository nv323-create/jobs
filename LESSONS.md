# LESSONS

Short notes on past mistakes and preferences. Read these at the start of every session.
Format: what happened, then the rule for next time.

## Corrections and preferences

- I guessed uppercase IPUMS column names (YEAR, ASECWT) and they were wrong. Rule: all variables are lower case. Ask or check before guessing column names.
- You want me to have the latest repo files. Rule: sync to main (git pull origin main) before starting work.
- You set chart rules: print the weighted table first, chart matches it, units on axis labels, y-axis includes 0. Rule: follow the Chart rules in CLAUDE.md.
- You want the unweighted number of people (n) in the group tables. Rule: tables 3 to 10 show n for women and men next to each gap (see Planned tables in CLAUDE.md).
- You want the notebook to look like the course sample notebook (Python Workshop Week 10): plain short cells, a Variable | Meaning table, labels with `.map()` plus a crosstab check, and a **Question.** line in each section. I over-built it first with extra dictionaries and print loops. Rule: copy the sample's style and keep it simple.
- You gave me your own text for the write-up cells and said not to change any words. Rule: paste it exactly, never reword or fix it, keep it when I rebuild the notebook, and raise any concern in my reply.
- You want short, precise chat replies. Rule: a few lines: what changed, why, and the effect on results. Flag only real problems.
- You want exact percentages from the data, not loose phrases like "about 1%". Rule: write the real numbers, or print them from the data.
- You want one look for every figure (formatting pass): one palette, solid group lines, one dashed overall line named "All full-time workers", dots at labeled years, y 0 to 120, 16:9, slide copies without the overall title. Rule: follow the Figure format section in CLAUDE.md for every new figure.
- You want slide copies with no empty band where the title was. Rule: `save_figure` moves the plot area up before saving the slide copy, then restores it.
- You moved Figure 3 from five panels to one panel like Figure 4. Rule: when you ask for a figure to copy another, reuse that cell's layout and helpers.
- You moved Figure 4 from a line chart to a dot plot of two pooled periods, with a new Table 4b. Rule: when a figure changes to pooled periods, add the pooled table first, print it, and plot exactly that table.
- You gave me your own peer review response paragraph and said not to change any word, punctuation or dash. Rule: paste it exactly (the en dashes and the ellipsis stay), verify it matches by code, and raise any concern in my reply.
- You replaced all ten write-ups with new text (each starts with a Question: line) and changed the metro row in the Setup table. Rule: only change write-up words when you hand me new text, paste it exactly, and check by code that each cell matches.
- You reworded the Question line in the Table 1 to 10 section cells to ask how the gap changed over time, and added a Figure 1 sentence to the Table 1 cell. Rule: change only the lines you name, and diff the notebook to show nothing else moved.
- You want presentation tables in a separate notebook (`presentation_extras.ipynb`) that copies the setup cells and leaves `analysis.ipynb` alone. Rule: build the copy from `analysis.ipynb`'s own cells, check the copies match, and confirm `analysis.ipynb` did not change.

## Code errors and causes

- I gave a Colab cell that read a Drive file but did not mount Drive, so it threw FileNotFoundError. Rule: every cell I hand over must run in a fresh Colab session, so include `drive.mount` before any `/content/drive` path.
- My check cell left out `educ5`, `marst3`, `occ6`, and `child_u5`, so their codes never printed. Rule: before I hand over a check cell, list every column the planned tables use and cover all of them.
- An edit script of mine failed (its text did not match), but the next line committed anyway, so a commit went out without that change. Rule: put `&&` right after the edit script (`python3 - <<'EOF' && git add ...`), because `set -e` did not stop it either, and run `git pull` and read `git log` right before I push, because another run can commit in between. It happened twice.
- I split a chart title with `\n` in my notebook builder but wrote one backslash, so the generated cell had a broken string. Rule: after changing a cell string in the builder, compile the generated cell (`ast.parse`) before testing.
- Figures looked fine on my sandbox font but Colab uses DejaVu Sans, which is wider. Rule: test layout with `font.family = DejaVu Sans`, and check text off the canvas and text overlap by code, not only by eye.
- `tight_layout(rect=...)` added its own space for `suptitle`, which left a big gap under the title. Rule: draw overall titles with `fig.text` and set the layout rect myself.
