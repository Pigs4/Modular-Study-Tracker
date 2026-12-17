# Modular Study Tracker

A weighted proficiency tracker that can be rebuilt for any class. Open `index.html` (or the GitHub Pages site): a home page with one card per topic and a clickable proficiency web for each. Click a subtopic to raise it 25%, shift-click or right-click to lower it. Progress is saved in the browser.

**Current class:** COE 2001 Statics, Final Exam (Thu Dec 17): friction, one Exam 1–2 problem, shear & moment diagram.

KaTeX is bundled in `katex/` so the math renders offline.

## Rebuilding for another class
See the **REBUILD GUIDE** comment at the top of `index.html`: data format, the scope-gradient rule (every node is a direct subset of its parent, no skipped levels), weighting, and the text/LaTeX style rules.
